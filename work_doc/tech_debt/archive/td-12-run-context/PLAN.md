# TD-12 — RunContext: убрать живые ресурсы

## Проблема

`RunContext` — value object (`final class`, `const` конструктор), но содержит
`IReadableFsContext`, `IWritableFsContext`, `INetContext`, `IProcContext` — живые объекты.
Value object не имеет lifecycle. Нет явного владельца ресурсов.
Ресурсы дублируются в `RunContext` и `SandboxResources` одновременно.

## Решение

Убрать живые ресурсы из `RunContext`. Оставить только метаданные:
```dart
final class RunContext {
  final String runId;
  final String sandboxId;
  final String sessionId;
  final SandboxPolicy? policy;
  final Map<String, String> env;
  // Без fsRead, fsWrite, net, proc
}
```

Tool handlers получают ресурсы через `SandboxResources`, передаваемый отдельно.

## Impact

Это breaking change. Все tool handlers в `aq_tool_runtime` используют `context.fs`, `context.net`.
Нужно обновить сигнатуры `IToolHandler.execute()` и все реализации.

## Что нужно сделать

### aq_schema
1. `RunContext` — убрать `fsRead`, `fsWrite`, `net`, `proc`
2. `IToolHandler.execute(ToolInput, RunContext)` → `IToolHandler.execute(ToolInput, RunContext, SandboxResources)`
3. `IToolRuntimeExecutor.execute(...)` — добавить `SandboxResources`

### aq_tool_runtime
4. Все handlers (`WriteFileHandler`, `ReadFileHandler`, etc.) — использовать `resources.fsWrite` вместо `context.fs`
5. `ToolRuntime.execute()` — передавать `SandboxResources`

### aq_subject_runtime
6. `RestrictedToolExecutor` — хранить и передавать `SandboxResources`

### aq_subject_registry
7. `SubjectRegistryClient.createSession()` — передавать `resources` в executor

## Файлы

| Файл | Изменение |
|---|---|
| `aq_schema/lib/sandbox/models/run_context.dart` | убрать живые ресурсы |
| `aq_schema/lib/tools/interfaces/i_tool_handler.dart` | +SandboxResources параметр |
| `aq_schema/lib/tools/interfaces/i_tool_runtime_executor.dart` | +SandboxResources параметр |
| `aq_tool_runtime/lib/src/handlers/*.dart` | использовать resources |
| `aq_tool_runtime/lib/src/tool_runtime.dart` | передавать resources |
| `aq_subject_runtime/lib/src/restricted_tool_executor.dart` | хранить resources |

## Критерий завершения

- `RunContext` не содержит живых объектов
- `SandboxResources` — единственный владелец fs/net/proc
- Все тесты PASS
