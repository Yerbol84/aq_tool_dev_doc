# Проблемы и вопросы реализации

> Этот файл содержит вопросы и неясности которые возникают при реализации.
> Каждая проблема должна быть решена перед финализацией.

## Открытые вопросы

_(все вопросы решены)_

---

## Решённые вопросы

### 1. SubjectInterface — protocol типизация ✅

**Проблема:** SubjectInterface содержит `protocol: String`. Это строка, но должна быть типизирована?

**Решение:** **C) Sealed class `SubjectProtocol`** (расширяемый + типобезопасный)

Реализовано в `subject/models/subject_protocol.dart`:
- Базовые протоколы: `StdioProtocol`, `HttpProtocol`, `McpProtocol`, etc
- Расширяемость через `CustomProtocol(String value)`
- Типобезопасность через sealed class

---

### 2. SubjectSpec.source — dynamic или типизированный? ✅

**Проблема:** `source` содержит разные данные для разных kinds.

**Решение:** **B) Sealed class `SubjectSource`** с подтипами для каждого kind

Реализовано в `subject/models/subject_source.dart`:
- `LlmEndpointSource`, `GitRepoSource`, `DockerImageSource`, etc
- Каждый kind имеет свой типизированный Source
- Валидация на этапе компиляции

---

### 3. SubjectDependencyGraph — где хранить? ✅

**Проблема:** Граф зависимостей нужен при регистрации Subject. Где он живёт?

**Решение:** **C) Вычисляется на лету из SubjectRecord.tools**

Обоснование:
- Граф можно восстановить из `SubjectRecord.descriptor.spec.tools`
- Не нужно дублировать данные в БД
- При старте Registry восстанавливает граф из всех SubjectRecord
- В памяти Registry для быстрой валидации
