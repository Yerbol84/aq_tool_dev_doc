# TD-11 — REPORT

## Статус: ✅ ВЫПОЛНЕНО

## Проблема

`SandboxResources.dispose()` был пустым методом (`// TECH_DEBT`).
Контексты `LocalFsContext`, `SimpleNetContext`, `SimpleProcContext`, `InMemoryFsContext`
не имели `dispose()` — при появлении реальных соединений они бы не закрывались.

## Что сделано

### aq_schema — новый интерфейс IDisposable
```dart
abstract interface class IDisposable {
  Future<void> dispose();
  bool get isDisposed;
}
```

### aq_schema — контексты расширяют IDisposable
- `IReadableFsContext implements IDisposable`
- `INetContext implements IDisposable`
- `IProcContext implements IDisposable`

### aq_schema — SandboxResources.dispose() реальный
Регистрирует ненулевые контексты при создании, закрывает в LIFO порядке:
```dart
Future<void> dispose() async {
  if (_disposed) return;
  _disposed = true;
  for (final disposable in _tracked.reversed) {
    if (!disposable.isDisposed) await disposable.dispose();
  }
}
```
`fsRead` не регистрируется дважды если совпадает с `fsWrite`.

### aq_sandbox — реализация IDisposable в 4 контекстах
- `LocalFsContext` — `bool _disposed` + `dispose()` + `isDisposed`
- `InMemoryFsContext` — то же
- `SimpleNetContext` — то же
- `SimpleProcContext` — то же

Сейчас `dispose()` помечает флаг — реальных соединений нет.
Контракт выполнен: место для закрытия `HttpClient`, DB pool и т.д. готово.

### aq_sandbox — SandboxResourceManager
Создан `aq_sandbox/lib/src/resource_manager.dart` — внешний трекер `IDisposable`.
Пригодится для TD-10 (pool lifecycle) и будущих расширений.

## Файлы

| Файл | Действие |
|---|---|
| `aq_schema/lib/sandbox/interfaces/i_disposable.dart` | создан |
| `aq_schema/lib/sandbox/interfaces/i_fs_context.dart` | `+IDisposable` |
| `aq_schema/lib/sandbox/interfaces/i_net_context.dart` | `+IDisposable` |
| `aq_schema/lib/sandbox/interfaces/i_proc_context.dart` | `+IDisposable` |
| `aq_schema/lib/sandbox.dart` | экспорт `i_disposable.dart` |
| `aq_schema/lib/sandbox/models/sandbox_resources.dart` | реальный `dispose()` |
| `aq_sandbox/lib/src/contexts/local_fs_context.dart` | `implements IDisposable` |
| `aq_sandbox/lib/src/contexts/in_memory_fs_context.dart` | `implements IDisposable` |
| `aq_sandbox/lib/src/contexts/simple_net_context.dart` | `implements IDisposable` |
| `aq_sandbox/lib/src/contexts/simple_proc_context.dart` | `implements IDisposable` |
| `aq_sandbox/lib/src/resource_manager.dart` | создан |

## Тесты

15 + 12 + 1 + 16 + 4 = 48 PASS. No issues.
