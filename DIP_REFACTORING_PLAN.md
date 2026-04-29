# DIP Refactoring Plan

> **Версия:** 1.0  
> **Дата:** 2026-04-29  
> **Правила:** dip_ports_rules.xml  
> **Цель:** Устранить прямые зависимости между пакетами. Все взаимодействия через порты в aq_schema.

---

## Текущие нарушения

| # | Нарушение | Пакет-нарушитель | Зависит от |
|---|---|---|---|
| V1 | `LlmToolKeys` живёт в `aq_tool_runtime`, используется в `aq_subject_runtime` | `aq_subject_runtime` | `aq_tool_runtime` |
| V2 | `McpRegistrar` принимает `ToolRuntime` напрямую | `aq_mcp` | `aq_tool_runtime` |
| V3 | `SubjectRegistryClient` создаёт `SubjectSession` и `RestrictedToolExecutor` напрямую | `aq_subject_registry` | `aq_subject_runtime` |
| V4 | `SubjectRegistryClient` создаёт `SandboxProvider` напрямую | `aq_subject_registry` | `aq_sandbox` |
| V5 | `ISandboxProvider` существует без синглтона | `aq_schema` | — |

---

## Целевой граф зависимостей

```
aq_schema          ← все зависят, сам ни от кого
aq_tool_registry   → aq_schema
aq_sandbox         → aq_schema
aq_tool_runtime    → aq_schema
aq_subject_runtime → aq_schema
aq_mcp             → aq_schema  (убрать aq_tool_runtime)
aq_subject_registry → aq_schema (убрать aq_subject_runtime, aq_sandbox)
aq_example_app     → все пакеты (единственная точка сборки)
```

---

## Фазы исправления

### Фаза 1 — aq_schema: добавить порты и синглтоны

- [x] 1.1 Перенести `LlmToolKeys` из `aq_tool_runtime` в `aq_schema/lib/tools/constants/`
- [x] 1.2 Добавить синглтон в `ISandboxProvider` (уже есть, нужен паттерн)
- [x] 1.3 Создать `IToolHandlerRegistry` с синглтоном
- [x] 1.4 Создать `ISubjectSessionFactory` с синглтоном
- [x] 1.5 Экспортировать новые интерфейсы из barrel файлов

### Фаза 2 — aq_tool_runtime: реализовать новые порты

- [x] 2.1 `ToolRuntime implements IToolHandlerRegistry`
- [x] 2.2 Убрать `LlmToolKeys` (теперь в aq_schema, re-export)
- [x] 2.3 Обновить barrel export

### Фаза 3 — aq_subject_runtime: убрать зависимость на aq_tool_runtime

- [x] 3.1 Создать `SubjectSessionFactory implements ISubjectSessionFactory`
- [x] 3.2 Обновить импорты `LlmToolKeys` → из `aq_schema`
- [x] 3.3 Убрать `aq_tool_runtime` из `pubspec.yaml`
- [x] 3.4 Экспортировать `SubjectSessionFactory` из barrel

### Фаза 4 — aq_mcp: убрать зависимость на aq_tool_runtime

- [x] 4.1 `McpRegistrar` использует `IToolHandlerRegistry.instance`
- [x] 4.2 Убрать `CircuitBreakerConfig` из `McpRegistrar`
- [x] 4.3 Убрать `aq_tool_runtime` из `pubspec.yaml`

### Фаза 5 — aq_subject_registry: убрать зависимости на aq_subject_runtime и aq_sandbox

- [x] 5.1 `SubjectRegistryClient` использует `ISubjectSessionFactory.instance`
- [x] 5.2 `SubjectRegistryClient` использует `ISandboxProvider.instance`
- [x] 5.3 Убрать `aq_subject_runtime` и `aq_sandbox` из `pubspec.yaml`

### Фаза 6 — aq_example_app: инициализация синглтонов

- [x] 6.1 Все примеры инициализируют синглтоны в `main()`
- [x] 6.2 Порядок инициализации соблюдён

### Фаза 7 — Проверка

- [x] 7.1 `dart analyze` — 0 errors во всех пакетах
- [x] 7.2 Все примеры запущены и работают
- [x] 7.3 Каждый пакет зависит только от `aq_schema`

---

## Критерий успеха

```bash
# Каждый пакет зависит только от aq_schema
grep "aq_" dev/aq_mcp/pubspec.yaml
# → aq_schema: path: ../aq_schema  (только это)

grep "aq_" dev/aq_subject_registry/pubspec.yaml
# → aq_schema: path: ../aq_schema  (только это)

grep "aq_" dev/aq_subject_runtime/pubspec.yaml
# → aq_schema: path: ../aq_schema  (только это)
```
