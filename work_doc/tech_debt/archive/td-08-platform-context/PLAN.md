# TD-08 — AQPlatformContext: полный охват синглтонов

## Проблема

`IToolHandlerRegistry`, `IToolExecutorFactory`, `ISubjectExecutorRegistry` — чистые статические
синглтоны без делегации к `AQPlatformContext`. Параллельные тесты конфликтуют.
Клиент не знает через что обращаться — нет единого пути.

## Архитектурный контекст

Три плоскости:
- **Sandbox Plane** — `ISandboxProvider`
- **Tool Plane** — `IToolRuntimeExecutor`, `IToolHandlerRegistry`, `IToolExecutorFactory`, `IAQToolRegistrySimple`, `IToolRepository`
- **Subject Plane** — `IAQSubjectRegistry`, `ISubjectSessionFactory`, `ISubjectRepository`, `ISubjectSessionRepository`, `ISubjectExecutorRegistry`

`AQPlatformContext` — глобальный инициализатор, собирает все плоскости.
Один путь: через `AQPlatformContext` → порт → реализация.

## Что нужно сделать

### aq_schema: AQPlatformContext
Добавить три поля:
```dart
final IToolHandlerRegistry toolHandlerRegistry;
final IToolExecutorFactory toolExecutorFactory;
final ISubjectExecutorRegistry subjectExecutorRegistry;
```
Обновить `registerAsDefault()` и `resetAll()`.

### aq_schema: три интерфейса
Обновить `get instance` по паттерну:
```dart
static IToolHandlerRegistry get instance =>
    AQPlatformContext.current?.toolHandlerRegistry ??
    _instance ??
    (throw AssertionError('...'));
```

### aq_tools_example_app: bootstrap
Обновить `_makeContext()` в тесте и `bootstrapPlatform()` в `sandbox_bootstrap.dart` —
передавать все три реализации в `AQPlatformContext`.

## Файлы

| Файл | Изменение |
|---|---|
| `aq_schema/lib/core/aq_platform_context.dart` | +3 поля, обновить registerAsDefault/resetAll |
| `aq_schema/lib/tools/interfaces/i_tool_handler_registry.dart` | обновить get instance |
| `aq_schema/lib/tools/interfaces/i_tool_executor_factory.dart` | обновить get instance |
| `aq_schema/lib/subject/interfaces/i_subject_executor.dart` | обновить get instance |
| `aq_tools_example_app/test/integration/full_flow_test.dart` | передать в AQPlatformContext |
| `aq_tools_example_app/bin/sandbox_bootstrap.dart` | передать в AQPlatformContext |

## Критерий завершения

- `dart analyze` чистый по всем пакетам
- Integration тесты PASS
- В тесте нет инициализации синглтонов вне `AQPlatformContext.run()`
