# TD-05 — REPORT

## Статус: ✅ ВЫПОЛНЕНО

## Проблема

`executeStream()` был фейковым: запускал блокирующий `execute()`, ждал полного ответа,
потом эмитил всё разом. Первый токен приходил клиенту не раньше чем весь ответ LLM.

## Решение — снизу вверх

### Уровень 1: `aq_schema` — `INetContext.postStream()`
```dart
Stream<String> postStream(String url, {Object? body, Map<String, String>? headers});
```

### Уровень 2: `aq_sandbox` — `SimpleNetContext.postStream()`
Реализован через `HttpClient` + `LineSplitter` — эмитит строки по мере получения байт.

### Уровень 3: `aq_tool_runtime` — `OpenAiCompatibleLlmHandler.executeStream()`
- Отправляет запрос с `stream: true`
- Парсит SSE строки `data: {...}`
- Эмитит `LlmStreamChunk.token(token)` для каждого текстового токена
- Буферизирует `delta.tool_calls` по `index` — накапливает аргументы по частям
- Финальный `LlmStreamChunk.toolCalls(...)` после завершения stream

### Уровень 4: `aq_subject_runtime` — `LlmAgentExecutor.executeStream()`
- Вызывает `context.net!.postStream()` напрямую
- Токены эмитятся сразу через `yield SubjectOutputChunk(text: token)`
- Tool calls буферизируются, выполняются через `toolExecutor.execute()`
- После выполнения tool calls — следующий round с обновлёнными messages

## Ключевое отличие

| | Было | Стало |
|---|---|---|
| Первый токен | После полного ответа LLM | Сразу при получении |
| `stream:` в запросе | `false` | `true` |
| Tool calls | Блокирующий execute() | Буферизация delta, выполнение после stream |

## Файлы

| Файл | Действие |
|---|---|
| `aq_schema/lib/sandbox/interfaces/i_net_context.dart` | `+postStream()` |
| `aq_sandbox/lib/src/contexts/simple_net_context.dart` | реализация `postStream()` |
| `aq_tool_runtime/lib/src/handlers/llm/openai_compatible_llm_handler.dart` | `+executeStream()` + `LlmStreamChunk` |
| `aq_subject_runtime/lib/src/executors/llm_agent_executor.dart` | реальный `executeStream()` |

## Тесты

15 + 12 + 1 + 16 + 4 = 48 PASS. No issues.
