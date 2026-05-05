# TD-01/02 — Persistence: vault реализации репозиториев

## Статус

⏳ Ожидает подключения dart_vault. Пока используются in-memory реализации.
In-memory достаточны для разработки и тестирования.

## Текущее состояние (правильное)

Архитектура корректна:
- Порты определены: `ISubjectRepository`, `IToolRepository`, `ISubjectSessionRepository`
- In-memory реализации подключены через `AQPlatformContext`
- Все пакеты работают через порты — vault подключается заменой реализации

## Что нужно когда dart_vault будет доступен

### aq_subject_registry
```dart
final class VaultSubjectRepository implements ISubjectRepository {
  final VersionedRepository<SubjectRecord> _repo;

  VaultSubjectRepository() : _repo = IDataLayer.instance.versioned(
    collection: 'subjects',
    fromMap: SubjectRecord.fromJson,
  );

  @override
  Future<void> save(SubjectRecord r) => _repo.save(r);

  @override
  Future<SubjectRecord?> findById(String id) => _repo.findById(id);
  // ...
}
```

### aq_tool_registry
Аналогично `VaultToolRepository implements IToolRepository`.

### aq_subject_registry
`VaultSubjectSessionRepository implements ISubjectSessionRepository`.

## Имитация задержки в in-memory (для реалистичного тестирования)

Добавить опциональную задержку в in-memory реализации:
```dart
final class InMemorySubjectRepository implements ISubjectRepository {
  final Duration _simulatedDelay;

  InMemorySubjectRepository({Duration simulatedDelay = Duration.zero})
      : _simulatedDelay = simulatedDelay;

  @override
  Future<SubjectRecord?> findById(String id) async {
    if (_simulatedDelay > Duration.zero) {
      await Future.delayed(_simulatedDelay);
    }
    return _store[id]?.lastOrNull;
  }
  // ...
}
```

## Файлы (когда vault доступен)

| Файл | Изменение |
|---|---|
| `aq_subject_registry/lib/src/vault_subject_repository.dart` | новый |
| `aq_tool_registry/lib/src/vault_tool_repository.dart` | новый |
| `aq_subject_registry/lib/src/vault_subject_session_repository.dart` | новый |
| `aq_tools_example_app/bin/sandbox_bootstrap.dart` | переключить на vault реализации |

## Критерий завершения

- Перезапуск сервиса не теряет данные
- Все тесты PASS с vault реализациями
