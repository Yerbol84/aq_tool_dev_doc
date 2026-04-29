# LLM Compatibility Report

> **Дата:** 2026-04-29  
> **Тест:** agent_full_example.dart + subject_as_tool_example.dart  
> **Платформа:** AQ Platform (Dart, aq_subject_runtime)

---

## Результаты тестирования

### agent_full_example (один агент, прямые tools)

| Модель | Провайдер | Tool calls | Результат | Проблемы |
|---|---|---|---|---|
| `gemini-2.0-flash` | OmniRoute | ✅ write_file, read_file, list_files | ✅ Полный успех | Периодический 503 cooldown |
| `llama3.1:8b` | Ollama | ⚠️ Частично | ⚠️ Логически верно, технически ошибка | Передаёт абсолютные пути (`/home/user/notes.txt`) — sandbox блокирует |
| `hhao/qwen2.5-coder-tools` | Ollama | ❌ Нет tool calls | ❌ Отвечает JSON текстом | Не использует tool_calls формат |
| `qwen2.5-coder:7b` | Ollama | ❌ Нет tool calls | ❌ Отвечает JSON текстом | Не использует tool_calls формат |

### subject_as_tool_example (Agent A → Agent B как tool)

| Модель | Agent B вызван | write_file выполнен | Результат |
|---|---|---|---|
| `gemini-2.0-flash` | ✅ | ✅ | ✅ Полный pipeline |
| `llama3.1:8b` | ❌ | ❌ | Отвечает JSON текстом вместо tool_call |
| `hhao/qwen2.5-coder-tools` | ❌ | ❌ | Отвечает JSON текстом |
| `qwen2.5-coder:7b` | ❌ | ❌ | Отвечает JSON текстом |

---

## Анализ

### Gemini-2.0-flash ✅ Рекомендуется

Единственная модель которая надёжно использует tool_calls формат OpenAI API.
Полный pipeline работает: Agent A → Agent B (SubjectToolExecutor) → write_file → результат.
Проблема: периодический 503/cooldown через OmniRoute — временная перегрузка.

### llama3.1:8b ⚠️ Частично

Использует tool_calls формат, но передаёт абсолютные пути (`/home/user/notes.txt`).
Sandbox правильно блокирует — это защита работает как надо.
Проблема модели: не следует инструкции "используй относительные пути".
Решение: добавить в system prompt явное указание использовать только имена файлов без пути.

### qwen2.5-coder-tools, qwen2.5-coder:7b ❌ Не подходят

Не используют tool_calls формат — отвечают JSON текстом.
Это модели для генерации кода, не для agentic tool use.
Для tool use нужны модели специально обученные на function calling.

---

## Рекомендации для следующих сессий

### Для разработки и тестирования
```
# Gemini (когда доступен)
OMNI_BASE_URL=http://127.0.0.1:20128/api/v1
OMNI_API_KEY=sk-...
OMNI_MODEL=gemini-2.0-flash

# Ollama fallback (llama3.1 для базовых тестов)
OLLAMA_MODEL=llama3.1:8b
```

### Для надёжного tool use через Ollama
Нужна модель специально обученная на function calling:
- `mistral:7b-instruct` — хорошая поддержка tool use
- `qwen2.5:7b` (не coder версия) — поддерживает function calling
- `llama3.2:3b` — компактная с tool use

### Исправление для llama3.1 (абсолютные пути)
Добавить в `LlmAgentExecutor` system prompt с инструкцией:
```
"Use only relative file names without directory paths. 
Example: 'notes.txt' not '/home/user/notes.txt'"
```

---

## Что работает на всех моделях

- ✅ Регистрация Subject с `exposeAsTool: true` → ToolRecord создаётся
- ✅ Граф зависимостей — детекция циклов
- ✅ Sandbox изоляция — path escape блокируется
- ✅ Circuit Breaker — CLOSED → OPEN после 3 ошибок
- ✅ MCP интеграция (не зависит от LLM модели)
- ✅ ToolsProxy — Python агент через HTTP

---

## Доступные модели на Ollama (host.docker.internal:11434)

| Модель | Размер | Tool Use | Рекомендация |
|---|---|---|---|
| `llama3.1:8b` | 8B | ⚠️ Частично | Базовые тесты |
| `hhao/qwen2.5-coder-tools` | 7.6B | ❌ | Не для tool use |
| `qwen2.5-coder:7b` | 7.6B | ❌ | Не для tool use |
| `qwen2.5-coder:14b` | 14.8B | ❌ | Не для tool use |
| `qwen2.5-coder:32b` | 32.8B | ❌ | Не для tool use |
| `deepseek-r1:8b` | 8.2B | Не тестировалась | — |
| `deepseek-r1:14b` | 14.8B | Не тестировалась | — |
| `nomic-embed-text` | 137M | N/A | Только embeddings |
