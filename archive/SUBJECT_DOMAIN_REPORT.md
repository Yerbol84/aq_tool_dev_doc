# Отчёт о реализации: Subject Domain

> **Дата:** 2026-04-28  
> **Статус:** ✅ ЗАВЕРШЕНО (модели и интерфейсы)

---

## ✅ Что реализовано

### Модели (aq_schema/lib/subject/models/)

1. **subject_kind.dart** — Enum типов Subject (llmEndpoint, gitRepo, aqGraph, etc)
2. **subject_metadata.dart** — Метаданные (name, namespace, version, exposeAsTool)
3. **subject_interface.dart** — Протокол взаимодействия (stdio, http, mcp)
4. **subject_runtime.dart** — Настройки runtime (Docker, WASM, LocalFS)
5. **subject_capabilities.dart** — Требуемые capabilities
6. **subject_spec.dart** — Полная спецификация (kind + source + interface + tools)
7. **subject_descriptor.dart** — Полное описание (metadata + spec)
8. **subject_record.dart** — VersionedStorable для data_layer ✅
9. **subject_input.dart** — Входные данные
10. **subject_output.dart** — Выходные данные
11. **subject_dependency_graph.dart** — Граф зависимостей + детекция циклов ✅

### Интерфейсы (aq_schema/lib/subject/interfaces/)

1. **i_subject_session.dart** — Интерфейс сессии выполнения
2. **i_aq_subject_registry.dart** — Интерфейс реестра Subject

### Barrel файл

- **subject.dart** — Экспорт всех моделей и интерфейсов

---

## 🎯 Ключевые принципы (соблюдены)

### 1. Типизация ✅
- Никаких `dynamic` без причины
- Все строки через `.keys` классы
- Sealed classes для событий (`SubjectSessionEvent`)
- Enum для типов (`SubjectKind`)

### 2. Версионирование ✅
- `SubjectRecord implements VersionedStorable`
- Использование `Semver` из data_layer
- Документация по использованию `versionedRepository<SubjectRecord>()`

### 3. Граф зависимостей ✅
- `SubjectDependencyGraph` — детекция циклов через DFS
- Вычисление уровня вложенности (0-3)
- Исключения: `CyclicDependencyException`, `MaxDepthExceededException`

### 4. Dependency Inversion ✅
- Интерфейсы в `aq_schema`
- Реализация будет в `aq_subject_registry`
- Singleton через `IAQSubjectRegistry.instance`

### 5. Документация ✅
- Каждый файл имеет header с описанием
- Примеры использования в комментариях
- Ссылки на `doc/IMPLEMENTATION_ISSUES.md` для открытых вопросов

---

## ⚠️ Открытые вопросы

См. `doc/IMPLEMENTATION_ISSUES.md`:

1. **SubjectInterface.protocol** — String или Enum?
2. **SubjectSpec.source** — Map<String, dynamic> или типизированный?
3. **SubjectDependencyGraph** — где хранить (память или БД)?

---

## 📊 Статистика

- **Файлов создано:** 13
- **Строк кода:** ~1200
- **Интерфейсов:** 2
- **Моделей:** 11
- **Исключений:** 4

---

## 🔄 Следующие шаги

1. ✅ Subject domain — ЗАВЕРШЕНО
2. ⏳ Sandbox domain — СЛЕДУЮЩИЙ
3. ⏳ Реализация `aq_subject_registry`
4. ⏳ Реализация `aq_sandbox`
5. ⏳ Интеграция с `aq_tool_runtime`

---

**Subject domain готов к использованию!**
