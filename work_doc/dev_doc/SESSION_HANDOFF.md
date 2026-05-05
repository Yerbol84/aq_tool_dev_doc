# SESSION_HANDOFF — AQ Platform

> Обновлено: 2026-05-03  
> Сверено с реальным кодом (не с документами предыдущих сессий)  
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
/my_dir/work_dir/aq_platform_ai_rules/declarative_naming_rules.xml     ← именование
/my_dir/work_dir/aq_platform_ai_rules/omniroute_connection_skill.xml   ← подключение к OmniRoute LLM
```

**Ключевые правила:**
- Одна сессия = один пакет
- `aq_schema` — только чтение (кроме случаев когда задача явно про схему)
- Размытая задача → сначала уточняющий вопрос, не действие
- Dart: `/opt/flutter/bin/dart`

---

## Пакеты

```
aq_schema            /my_dir/work_dir/aq_schema
aq_tool_registry     /my_dir/work_dir/aq_tool_registry
aq_tool_runtime      /my_dir/work_dir/aq_tool_runtime
aq_sandbox           /my_dir/work_dir/aq_sandbox
aq_subject_runtime   /my_dir/work_dir/aq_subject_runtime
aq_subject_registry  /my_dir/work_dir/aq_subject_registry
aq_mcp               /my_dir/work_dir/aq_mcp
aq_tools_example_app /my_dir/work_dir/aq_tools_example_app  ← точка сборки
```

---

## Что реально работает (сверено с кодом, май 2026)

- ✅ LLM агент (Gemini 2.0 Flash) с tool use в изолированном LocalFS sandbox
- ✅ write_file / read_file / list_files / http_request инструменты
- ✅ FsWriteCap / NetOutCap capability enforcement
- ✅ git clone + кеш через GitRepoProvisioner (mutex на параллельный clone)
- ✅ DockerSandboxHandle через HTTP API к `/var/run/docker.sock` (не CLI)
- ✅ Docker multiplexed stream демультиплексируется корректно (`_demultiplex`)
- ✅ WarmPool — 3 прогретых контейнера, 151ms acquire vs 7s cold start
- ✅ Параллельное выполнение задач в разных контейнерах
- ✅ Subject-as-Tool — агент A вызывает агент B как инструмент
- ✅ Граф зависимостей субъектов — детекция циклов, max depth=3
- ✅ CircuitBreaker — все состояния (closed/open/half-open)
- ✅ sendStream — настоящий SSE streaming через `INetContext.postStream()`
- ✅ SubjectSession.dispose() — удаляет сессию из репозитория, освобождает пулы
- ✅ SandboxResources.dispose() — LIFO закрытие всех ресурсов
- ✅ AQPlatformContext — zone-local DI, все синглтоны делегируют к нему
- ✅ ISubjectToolPoolManager — lifecycle пулов привязан к родительской сессии
- ✅ SubjectHealthStatus.checkHealth() — реализован для llmAgent и gitRepo
- ✅ IQuotaService — реализован (InMemoryQuotaService)
- ✅ REST API сервер (6 эндпоинтов + SSE)
- ✅ System prompt передаётся агенту (role: system)

---

## Тесты

```bash
cd /my_dir/work_dir/aq_sandbox          && /opt/flutter/bin/dart test  # 15 PASS
cd /my_dir/work_dir/aq_tool_runtime     && /opt/flutter/bin/dart test  # 12 PASS
cd /my_dir/work_dir/aq_subject_runtime  && /opt/flutter/bin/dart test  # 1 PASS
cd /my_dir/work_dir/aq_subject_registry && /opt/flutter/bin/dart test  # 16 PASS
cd /my_dir/work_dir/aq_tools_example_app && /opt/flutter/bin/dart test # 4 PASS (integration)
```

Проверить анализатор:
```bash
cd /my_dir/work_dir && for pkg in aq_schema aq_tool_registry aq_sandbox aq_tool_runtime aq_subject_runtime aq_subject_registry aq_mcp; do echo -n "$pkg: "; /opt/flutter/bin/dart analyze $pkg 2>&1 | grep -E "No issues|[0-9]+ issue"; done
```

---

## Открытые задачи (приоритет)

### CRITICAL — TD-01/02: Persistence

**Проблема:** `InMemorySubjectRepository`, `InMemoryToolRepository`, `InMemorySubjectSessionRepository` — данные теряются при перезапуске.

**Что нужно:** Реализовать vault-адаптеры:
- `VaultSubjectRepository implements ISubjectRepository`
- `VaultToolRepository implements IToolRepository`
- `VaultSubjectSessionRepository implements ISubjectSessionRepository`

**Файлы:**
```
aq_subject_registry/lib/src/in_memory_subject_repository.dart     ← заменить
aq_subject_registry/lib/src/in_memory_subject_session_repository.dart ← заменить
aq_tool_registry/lib/src/...                                       ← заменить
```

**Блокер:** нужен dart_vault пакет / клиент. Уточнить у команды.

---

### MEDIUM — TD-09: sandbox_bootstrap не инициализирует репозитории

**Файл:** `aq_tools_example_app/bin/sandbox_bootstrap.dart`

**Что нужно:** добавить инициализацию `ISubjectRepository`, `IToolRepository`, `ISubjectSessionRepository` в `AQPlatformContext`.

---

### MEDIUM — TD-04: LocalFS sandbox escape

**Проблема:** `SimpleProcContext` не ограничивает chroot — процесс может выйти за пределы workDir.

**Файл:** `aq_sandbox/lib/src/contexts/simple_proc_context.dart`

---

### MEDIUM — TD-13: LlmAgentExecutor.execute() — OpenAI формат

**Проблема:** `executeStream` уже использует `ILlmResponseAdapter` (OpenAiResponseAdapter), но `execute()` парсит ответ напрямую без адаптера.

**Файл:** `aq_subject_runtime/lib/src/executors/llm_agent_executor.dart`

**Что нужно:** унифицировать — `execute()` тоже через `ILlmResponseAdapter`.

---

### MEDIUM — TD-14: Нет health check scheduler

**Проблема:** `SubjectHealthStatus.checkHealth()` реализован, но нет периодического polling.

**Что нужно:** фоновый таймер или hook при `createSession()`.

---

### LOW — TD-07: IQuotaService — InMemory

**Проблема:** `InMemoryQuotaService` — квоты теряются при перезапуске.

**Блокер:** зависит от TD-01/02 (persistence).

---

## Известные баги (не закрыты)

| ID | Статус | Где | Реальная проблема | Фикс |
|---|---|---|---|---|
| B-01 | ⚠️ Актуален | `LlmAgentExecutor` | `result.data?.toString()` → LLM получает `{path, content, size}` вместо текста файла | `result.data?['content']?.toString() ?? result.data?.toString()` |
| B-02 | ✅ Закрыт | `ToolRuntime._truncate` | `_truncate` реализован (май 3), дефолт 8192 байт | — |
| B-03 | ⚠️ Актуален | `GitRepoExecutor._executeStdio` | `entrypoint.split(' ')` ломает `python3 -c "..."` | Заменить на `['sh', '-c', source.entrypoint]` |
| B-04 | ⚠️ Актуален | `sandbox_05._runTaskInContainer` | `echo "$script"` → `{dict(...)}` brace expansion → `Syntax error` | Писать файл через `LocalFsContext.write()` |

---

## Следующие крупные этапы (из PLATFORM_VISION)

1. **Persistence** (TD-01/02) — без этого нет production
2. **Remote transport** — `RemoteToolRuntimeExecutor`, `RemoteSandboxProvider` (контракты уже есть, нужен только транспортный слой)
3. **Subject YAML descriptor** — регистрация субъекта без Dart кода
4. **Auth middleware** — JWT в REST API, namespace isolation
5. **Metrics** — OpenTelemetry вместо NoopMetricsService

---

## Архитектурные документы

```
/my_dir/work_dir/work_doc/dev_doc/PLATFORM_VISION.md   ← стратегическое видение (актуально)
/my_dir/work_dir/work_doc/tech_debt/INDEX.md            ← открытые долги (актуально)
/my_dir/work_dir/aq_tool_dev_doc/target_doc/            ← целевая архитектура
/my_dir/work_dir/aq_platform_ai_rules/                  ← правила разработки
```

Архив (устаревшие документы):
```
/my_dir/work_dir/work_doc/archive/          ← отчёты Фазы 5 (май 2)
/my_dir/work_dir/work_doc/dev_doc/archive/  ← аудит и план до последних исправлений
/my_dir/work_dir/work_doc/tech_debt/archive/ ← закрытые TD
```

---

## Принципы которые нельзя нарушать

- **DIP** — каждый пакет зависит только от `aq_schema`
- **Синглтоны через порты** — `Interface.instance` → `AQPlatformContext.current`
- **Константы через Model.keys** — никакого хардкода строк между пакетами
- **Одна сессия = один пакет**
- **aq_schema readonly** в контексте работы с конкретным пакетом
- **Фаза = рабочий сценарий** — не "добавлены интерфейсы", а "этот код работает"
