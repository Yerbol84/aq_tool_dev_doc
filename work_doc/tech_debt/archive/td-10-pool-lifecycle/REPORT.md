# TD-10 — REPORT

## Статус: ✅ ВЫПОЛНЕНО

## Проблема

`SubjectToolExecutor._pools` — статическая карта. `disposePool()` и `disposeAll()`
существовали, но нигде не вызывались. Пулы сессий Subject-as-Tool жили вечно → memory leak.

При dispose родительской сессии A пул дочернего Subject B не освобождался.
Прямая зависимость `aq_subject_runtime → aq_tool_runtime` запрещена — нужен порт.

## Решение

Три компонента:

**1. Порт `ISubjectToolPoolManager` в `aq_schema`**
```dart
abstract interface class ISubjectToolPoolManager {
  void trackUsage(String parentSessionId, String subjectId);
  Future<void> releaseForSession(String parentSessionId);
  Future<void> releasePool(String subjectId);
  Future<void> releaseAll();
}
```

**2. `SubjectToolExecutor` реализует порт (`aq_tool_runtime`)**
- Добавлена статическая карта `_sessionUsage: Map<String, Set<String>>`
- `trackUsage()` регистрирует subjectId при каждом вызове Subject-as-Tool
- `releaseForSession()` освобождает все пулы вызванных subjects
- `ToolRuntime.execute()` вызывает `trackUsage(sessionId, subjectId)` при `SubjectToolSource`

**3. `SubjectSession.dispose()` вызывает `releaseForSession` (`aq_subject_runtime`)**
```dart
if (ISubjectToolPoolManager.isInitialized) {
  await ISubjectToolPoolManager.instance.releaseForSession(sessionId);
}
```

**4. Инициализация в точке сборки (`aq_tools_example_app`)**
```dart
ISubjectToolPoolManager.initialize(SubjectToolExecutor());
```

## Файлы

| Файл | Действие |
|---|---|
| `aq_schema/lib/subject/interfaces/i_subject_tool_pool_manager.dart` | создан (новый порт) |
| `aq_schema/lib/subject.dart` | экспорт (убран дублированный `i_quota_service`) |
| `aq_tool_runtime/lib/src/executors/subject_tool_executor.dart` | `implements ISubjectToolPoolManager` + `_sessionUsage` tracking |
| `aq_tool_runtime/lib/src/tool_runtime.dart` | `trackUsage()` при `SubjectToolSource` |
| `aq_subject_runtime/lib/src/subject_session.dart` | `releaseForSession()` в `dispose()` |
| `aq_tools_example_app/bin/sandbox_bootstrap.dart` | инициализация синглтона |

## Тесты

12 + 1 + 15 + 16 + 4 = 48 PASS. No issues.
