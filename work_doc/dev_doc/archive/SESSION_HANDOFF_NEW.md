# SESSION_HANDOFF — AQ Platform

> Рабочая директория: /my_dir/work_dir

---

## Контекст проекта

AQ Platform — execution platform for AI subjects. Dart монорепо.  
Три независимые плоскости: Subject Plane / Tool Plane / Sandbox Plane.  
Все пакеты зависят только от `aq_schema`. DIP соблюдён строго.

---

## Обязательные правила (читать перед началом)

```
/my_dir/work_dir/aq_platform_ai_rules/package_work_rules.xml   ← ГЛАВНОЕ: scope, clarify_before_act
/my_dir/work_dir/aq_platform_ai_rules/dip_ports_rules.xml      ← DIP, синглтоны, порты
/my_dir/work_dir/aq_platform_ai_rules/dart_constants_rules.xml ← Model.keys, нет хардкода
/my_dir/work_dir/aq_platform_ai_rules/package_design_rules.xml ← структура пакетов
/my_dir/work_dir/aq_platform_ai_rules/agent_framework.xml      ← навыки агента
/my_dir/work_dir/aq_platform_ai_rules/sandbox_tools_subject_rules.xml   ← Sandbox/Tools/Subject плоскости
/my_dir/work_dir/aq_platform_ai_rules/declarative_naming_rules.xml     ← именование переменных/типов/полей
/my_dir/work_dir/aq_platform_ai_rules/omniroute_connection_skill.xml   ← подключение к OmniRoute LLM (паттерны, диагностика)
```

**Ключевые правила:**
- Одна сессия = один пакет
- `aq_schema` — только чтение (кроме случаев когда задача явно про схему)
- Чужие слои (dart_vault, aq_security) — только через порты, не читать изнутри
- Размытая задача → сначала уточняющий вопрос, не действие
- Dart: `/opt/flutter/bin/dart`

---

## Архитектурные документы

```
/my_dir/work_dir/work_doc/dev_doc/PLATFORM_VISION.md          ← общее видение
/my_dir/work_dir/work_doc/dev_doc/ARCHITECTURE_REVIEW.md      ← аудит архитектуры
/my_dir/work_dir/work_doc/dev_doc/POST_AUDIT_RESOLUTION_PLAN.md ← ГЛАВНЫЙ ПЛАН РАБОТЫ
```

---

## Пакеты

```
aq_schema          /my_dir/work_dir/aq_schema
aq_tool_registry   /my_dir/work_dir/aq_tool_registry
aq_tool_runtime    /my_dir/work_dir/aq_tool_runtime
aq_sandbox         /my_dir/work_dir/aq_sandbox
aq_subject_runtime /my_dir/work_dir/aq_subject_runtime
aq_subject_registry /my_dir/work_dir/aq_subject_registry
aq_mcp             /my_dir/work_dir/aq_mcp
aq_tools_example_app /my_dir/work_dir/aq_tools_example_app  ← точка сборки
```

---

## Статус выполнения плана

### ✅ Этап 1 — ВЫПОЛНЕН

- **P-08** ✅ Mutex в GitRepoProvisioner (`aq_sandbox`)
- **P-07** ✅ Tool output size contract — `maxOutputBytes` в `ToolContract`, truncation в `ToolRuntime`

### ✅ Этап 2 — ВЫПОЛНЕН (с tech debt)

- **P-02** ✅ Порты `ISubjectRepository`, `IToolRepository` созданы. In-memory реализации подключены.
  - ⚠️ TD-01: реальный vault не подключён — данные теряются при перезапуске
- **P-03** ✅ `ISubjectSessionRepository` + `cleanupOrphanedSessions()` в `SubjectRegistryClient`
  - ⚠️ TD-02: in-memory — сессии не переживают перезапуск

### ✅ Этап 3 — ВЫПОЛНЕН (с tech debt)

- **P-04** ✅ `sendStream` реализован через `async*` в `LlmAgentExecutor` + `SubjectSession`
  - ⚠️ TD-05: не настоящий SSE streaming — LLM ждёт полного ответа. `OpenAiCompatibleLlmHandler` не поддерживает `stream: true` (другой пакет, отдельная задача)
- **P-06** ✅ `SubjectSessionPool` в `aq_tool_runtime` — `acquire/release/dispose`
- **P-05** ⏭️ ПРОПУЩЕН — breaking change, зависит от P-01 (нужен отдельный этап)
- **P-11** ✅ Integration тесты — 4 теста в `aq_tools_example_app/test/integration/full_flow_test.dart`

### ✅ Этап 4 — ЧАСТИЧНО

- **P-01** ✅ `AQPlatformContext` (zone-local DI) в `aq_schema/lib/core/aq_platform_context.dart`
  - ⚠️ `sandbox_bootstrap.dart` не обновлён — не инициализирует новые репозитории
- **P-09** ⬜ НЕ НАЧАТ — Docker HTTP API вместо CLI
- **P-10** ⬜ НЕ НАЧАТ — SubjectKind extensible registry

---

## Продолжать отсюда → P-09

### P-09 — Docker HTTP API вместо CLI

- Файл: `aq_sandbox/lib/src/handles/docker_sandbox_handle.dart`
- Что: заменить `Process.run('docker', ...)` на HTTP запросы к `/var/run/docker.sock`
- Почему: нет structured errors, нет connection pooling, shell injection риск
- Dart `HttpClient` поддерживает Unix sockets через `connectionFactory`

### P-10 — SubjectKind extensible registry

- Файлы: `aq_schema/lib/subject/models/subject_kind.dart` + `aq_subject_runtime/lib/src/subject_session.dart`
- Что: заменить enum на value object + `ISubjectExecutorRegistry`
- Почему: добавить новый kind = изменить enum в `aq_schema` = пересобрать все пакеты

### P-05 — RunContext / SandboxResources разделение (после P-09/P-10)

- Файлы: `aq_schema/lib/sandbox/models/run_context.dart` + `aq_sandbox/lib/src/handles/base_sandbox_handle.dart`
- Что: отделить value object (метаданные) от живых ресурсов (`SandboxResources`)
- Почему: `RunContext` содержит живые объекты без явного ownership

---

## Tech Debt (зафиксированный)

| ID | Описание | Severity | Условие удаления |
|---|---|---|---|
| TD-01 | In-memory Subject/Tool Registry — данные теряются при перезапуске | CRITICAL | Подключить dart_vault к `ISubjectRepository`/`IToolRepository` |
| TD-02 | In-memory Session Repository — orphaned cleanup работает только в рамках одного запуска | HIGH | Подключить dart_vault к `ISubjectSessionRepository` |
| TD-04 | LocalFS без OS isolation — ProcContext не ограничен chroot | MEDIUM | P-12: SandboxIsolationLevel |
| TD-05 | sendStream — fake streaming, LLM ждёт полного ответа | HIGH | Добавить `stream: true` в `OpenAiCompatibleLlmHandler` (aq_tool_runtime) |
| TD-06 | SubjectKind остался enum — новый kind требует изменения aq_schema | LOW | P-10 полная реализация: SubjectKind → value object |
| TD-07 | Нет quota service | LOW | P-15 |
| TD-08 | `IToolExecutorFactory`, `IToolHandlerRegistry`, `ISubjectExecutorRegistry` не в `AQPlatformContext` — тесты не полностью изолированы | MEDIUM | Добавить в AQPlatformContext |
| TD-09 | sandbox_bootstrap.dart не инициализирует ISubjectRepository, IToolRepository, ISubjectSessionRepository | MEDIUM | Обновить bootstrap |
| TD-10 | `SubjectToolExecutor._pools` — статическая карта, не очищается при dispose родительской сессии | MEDIUM | Привязать lifecycle пула к SubjectSession.dispose() |
| TD-11 | `SandboxResources.dispose()` — пустой метод, ресурсы не закрываются | LOW | Добавить IDisposable к IFsContext/INetContext/IProcContext |
| TD-12 | P-05 неполный: `RunContext` по-прежнему содержит живые ресурсы (fsRead/fsWrite/net/proc) | MEDIUM | Убрать живые ресурсы из RunContext, оставить только метаданные |
| TD-13 | P-13 не реализован: LlmAgentExecutor жёстко привязан к OpenAI формату | MEDIUM | ILlmResponseAdapter |
| TD-14 | P-14 не реализован: нет health check для субъектов | MEDIUM | SubjectHealthStatus + checkHealth() |

---

## Текущее состояние пакетов

```bash
cd /my_dir/work_dir && for pkg in aq_schema aq_tool_registry aq_sandbox aq_tool_runtime aq_subject_runtime aq_subject_registry aq_mcp; do echo -n "$pkg: "; /opt/flutter/bin/dart analyze $pkg 2>&1 | grep -E "No issues|[0-9]+ issue"; done
```

## Тесты

```bash
cd /my_dir/work_dir/aq_sandbox          && /opt/flutter/bin/dart test  # 15 PASS
cd /my_dir/work_dir/aq_tool_runtime     && /opt/flutter/bin/dart test  # 12 PASS
cd /my_dir/work_dir/aq_subject_runtime  && /opt/flutter/bin/dart test  # 1 PASS
cd /my_dir/work_dir/aq_subject_registry && /opt/flutter/bin/dart test  # 16 PASS
cd /my_dir/work_dir/aq_tools_example_app && /opt/flutter/bin/dart test # 4 PASS (integration)
```
