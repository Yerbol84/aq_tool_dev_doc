# AQRuntime — Сценарии использования

> **Дата:** 2026-05-04  
> AQRuntime = AQSandbox + AQ Tool Platform + AQ Subject Runtime

---

## Как читать этот документ

Каждый сценарий показывает:
- **Кто клиент** — кто обращается к AQRuntime
- **Что использует** — одну, две или все три плоскости
- **Как выглядит** — конкретный flow

---

## Часть 1 — AQRuntime без клиентов (standalone)

### Сценарий 1.1 — Прямой API: запустить агента

Самый простой случай. Клиент — любой HTTP клиент.

```
POST /api/v1/subjects
{
  "metadata": { "name": "doc-checker", "namespace": "legal" },
  "spec": {
    "kind": "llm_agent",
    "source": { "provider": "omni", "model": "gemini/gemini-2.0-flash" },
    "tools": ["llm", "read_file", "http_request"],
    "capabilities": [
      { "type": "fs_read", "pathPattern": "**" },
      { "type": "net_out", "hostPattern": "docs.company.com" }
    ]
  }
}

POST /api/v1/subjects/legal/doc-checker/sessions
→ { "session_id": "abc-123" }

POST /api/v1/sessions/abc-123/invoke
{ "data": { "messages": [{ "role": "user", "content": "Check document NDA-2024.pdf" }] } }
→ { "content": "Document is valid. Key clauses: ..." }

DELETE /api/v1/sessions/abc-123
```

**Что использует:** все три плоскости.

---

### Сценарий 1.2 — Только AQSandbox: изолированное выполнение кода

Клиент хочет выполнить код в изоляции. Subject Runtime не нужен.

```dart
// Прямое использование AQSandbox
final sandbox = await ISandboxProvider.instance.create(
  SandboxSpec(runtime: SandboxRuntimeType.docker, policy: SandboxPolicy.strict()),
);

final (context, resources) = await sandbox.createContext(
  requestedCaps: [FsWriteCap('**'), ProcSpawnCap(['python3'])],
  policy: policy,
  runId: uuid,
);

// Пишем скрипт через capability-gated fs
await context.fsWrite!.write('analyze.py', pythonCode);

// Запускаем в изоляции
final handle = sandbox as DockerSandboxHandle;
final result = await handle.exec(['python3', '/workspace/analyze.py']);

await resources.dispose();
await sandbox.dispose();
```

**Что использует:** только AQSandbox.

---

### Сценарий 1.3 — Только Tool Platform: реестр инструментов

Клиент хочет использовать инструменты без субъектов и sandbox.

```dart
// Регистрируем кастомный инструмент
await IAQToolRegistrySimple.instance.register(ToolRecord(
  id: 'send_slack',
  contract: ToolContract(
    ref: ToolRef('send_slack'),
    description: 'Send message to Slack channel',
    inputSchema: {'type': 'object', 'required': ['channel', 'text']},
    requiredCaps: [NetOutCap('hooks.slack.com')],
  ),
));

// Выполняем инструмент напрямую
final output = await IToolRuntimeExecutor.instance.execute(
  contract,
  ToolInput(data: {'channel': '#alerts', 'text': 'Deploy failed!'}),
  runContext,
);
```

**Что использует:** только AQ Tool Platform.

---

### Сценарий 1.4 — Subject-as-Tool: агент вызывает агента

Агент A использует агент B как инструмент. Граф зависимостей контролирует глубину.

```dart
// Регистрируем агента B с exposeAsTool: true
await registry.register(SubjectDescriptor(
  metadata: SubjectMetadata(
    name: 'translator',
    exposeAsTool: true,  // ← становится инструментом
  ),
  spec: SubjectSpec(kind: SubjectKinds.llmAgent, ...),
));

// Агент A имеет translator в своём whitelist
await registry.register(SubjectDescriptor(
  metadata: SubjectMetadata(name: 'content-processor'),
  spec: SubjectSpec(
    tools: {
      'translator': ToolRef('translator'),  // ← вызывает B как tool
      'llm': ToolRef('llm'),
    },
  ),
));

// Когда A вызывает translator → AQRuntime создаёт сессию B
// Граф зависимостей: A → B, max depth=3, циклы запрещены
```

**Что использует:** все три плоскости.

---

## Часть 2 — AQRuntime + AQ Graph Engine

### Сценарий 2.1 — Процесс увольнения сотрудника

**Клиент:** AQ Graph Engine  
**Пользователь:** HR менеджер настраивает процесс в визуальном редакторе

```
Граф:
[Получить заявку] 
  → [Проверить документы]     ← Tool-узел: http_request к HR системе
  → [Уведомить менеджера]     ← Tool-узел: send_email
  → [Ждать подтверждения]     ← UserInput-узел: пауза, ждём HR
  → [Отозвать доступы]        ← Tool-узел: revoke_access (кастомный инструмент)
  → [Архивировать данные]     ← SubGraph-узел: запускает агента архивации
  → [Закрыть тикет]           ← Tool-узел: http_request к тикет-системе
```

**Flow:**
```
HR менеджер запускает процесс
  → Graph Engine: IAQSubjectRegistry.createSession('hr/offboarding', config)
  → AQRuntime создаёт sandbox, выдаёт capabilities
  → Graph Engine выполняет узлы:
      [Проверить документы]: IGraphToolBridge.execute('http_request', {url: hr-system})
      [Уведомить менеджера]: IGraphToolBridge.execute('send_email', {to: manager})
      [Ждать подтверждения]: граф приостанавливается, HR получает уведомление
      HR нажимает "Подтвердить" → граф продолжается
      [Отозвать доступы]: IGraphToolBridge.execute('revoke_access', {user_id: 123})
      [Архивировать данные]: IAQSubjectRegistry.createSession('archive-agent', ...)
  → Процесс завершён, результат возвращается
```

**Что использует:** все три плоскости + Graph Engine как клиент.

---

### Сценарий 2.2 — Контроль качества на заводе

**Клиент:** AQ Graph Engine + IoT система  
**Пользователь:** инженер настраивает процесс контроля

```
Граф:
[Получить данные датчика]
  → [Анализ отклонений]       ← SubGraph-узел: LLM агент анализирует данные
  → [Условие: критично?]      ← Condition-узел
      Да → [Остановить линию] ← Tool-узел: plc_command
           [Уведомить смену]  ← Tool-узел: send_sms
      Нет → [Записать лог]    ← Tool-узел: write_file
```

**Что использует:** AQSandbox (агент анализа в изоляции), Tool Platform (plc_command, send_sms), Subject Runtime (LLM агент анализа).

---

### Сценарий 2.3 — Граф вызывает граф

Граф A запускает граф B как субъект (SubGraph-узел).

```
Граф A: "Обработка заявки"
  → [Валидация]               ← SubGraph-узел: запускает граф B
      Граф B: "Проверка документов"
        → [Проверить подпись]
        → [Проверить срок]
        → [Вернуть результат]
  → [Принять решение]
```

Граф B — это субъект с `kind: aq_graph`. Subject-as-Tool механизм работает одинаково для LLM агентов и для графов. Граф зависимостей контролирует глубину вложенности.

---

## Часть 3 — AQRuntime + Telegram Bot

### Сценарий 3.1 — Бот-ассистент с инструментами

**Клиент:** Telegram Bot (Python)

```python
# Бот получает сообщение от пользователя
@bot.message_handler()
def handle_message(message):
    # Создаём сессию в AQRuntime
    session = requests.post(f'{AQRUNTIME_URL}/api/v1/subjects/assistant/sessions').json()
    session_id = session['session_id']
    
    # Отправляем задачу
    result = requests.post(
        f'{AQRUNTIME_URL}/api/v1/sessions/{session_id}/invoke',
        json={'data': {'messages': [{'role': 'user', 'content': message.text}]}}
    ).json()
    
    # Отвечаем пользователю
    bot.reply_to(message, result['content'])
    
    # Закрываем сессию
    requests.delete(f'{AQRUNTIME_URL}/api/v1/sessions/{session_id}')
```

Бот не знает о sandbox, capability enforcement, CircuitBreaker. Он просто вызывает API.

---

### Сценарий 3.2 — Бот запускает процесс из графа

**Клиент:** Telegram Bot

```
Пользователь: /start_offboarding employee_id=456
  → Бот: POST /api/v1/subjects/hr/offboarding/sessions
  → AQRuntime запускает граф процесса увольнения
  → Граф: [Ждать подтверждения] — UserInput-узел
  → AQRuntime: SSE событие userInputRequired
  → Бот: отправляет пользователю кнопки "Подтвердить" / "Отклонить"
  → Пользователь нажимает "Подтвердить"
  → Бот: POST /api/v1/sessions/{id}/resume {values: {confirmed: true}}
  → Граф продолжается
  → Бот: получает финальный результат, отправляет пользователю
```

---

## Часть 4 — AQRuntime + Flutter UI

### Сценарий 4.1 — Полигон тестирования агентов

**Клиент:** Flutter приложение  
**Пользователь:** разработчик тестирует своего агента

```
Разработчик:
  1. Открывает Flutter UI
  2. Создаёт субъекта через форму (YAML редактор)
  3. Нажимает "Запустить"
  4. Видит SSE stream событий в реальном времени:
     - tool_called: write_file {path: "report.md"}
     - tool_called: http_request {url: "api.github.com"}
     - completed: "Report saved"
  5. Видит файлы созданные агентом в sandbox
  6. Нажимает "Dispose" — sandbox очищается
```

**Что использует:** все три плоскости + SSE streaming.

---

### Сценарий 4.2 — Marketplace агентов

**Клиент:** Flutter UI  
**Пользователь:** выбирает готового агента из каталога

```
Пользователь:
  1. Открывает каталог субъектов
  2. Выбирает "Code Reviewer v2.1.0"
  3. Нажимает "Установить в мой namespace"
     → POST /api/v1/subjects (копирует descriptor в namespace пользователя)
  4. Нажимает "Запустить"
  5. Вставляет код для ревью
  6. Получает результат
```

---

## Часть 5 — AQRuntime + CI/CD

### Сценарий 5.1 — Автоматическое ревью кода в PR

**Клиент:** GitHub Actions

```yaml
# .github/workflows/review.yml
- name: Run Code Review Agent
  run: |
    SESSION=$(curl -s -X POST $AQRUNTIME_URL/api/v1/subjects/code-reviewer/sessions | jq -r .session_id)
    
    RESULT=$(curl -s -X POST $AQRUNTIME_URL/api/v1/sessions/$SESSION/invoke \
      -d "{\"data\": {\"pr_url\": \"$PR_URL\", \"diff\": \"$DIFF\"}}")
    
    echo "$RESULT" | jq -r .content >> $GITHUB_STEP_SUMMARY
    
    curl -s -X DELETE $AQRUNTIME_URL/api/v1/sessions/$SESSION
```

---

## Итог: что объединяет все сценарии

Во всех сценариях клиент делает одно и то же:

```
1. Зарегистрировать субъекта (один раз)
2. Создать сессию
3. Отправить задачу
4. Получить результат
5. Закрыть сессию
```

Клиент не знает:
- Где выполняется код (LocalFS, Docker, WarmPool)
- Как работает capability enforcement
- Как устроен CircuitBreaker
- Как управляется lifecycle sandbox

Это и есть ценность AQRuntime — **единый API для любого исполнителя в любой среде**.
