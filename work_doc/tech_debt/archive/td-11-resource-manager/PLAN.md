# TD-11 — ResourceManager: внутренний сервис Sandbox Plane

## Проблема

`SandboxResources.dispose()` — пустой метод. `IFsContext`, `INetContext`, `IProcContext`
не имеют `close()`. Когда появятся реальные соединения (DB pool, WebSocket, gRPC) —
ресурсы не будут закрыты.

## Архитектурный контекст

По аналогии с мировыми практиками:
- Java: `AutoCloseable` + try-with-resources
- Go: `defer resource.Close()`
- Kubernetes: finalizers — ресурс не удаляется пока не закрыт

Правильный паттерн для нас: **ResourceManager** как внутренний сервис Sandbox Plane.
Он регистрирует все открытые ресурсы и закрывает их при dispose sandbox.
Аналог `DisposeBag` / `CompositeDisposable`.

## Решение

### aq_schema: IDisposable
```dart
abstract interface class IDisposable {
  Future<void> dispose();
  bool get isDisposed;
}
```

### aq_schema: IFsContext, INetContext, IProcContext
Расширить `IDisposable`:
```dart
abstract interface class IWritableFsContext implements IReadableFsContext, IDisposable {}
abstract interface class INetContext implements IDisposable {}
abstract interface class IProcContext implements IDisposable {}
```

### aq_sandbox: SandboxResourceManager
Внутренний сервис Sandbox Plane:
```dart
final class SandboxResourceManager {
  final List<IDisposable> _resources = [];

  void track(IDisposable resource) => _resources.add(resource);

  Future<void> disposeAll() async {
    for (final r in _resources.reversed) {
      if (!r.isDisposed) await r.dispose();
    }
    _resources.clear();
  }
}
```

### aq_sandbox: SandboxResources
Использует `SandboxResourceManager`:
```dart
Future<void> dispose() async {
  if (_disposed) return;
  _disposed = true;
  await _manager.disposeAll();
}
```

### aq_sandbox: LocalFsContext, SimpleNetContext, SimpleProcContext
Реализовать `IDisposable`.

## Зависимость

Требует TD-12 (RunContext без живых ресурсов) — иначе ресурсы в двух местах.

## Файлы

| Файл | Изменение |
|---|---|
| `aq_schema/lib/sandbox/interfaces/i_disposable.dart` | новый |
| `aq_schema/lib/sandbox/interfaces/i_fs_context.dart` | +IDisposable |
| `aq_schema/lib/sandbox/interfaces/i_net_context.dart` | +IDisposable |
| `aq_schema/lib/sandbox/interfaces/i_proc_context.dart` | +IDisposable |
| `aq_sandbox/lib/src/resource_manager.dart` | новый |
| `aq_sandbox/lib/src/contexts/*.dart` | реализовать IDisposable |
| `aq_schema/lib/sandbox/models/sandbox_resources.dart` | использовать manager |

## Критерий завершения

- `SandboxResources.dispose()` реально закрывает все ресурсы
- Все контексты реализуют `IDisposable`
- Тесты PASS
