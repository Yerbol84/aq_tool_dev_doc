# TD-05 — Real Streaming: SSE от LLM до клиента

## Проблема

`executeStream()` — fake. Вызывает блокирующий `execute()`, ждёт полного ответа,
потом эмитит всё разом. Пользователь ждёт столько же сколько при `send()`.

## Решение — снизу вверх

### Уровень 1: aq_tool_runtime — OpenAiCompatibleLlmHandler
Добавить `executeStream()` через `http.Client.send()` + `StreamedResponse`:

```dart
Stream<String> executeStream(ToolInput input, RunContext context) async* {
  final request = http.Request('POST', Uri.parse(url))
    ..body = jsonEncode({...body, 'stream': true});
  final response = await http.Client().send(request);

  // OpenAI SSE: "data: {...}\n\n"
  await for (final line in response.stream
      .transform(utf8.decoder)
      .transform(const LineSplitter())) {
    if (!line.startsWith('data: ') || line == 'data: [DONE]') continue;
    final json = jsonDecode(line.substring(6)) as Map<String, dynamic>;
    final delta = (json['choices'] as List).first['delta'] as Map;
    final token = delta['content'] as String?;
    if (token != null && token.isNotEmpty) yield token;
  }
}
```

### Уровень 2: aq_subject_runtime — LlmAgentExecutor
`executeStream()` использует реальный streaming от LLM:
- Токены эмитятся по мере получения
- Tool calls обрабатываются когда stream завершён (tool calls не стримятся в OpenAI)

### Уровень 3: SubjectSession.sendStream()
Уже делегирует к `LlmAgentExecutor.executeStream()` — изменений не нужно.

## Ограничение

Tool calls в OpenAI streaming приходят как `delta.tool_calls` — накапливаются
по частям. Нужно буферизировать до завершения tool call, потом выполнять.
Это усложняет реализацию — два режима: streaming text + buffered tool calls.

## Файлы

| Файл | Изменение |
|---|---|
| `aq_tool_runtime/lib/src/handlers/llm/openai_compatible_llm_handler.dart` | +executeStream() |
| `aq_subject_runtime/lib/src/executors/llm_agent_executor.dart` | переписать executeStream() |

## Критерий завершения

- Первый токен приходит клиенту до завершения полного ответа
- Tool calls работают корректно в streaming режиме
- Тесты PASS
