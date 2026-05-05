# TD-06 — SubjectKind: enum → value object

## Проблема

`SubjectKind` — enum. Добавить новый kind = изменить enum в `aq_schema` = пересобрать все пакеты.
Marketplace требует добавления kinds без изменения платформы.

## Решение

```dart
// aq_schema: value object вместо enum
final class SubjectKind {
  final String value;
  const SubjectKind(this.value);

  @override
  bool operator ==(Object other) => other is SubjectKind && other.value == value;
  @override
  int get hashCode => value.hashCode;
  @override
  String toString() => value;

  static SubjectKind parse(String v) => SubjectKind(v); // не бросает ArgumentError
}

// Константы остаются — обратная совместимость
abstract final class SubjectKinds {
  static const llmAgent    = SubjectKind('llm_agent');
  static const gitRepo     = SubjectKind('git_repo');
  static const dockerImage = SubjectKind('docker_image');
  // ...все текущие kinds
}
```

## Impact

Breaking change. Все `SubjectKind.llmAgent` → `SubjectKinds.llmAgent`.
Затрагивает: `aq_schema`, `aq_subject_runtime`, `aq_subject_registry`, все примеры.

## Файлы

| Файл | Изменение |
|---|---|
| `aq_schema/lib/subject/models/subject_kind.dart` | enum → value object + SubjectKinds |
| `aq_schema/lib/subject/models/subject_spec.dart` | обновить fromJson |
| `aq_subject_runtime/lib/src/subject_session.dart` | SubjectKind.llmAgent → SubjectKinds.llmAgent |
| `aq_subject_runtime/lib/src/executors/subject_executor_adapters.dart` | то же |
| `aq_subject_registry/lib/src/subject_registry_client.dart` | то же |
| `aq_tools_example_app/bin/*.dart` | все примеры |
| `aq_tools_example_app/test/integration/*.dart` | тесты |

## Критерий завершения

- `SubjectKind.parse('custom_kind')` не бросает исключение
- Все существующие kinds работают через `SubjectKinds.*`
- Новый kind регистрируется только через `ISubjectExecutorRegistry.register()`
- Тесты PASS
