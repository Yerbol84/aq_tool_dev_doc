# TD-12 — REPORT

## Статус: ✅ ВЫПОЛНЕНО

## Решение

`SandboxResources` стал полем `RunContext`:

```dart
final class RunContext {
  final String runId, sandboxId, sessionId;
  final SandboxPolicy? policy;
  final Map<String, String> env;
  final SandboxResources resources;  // ← физика sandbox

  // Геттеры для обратной совместимости
  IWritableFsContext? get fs    => resources.fsWrite;
  IReadableFsContext? get fsRead => resources.fsRead;
  INetContext?        get net   => resources.net;
  IProcContext?       get proc  => resources.proc;
}
```

## Что изменилось

- `RunContext` содержит `SandboxResources` как поле
- `IToolHandler.execute(input, context)` — сигнатура **не изменилась**
- `SubjectSession.dispose()` вызывает `context.resources.dispose()`
- `BaseSandboxHandle.createContext()` создаёт `RunContext` с `resources` внутри
- Геттеры `context.fs/net/proc` — обратная совместимость со всем существующим кодом

## Почему это правильно

Аналог Go `context.Context` — один объект несёт весь контекст выполнения.
Нет Shotgun Surgery — сигнатуры методов не меняются при добавлении новых ресурсов.

## Тесты

15 + 12 + 1 + 16 + 4 = 48 PASS. No issues.
