# TD-10 — SubjectSessionPool: lifecycle привязан к родительской сессии

## Проблема

`SubjectToolExecutor._pools` — статическая карта. `disposeAll()` и `disposePool()`
существуют но нигде не вызываются. Пулы живут вечно → memory leak.

## Архитектурный контекст

Subject A вызывает Subject B как tool → создаётся пул сессий B.
Пул должен жить пока жива сессия A. При dispose A → dispose пула B.

Проблема: `SubjectSession` (aq_subject_runtime) не знает какие subjectId
были вызваны как tools через `SubjectToolExecutor` (aq_tool_runtime).
Разные пакеты — нельзя прямую зависимость.

## Решение через порт

### aq_schema: ISubjectToolPoolManager
```dart
abstract interface class ISubjectToolPoolManager {
  static ISubjectToolPoolManager? _instance;
  static ISubjectToolPoolManager get instance => ...;
  static void initialize(ISubjectToolPoolManager impl) => ...;
  static void reset() => _instance = null;

  /// Освободить пул для subjectId.
  Future<void> releasePool(String subjectId);

  /// Освободить все пулы (при shutdown).
  Future<void> releaseAll();
}
```

### aq_tool_runtime: SubjectToolExecutor
Реализует `ISubjectToolPoolManager`:
```dart
final class SubjectToolExecutor implements ISubjectToolPoolManager {
  static final Map<String, SubjectSessionPool> _pools = {};

  @override
  Future<void> releasePool(String subjectId) => disposePool(subjectId);

  @override
  Future<void> releaseAll() => disposeAll();
}
```

### aq_subject_runtime: SubjectSession.dispose()
```dart
if (ISubjectToolPoolManager.isInitialized) {
  // освобождаем пулы всех subjectId которые были вызваны как tools
  // из этой сессии — через sessionId tracking
}
```

Но SubjectSession не знает какие subjectId вызывались. Нужен tracking.

### Tracking через RunContext.env или отдельный реестр

Вариант: `SubjectToolCallTracker` — per-session список вызванных subjectId.
`_BoundSubjectToolExecutor.execute()` регистрирует subjectId при каждом вызове.
`SubjectSession.dispose()` получает список и вызывает `releasePool` для каждого.

## Файлы

| Файл | Изменение |
|---|---|
| `aq_schema/lib/subject/interfaces/i_subject_tool_pool_manager.dart` | новый порт |
| `aq_schema/lib/subject.dart` | экспорт |
| `aq_tool_runtime/lib/src/executors/subject_tool_executor.dart` | implements ISubjectToolPoolManager |
| `aq_subject_runtime/lib/src/subject_session.dart` | вызов releasePool при dispose |
| `aq_schema/lib/core/aq_platform_context.dart` | +subjectToolPoolManager поле |

## Критерий завершения

- При dispose SubjectSession → все пулы subjectId вызванных как tools освобождаются
- Нет memory leak при долгой работе
- Тесты PASS
