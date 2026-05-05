# Пилотный проект: Сервис подготовки к тендерам (v2)

> **Дата:** 2026-05-04  
> **Версия:** 2 — добавлены RAG/векторный поиск и редактирование документов

---

## Оглавление

1. [Что делает сервис](#1-что-делает-сервис)
2. [Архитектура с RAG слоем](#2-архитектура-с-rag-слоем)
3. [Архитектура редактирования документов](#3-архитектура-редактирования-документов)
4. [Полный список инструментов](#4-полный-список-инструментов)
5. [Что нужно доделать в AQRuntime](#5-что-нужно-доделать-в-aqruntime)
6. [Самый быстрый путь к пилоту](#6-самый-быстрый-путь-к-пилоту)
7. [Риски](#7-риски)

---

## 1. Что делает сервис

### Входные данные
- Ссылка на тендер или загруженный PDF/ZIP
- Данные участника (ИНН, название, реквизиты)
- Правки пользователя в процессе ("поменяй логотип", "измени реквизиты")

### Выходные данные
- Заполненные документы (Markdown → PDF)
- Чеклист что нужно распечатать и подписать
- Итоговый PDF пакет

### Пользовательский сценарий (полный)

```
1. Пользователь вставляет ссылку на тендер
2. Агент скачивает документацию
3. Агент ищет в RAG базе правила для этого типа тендера
4. Агент задаёт уточняющие вопросы
5. Агент заполняет документы (сохраняет как Markdown)
6. Агент создаёт PDF пакет
7. Пользователь: "поменяй реквизиты на ООО Ромашка, ИНН 1234567890"
8. Агент правит Markdown источники, перегенерирует PDF
9. Пользователь: "добавь логотип company_logo.png"
10. Агент встраивает логотип в Markdown, перегенерирует PDF
11. Агент: "Готово. Распечатай заявку.pdf и подпиши"
```

---

## 2. Архитектура с RAG слоем

### Принцип

RAG (Retrieval-Augmented Generation) — это отдельный сервис с векторной БД. AQRuntime не знает о его внутреннем устройстве. Для AQRuntime это просто HTTP сервис к которому агент обращается через инструмент `knowledge_search`.

```
┌─────────────────────────────────────────────────────────┐
│                   AQRuntime                             │
│                                                         │
│  TenderAgent                                            │
│    ├── knowledge_search  ──────────────────────────────►│
│    │                                                    │
│    └── [другие tools]                                   │
└─────────────────────────────────────────────────────────┘
                                │
                                ▼
              ┌─────────────────────────────┐
              │      RAG Service            │
              │                             │
              │  Vector DB (pgvector/       │
              │  Chroma/Qdrant)             │
              │                             │
              │  Коллекции:                 │
              │  - tender_rules             │
              │  - document_templates       │
              │  - legal_requirements       │
              │  - faq                      │
              └─────────────────────────────┘
```

### Tool: `knowledge_search`

Агент вызывает этот инструмент когда нужно найти правило, шаблон или требование.

```dart
final class KnowledgeSearchToolHandler implements IToolHandler {
  final String _ragBaseUrl;  // http://rag-service:8080

  KnowledgeSearchToolHandler(this._ragBaseUrl);

  @override
  Future<ToolOutput> execute(ToolInput input, RunContext context) async {
    final query = input.data['query'] as String;
    final collection = input.data['collection'] as String? ?? 'tender_rules';
    final limit = input.data['limit'] as int? ?? 5;

    // RAG сервис — внешний HTTP, не в sandbox
    // Используем прямой HttpClient (не через context.net — RAG не в whitelist агента)
    final client = HttpClient()..findProxy = (_) => 'DIRECT';
    try {
      final request = await client.postUrl(Uri.parse('$_ragBaseUrl/search'));
      request.headers.contentType = ContentType.json;
      request.write(jsonEncode({
        'query': query,
        'collection': collection,
        'limit': limit,
      }));
      final response = await request.close();
      final body = await response.transform(utf8.decoder).join();
      final results = jsonDecode(body) as List;

      // Форматируем для LLM
      final text = results.map((r) =>
        '---\n${r['content']}\n(источник: ${r['source']})'
      ).join('\n\n');

      return ToolOutput(
        success: true,
        textContent: text.isEmpty ? 'Ничего не найдено по запросу: $query' : text,
        data: {'results': results, 'count': results.length},
      );
    } finally {
      client.close();
    }
  }
}
```

**Важно:** `knowledge_search` использует прямой `HttpClient`, не `context.net`. RAG сервис — это инфраструктура платформы, не внешний интернет. Capability enforcement для него не нужен.

### Что хранить в RAG базе

```
Коллекция: tender_rules
  - Требования 44-ФЗ к заявке
  - Требования 223-ФЗ
  - Типичные ошибки при подаче
  - Требования к банковской гарантии
  - Требования к лицензиям по видам деятельности

Коллекция: document_templates
  - Шаблон заявки на участие
  - Шаблон согласия на обработку ПД
  - Шаблон декларации МСП
  - Шаблон доверенности
  - Шаблон котировочной заявки

Коллекция: legal_requirements
  - Перечень обязательных документов по типам тендеров
  - Требования к оформлению
  - Сроки подачи

Коллекция: faq
  - Частые вопросы участников
  - Типичные причины отклонения заявок
```

### Как агент использует RAG

```
Агент анализирует тендер → находит тип (44-ФЗ, закупка услуг)
  → knowledge_search(query="требования к заявке 44-ФЗ услуги", collection="tender_rules")
  → получает конкретные правила
  → применяет их при заполнении документов

Агент заполняет заявку
  → knowledge_search(query="шаблон заявки на участие", collection="document_templates")
  → получает шаблон
  → заполняет данными участника
```

---

## 3. Архитектура редактирования документов

### Ключевое архитектурное решение

**PDF не редактируется. Редактируется источник.**

PDF — это финальный артефакт, не рабочий документ. Попытка редактировать PDF напрямую — это боль: разные кодировки, встроенные шрифты, сложная структура.

Правильная модель:

```
Источник (Markdown) → [pdf_generate] → PDF (артефакт)
     ↑
  Агент правит здесь
```

Агент всегда работает с Markdown файлами. Когда пользователь просит правку — агент правит Markdown, перегенерирует PDF. Пользователь видит обновлённый PDF.

### Почему Markdown, не DOCX

- Markdown — это текст, агент читает и правит его напрямую через `read_file`/`write_file`
- DOCX — бинарный формат, нужна библиотека для парсинга
- Markdown → PDF через pandoc даёт хорошее качество
- Markdown поддерживает встраивание изображений: `![logo](logo.png)`

### Структура файлов в sandbox

```
sandbox/
  ├── source/                    ← Markdown источники (агент правит здесь)
  │   ├── application.md         ← Заявка на участие
  │   ├── consent.md             ← Согласие на обработку ПД
  │   ├── declaration_msp.md     ← Декларация МСП
  │   └── participant_data.json  ← Данные участника
  ├── assets/                    ← Изображения, логотипы
  │   └── logo.png
  ├── output/                    ← Готовые PDF
  │   ├── application.pdf
  │   ├── consent.pdf
  │   └── package.pdf            ← Итоговый пакет
  ├── tender_source.txt          ← Извлечённый текст тендера
  └── checklist.md               ← Чеклист требований
```

### Tool: `doc_edit`

Специализированный инструмент для точечных правок документа. Агент описывает что изменить — инструмент находит и меняет.

```dart
final class DocEditToolHandler implements IToolHandler {
  @override
  Future<ToolOutput> execute(ToolInput input, RunContext context) async {
    final filePath = input.data['file'] as String;       // 'source/application.md'
    final instruction = input.data['instruction'] as String; // 'замени ИНН на 1234567890'
    final oldValue = input.data['old_value'] as String?; // точная строка для замены
    final newValue = input.data['new_value'] as String?; // на что заменить

    final content = await context.fsWrite!.read(filePath);

    String updated;
    if (oldValue != null && newValue != null) {
      // Точная замена — надёжно
      if (!content.contains(oldValue)) {
        return ToolOutput(
          success: false,
          error: 'Строка не найдена: "$oldValue"',
          textContent: 'Не могу найти "$oldValue" в файле $filePath. '
              'Используй read_file чтобы посмотреть текущее содержимое.',
        );
      }
      updated = content.replaceAll(oldValue, newValue);
    } else {
      // Нет точных значений — возвращаем содержимое для агента
      // Агент сам прочитает, поймёт что менять, и вызовет снова с old/new
      return ToolOutput(
        success: false,
        error: 'Нужны old_value и new_value для точной замены',
        textContent: 'Текущее содержимое файла:\n\n$content',
      );
    }

    await context.fsWrite!.write(filePath, updated);
    return ToolOutput(
      success: true,
      textContent: 'Файл $filePath обновлён: "$oldValue" → "$newValue"',
      data: {'file': filePath, 'changed': true},
    );
  }
}
```

**Почему old_value/new_value, не "инструкция на естественном языке":**

Агент сам интерпретирует инструкцию пользователя и определяет что именно менять. Инструмент делает точную замену строки — это надёжно и детерминировано. Нет риска что инструмент "угадает" не то.

Поток:
```
Пользователь: "поменяй ИНН на 9876543210"
  → Агент: read_file("source/application.md")
  → Агент видит: "ИНН: 1234567890"
  → Агент: doc_edit(file="source/application.md", old_value="ИНН: 1234567890", new_value="ИНН: 9876543210")
  → Агент: pdf_generate(source="source/application.md", output="output/application.pdf")
  → Агент: "Готово, ИНН обновлён. PDF перегенерирован."
```

### Tool: `asset_upload` (логотип и другие файлы)

Отдельный эндпоинт REST API + handler для работы с бинарными файлами в sandbox.

```
POST /api/v1/sessions/{id}/assets
Content-Type: multipart/form-data
file=@logo.png
→ { "path": "assets/logo.png" }
```

После загрузки агент встраивает логотип в Markdown:
```markdown
![Логотип компании](assets/logo.png)
```

И перегенерирует PDF.

### Нужен ли sandbox для редактирования?

**Да, но только LocalFS.** Причины:
- Файлы документов хранятся в изолированной папке сессии
- Агент не может случайно прочитать файлы другой сессии
- После `session.dispose()` все файлы очищаются (или сохраняются как артефакты)
- Docker не нужен — нет выполнения произвольного кода пользователя

Docker понадобится только если пользователь захочет запустить свой скрипт обработки документов.

---

## 4. Полный список инструментов

### Уже есть

| Tool | Назначение |
|---|---|
| `llm` | Анализ, заполнение шаблонов, диалог |
| `http_request` | Скачать тендерную документацию по URL |
| `read_file` | Читать Markdown источники, извлечённый текст |
| `write_file` | Писать заполненные документы, чеклист |
| `list_files` | Проверить что все документы созданы |

### Нужно создать

| Tool | Назначение | Сложность | Зависимость |
|---|---|---|---|
| `pdf_extract` | Извлечь текст из PDF | LOW | `poppler-utils` |
| `pdf_generate` | Markdown → PDF | LOW | `pandoc` |
| `doc_edit` | Точечная правка Markdown файла | LOW | нет |
| `knowledge_search` | Поиск в RAG базе | MEDIUM | RAG сервис |

### REST API эндпоинты (не tools, но нужны)

| Эндпоинт | Назначение |
|---|---|
| `POST /sessions/{id}/files` | Загрузить PDF/ZIP тендера |
| `POST /sessions/{id}/assets` | Загрузить логотип/изображение |
| `GET /sessions/{id}/files/{path}` | Скачать готовый PDF |

### Итого новых компонентов: 4 handler'а + 3 эндпоинта

---

## 5. Что нужно доделать в AQRuntime

### Обязательно для пилота

#### 5.1 Четыре новых handler'а в aq_tool_runtime

```
lib/src/handlers/pdf_extract_handler.dart
lib/src/handlers/pdf_generate_handler.dart
lib/src/handlers/doc_edit_handler.dart
lib/src/handlers/knowledge_search_handler.dart
```

Зарегистрировать в `sandbox_bootstrap.dart` и `registerStandardTools`.

**Оценка:** 4-6 часов.

#### 5.2 Три новых эндпоинта в REST API

```dart
// rest_api_server.dart
..post('/api/v1/sessions/<id>/files', _uploadFile)
..post('/api/v1/sessions/<id>/assets', _uploadAsset)
..get('/api/v1/sessions/<id>/files/<path>', _downloadFile)
```

**Оценка:** 3-4 часа.

#### 5.3 Системные зависимости

```bash
apt install poppler-utils pandoc
```

Проверить наличие при старте сервера.

#### 5.4 Простой API key auth

```dart
Middleware _apiKeyMiddleware(String key) => (handler) => (request) async {
  if (request.headers['x-api-key'] != key) return Response.forbidden('');
  return handler(request);
};
```

**Оценка:** 30 минут.

### RAG сервис (отдельный деплой)

RAG сервис — это не часть AQRuntime. Это отдельный сервис который разворачивается рядом.

**Минимальный RAG для пилота:**

```python
# rag_service.py — FastAPI + ChromaDB
from fastapi import FastAPI
import chromadb

app = FastAPI()
client = chromadb.PersistentClient(path="./chroma_db")

@app.post("/search")
async def search(query: str, collection: str = "tender_rules", limit: int = 5):
    col = client.get_or_create_collection(collection)
    results = col.query(query_texts=[query], n_results=limit)
    return [
        {"content": doc, "source": meta.get("source", "unknown")}
        for doc, meta in zip(results["documents"][0], results["metadatas"][0])
    ]

@app.post("/index")
async def index(content: str, source: str, collection: str = "tender_rules"):
    col = client.get_or_create_collection(collection)
    col.add(documents=[content], metadatas=[{"source": source}], ids=[source])
    return {"status": "indexed"}
```

**Зависимости:** `pip install fastapi chromadb uvicorn`

**Оценка:** 2-3 часа включая наполнение базы правилами.

### Не нужно для пилота

- Persistence (in-memory достаточно для одной сессии)
- Docker sandbox (LocalFS достаточно)
- Remote transport
- Metrics

---

## 6. Самый быстрый путь к пилоту

### День 1 — Инструменты

**Блок 1 (3-4 часа):**
- `pdf_extract_handler.dart` — pdftotext
- `pdf_generate_handler.dart` — pandoc
- `doc_edit_handler.dart` — точечная замена строк
- Зарегистрировать в bootstrap

**Блок 2 (2-3 часа):**
- `knowledge_search_handler.dart` — HTTP к RAG сервису
- RAG сервис (FastAPI + ChromaDB)
- Наполнить базу: 10-15 правил 44-ФЗ + 3-4 шаблона документов

### День 2 — API и клиент

**Блок 3 (3-4 часа):**
- Три новых эндпоинта в REST API (upload/download)
- API key auth
- Зарегистрировать TenderAgent

**Блок 4 (2-3 часа):**
- Простой HTML клиент (чат + загрузка файла + скачать PDF)
- Тест с реальным тендером

### День 3 — Итерация

- Тест с реальным пользователем
- Итерация по system prompt
- Проверить редактирование документов

### Итого: 3 дня до рабочего пилота

---

## 7. Риски

### Технические

| Риск | Вероятность | Митигация |
|---|---|---|
| PDF с таблицами плохо извлекается | HIGH | `pdfplumber` (Python) вместо `pdftotext` для сложных PDF |
| pandoc не поддерживает кириллицу в PDF | MEDIUM | Добавить `--pdf-engine=xelatex` и шрифт DejaVu |
| RAG возвращает нерелевантные правила | MEDIUM | Настроить threshold similarity, добавить метаданные |
| `doc_edit` не находит строку | MEDIUM | Агент читает файл перед правкой, видит точный текст |
| Большой PDF тендера > 8192 байт | HIGH | Увеличить `maxOutputBytes` для `pdf_extract` до 100000 |

### Про pandoc и кириллицу

Это реальная проблема. Решение:

```bash
apt install pandoc texlive-xetex fonts-dejavu
```

```dart
// В pdf_generate_handler:
await Process.run('pandoc', [
  inputPath,
  '-o', outputPath,
  '--pdf-engine=xelatex',
  '-V', 'mainfont=DejaVu Sans',
  '-V', 'geometry:margin=2cm',
]);
```

### Про `doc_edit` и точность

Самый надёжный подход — агент всегда читает файл перед правкой:

```
Пользователь: "поменяй название компании"
  → Агент: read_file("source/application.md")  ← видит точный текст
  → Агент: doc_edit(old_value="ООО Старое Название", new_value="ООО Новое Название")
```

Агент не угадывает — он видит что там написано и делает точную замену.

---

## Приложение: System Prompt TenderAgent (финальный)

```
Ты помощник по подготовке тендерной документации.
Твоя задача — провести пользователя от тендерного задания до готового пакета документов.

СТРУКТУРА ФАЙЛОВ:
- source/ — Markdown источники документов (ты правишь здесь)
- assets/ — изображения и логотипы
- output/ — готовые PDF (генерируются автоматически)
- tender_source.txt — извлечённый текст тендера
- checklist.md — чеклист требований

ПРОЦЕСС:
1. Получи ссылку на тендер или файл от пользователя
2. Скачай/прочитай документацию (http_request или read_file)
3. Если PDF — используй pdf_extract, сохрани в tender_source.txt
4. Найди правила в базе знаний: knowledge_search(query="требования к заявке", collection="tender_rules")
5. Задай уточняющие вопросы (название, ИНН, опыт, лицензии)
6. Сохрани данные участника в participant_data.json
7. Найди шаблоны: knowledge_search(query="шаблон заявки", collection="document_templates")
8. Заполни каждый документ и сохрани в source/
9. Сгенерируй PDF для каждого документа через pdf_generate
10. Создай итоговый пакет: pdf_generate(sources=["source/*.md"], output="output/package.pdf")
11. Сформируй checklist.md с указанием что нужно распечатать и подписать

ПРАВКИ ДОКУМЕНТОВ:
Когда пользователь просит что-то изменить:
1. Прочитай нужный файл через read_file чтобы увидеть точный текст
2. Используй doc_edit с точными old_value и new_value
3. Перегенерируй PDF через pdf_generate
4. Подтверди что изменение сделано

ПРАВИЛА:
- Всегда используй относительные пути
- Цитируй конкретный пункт документации когда указываешь требование
- Не заполняй поля которые не знаешь — пиши [ЗАПОЛНИТЬ ВРУЧНУЮ]
- После каждого шага сохраняй результат в файл
- Если что-то непонятно — спроси, не угадывай
```
