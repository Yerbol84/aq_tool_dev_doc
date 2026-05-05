# WORK LOG — AQ Platform Audit Fixes

> Основание: AUDIT_REPORT.md + POST_AUDIT_RESOLUTION_PLAN.md  
> Начало: 2026-05-02

## Baseline (dart analyze)

| Пакет | Статус |
|---|---|
| aq_sandbox | 3 issues (Uuid not found — baseline) |
| aq_tool_runtime | No issues |
| aq_subject_runtime | No issues |
| aq_mcp | No issues |
| aq_tool_registry | No issues |
| aq_subject_registry | 5 issues (Uuid/pub_semver — baseline) |
| aq_schema | 43+ issues в data_layer/aq_domains.dart — baseline |

---

## CRITICAL группа — ЗАВЕРШЕНА

### [S-02 + A-02] ✅ DONE
- Убран sandbox per tool call из `ToolRuntime.execute()`
- `ISandboxProvider` убран из конструктора `ToolRuntime`
- Добавлен параметр `RunContext sessionContext` в `IToolRuntimeExecutor.execute()`
- Добавлен параметр `RunContext sessionContext` в `IToolHandlerRegistry.execute()`
- Добавлен параметр `RunContext sessionContext` в `IToolExecutorFactory.create()`
- `RestrictedToolExecutor` хранит `sessionContext` и передаёт в каждый tool call
- `ToolsProxy` использует `RunContext.minimal()` для HTTP proxy вызовов
- Файлы изменены:
  - `aq_schema/lib/tools/interfaces/i_tool_runtime_executor.dart`
  - `aq_schema/lib/tools/interfaces/i_tool_handler_registry.dart`
  - `aq_schema/lib/tools/interfaces/i_tool_executor_factory.dart`
  - `aq_tool_runtime/lib/src/tool_runtime.dart`
  - `aq_tool_runtime/lib/src/proxy/tools_proxy.dart`
  - `aq_subject_runtime/lib/src/restricted_tool_executor.dart`
  - `aq_subject_runtime/lib/src/restricted_tool_executor_factory.dart`
- Анализ: PASS (aq_tool_runtime: No issues, aq_subject_runtime: No issues)

### [S-01] ✅ DONE
- Создан `DefaultCapabilityMatcher` в `aq_schema/lib/sandbox/capability_matcher.dart`
- Glob-matching для FsReadCap/FsWriteCap pathPattern (`**`, `/*`, `/**`, exact)
- Wildcard matching для NetOutCap hostPattern (`*`, `*.domain.com`, exact)
- `BaseSandboxHandle._negotiate()` переписан с использованием matcher
- Экспортирован из `sandbox.dart` barrel
- Файлы изменены:
  - `aq_schema/lib/sandbox/capability_matcher.dart` (новый)
  - `aq_schema/lib/sandbox.dart`
  - `aq_sandbox/lib/src/handles/base_sandbox_handle.dart`
- Тесты: 15/15 PASS (`aq_sandbox/test/capability_negotiation_test.dart`)

### [S-03] ✅ DONE
- Добавлено поле `SandboxPolicy? policy` в `RunContext`
- `BaseSandboxHandle.createContext()` сохраняет policy в RunContext
- `SubjectRegistryClient.createSession()` создаёт `contextWithPolicy` с policy
- `_BoundSubjectToolExecutor.execute()` наследует `context.policy` при createSession()
- Файлы изменены:
  - `aq_schema/lib/sandbox/models/run_context.dart`
  - `aq_subject_registry/lib/src/subject_registry_client.dart`
  - `aq_tool_runtime/lib/src/executors/subject_tool_executor.dart`
- Тест: policy сохраняется в RunContext — PASS (в capability_negotiation_test.dart)

### [S-04] ✅ DONE
- `LlmAgentExecutor`: `Platform.environment[key] ?? ''` → fail-fast с явным сообщением
- Файлы изменены:
  - `aq_subject_runtime/lib/src/executors/llm_agent_executor.dart`
- Тест: 1/1 PASS (`aq_subject_runtime/test/llm_agent_executor_test.dart`)

### [C-01] ✅ DONE
- `SubjectToolExecutor` больше не реализует `IToolHandler` напрямую
- Убран `UnimplementedError` — класс стал `abstract final` фабрикой
- Единственный публичный API: `SubjectToolExecutor.forSubject(subjectId)`
- Файлы изменены:
  - `aq_tool_runtime/lib/src/executors/subject_tool_executor.dart`

---

## После CRITICAL: dart analyze

| Пакет | До | После |
|---|---|---|
| aq_tool_runtime | 0 | 0 ✅ |
| aq_subject_runtime | 0 | 0 ✅ |
| aq_sandbox | 3 (baseline) | 3 (baseline, не наши) |
| aq_subject_registry | 5 (baseline) | 5 (baseline, не наши) |

Новых ошибок от наших изменений: **0**

---

## HIGH группа — PENDING

- [ ] S-05: разделить IReadableFsContext / IWritableFsContext
- [ ] S-06: enforce maxExecutionTime через Future.timeout
- [ ] P-04: fix StdioMcpTransport deadlock при crash процесса
- [ ] T-01: тесты по минимальному плану
- [ ] C-02: полная десериализация ToolContract.fromJson
- [ ] P-02: заменить print() на Logger
