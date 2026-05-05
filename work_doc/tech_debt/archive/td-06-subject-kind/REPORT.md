# TD-06 — REPORT

## Статус: ✅ ВЫПОЛНЕНО

## Проблема

`SubjectKind` был `enum`. Добавить новый kind = изменить enum в `aq_schema` = пересобрать все пакеты.

## Решение

```dart
// Value object — сравнивается по value, не по identity
final class SubjectKind {
  final String value;
  const SubjectKind(this.value);

  @override bool operator ==(Object other) => other is SubjectKind && other.value == value;
  @override int get hashCode => value.hashCode;

  // Никогда не бросает исключение — неизвестный kind просто создаётся
  static SubjectKind parse(String value) => SubjectKind(value);
}

// Стандартные kinds — обратная совместимость
abstract final class SubjectKinds {
  static const SubjectKind llmAgent = SubjectKind('llm_agent');
  static const SubjectKind gitRepo  = SubjectKind('git_repo');
  // ... все 10 kinds
}
```

Новый kind добавляется без изменения платформы:
```dart
ISubjectExecutorRegistry.instance.register(SubjectKind('my_custom_kind'), MyExecutor());
```

## Что изменилось

| Файл | Изменение |
|---|---|
| `aq_schema/lib/subject/models/subject_kind.dart` | `enum` → `final class SubjectKind` + `abstract final class SubjectKinds` |
| `aq_subject_runtime/lib/src/subject_session.dart` | `SubjectKind.llmAgent` → `SubjectKinds.llmAgent` |
| `aq_subject_runtime/lib/src/executors/subject_executor_adapters.dart` | то же |
| `aq_subject_runtime/test/llm_agent_executor_test.dart` | то же |
| `aq_subject_registry/lib/src/subject_registry_client.dart` | `SubjectKind.llmAgent/gitRepo` → `SubjectKinds.*` |
| `aq_tools_example_app/bin/*.dart` (12 файлов) | `SubjectKind.llmAgent` → `SubjectKinds.llmAgent` |
| `aq_tools_example_app/test/integration/full_flow_test.dart` | то же |

`i_subject_executor.dart` — не изменялся, сигнатуры `register(SubjectKind, ...)` уже корректны.

## Тесты

1 + 16 + 15 + 12 + 4 = 48 PASS. No issues.
