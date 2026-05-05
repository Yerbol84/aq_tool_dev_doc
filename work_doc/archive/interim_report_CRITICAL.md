# Interim Report — CRITICAL Group

> Дата: 2026-05-02  
> Статус: ВСЕ CRITICAL задачи ВЫПОЛНЕНЫ

## Итог

| Задача | Описание | Статус | Тесты |
|---|---|---|---|
| S-01 | Capability path matching | ✅ DONE | 15/15 PASS |
| S-02 + A-02 | Убрать sandbox per tool call | ✅ DONE | analyze PASS |
| S-03 | Chain-of-trust в Subject-as-Tool | ✅ DONE | 1 тест PASS |
| S-04 | Fail-fast для API key | ✅ DONE | 1/1 PASS |
| C-01 | UnimplementedError в SubjectToolExecutor | ✅ DONE | analyze PASS |

## Что изменилось

### Архитектурные изменения (breaking)

**`IToolRuntimeExecutor.execute()`** — добавлен обязательный параметр `RunContext sessionContext`.  
**`IToolHandlerRegistry.execute()`** — добавлен обязательный параметр `RunContext sessionContext`.  
**`IToolExecutorFactory.create()`** — добавлен обязательный параметр `RunContext sessionContext`.

Все вызывающие стороны обновлены:
- `RestrictedToolExecutor` — хранит и передаёт `sessionContext`
- `ToolsProxy` — использует `RunContext.minimal()` для HTTP proxy

### Новые файлы

- `aq_schema/lib/sandbox/capability_matcher.dart` — `DefaultCapabilityMatcher` с glob-matching
- `aq_sandbox/test/capability_negotiation_test.dart` — 15 тестов capability negotiation
- `aq_subject_runtime/test/llm_agent_executor_test.dart` — тест fail-fast API key

### Изменённые файлы

| Файл | Изменение |
|---|---|
| `aq_schema/lib/sandbox/models/run_context.dart` | Добавлено поле `SandboxPolicy? policy` |
| `aq_schema/lib/sandbox.dart` | Экспорт `capability_matcher.dart` |
| `aq_schema/lib/tools/interfaces/i_tool_runtime_executor.dart` | `RunContext` в `execute()` |
| `aq_schema/lib/tools/interfaces/i_tool_handler_registry.dart` | `RunContext` в `execute()` |
| `aq_schema/lib/tools/interfaces/i_tool_executor_factory.dart` | `RunContext` в `create()` |
| `aq_sandbox/lib/src/handles/base_sandbox_handle.dart` | `_negotiate()` с path-aware matching |
| `aq_tool_runtime/lib/src/tool_runtime.dart` | Убран `ISandboxProvider`, убран sandbox per call |
| `aq_tool_runtime/lib/src/executors/subject_tool_executor.dart` | abstract final, нет UnimplementedError, chain-of-trust |
| `aq_tool_runtime/lib/src/proxy/tools_proxy.dart` | `RunContext.minimal()` |
| `aq_subject_runtime/lib/src/restricted_tool_executor.dart` | `sessionContext` поле |
| `aq_subject_runtime/lib/src/restricted_tool_executor_factory.dart` | Передаёт `sessionContext` |
| `aq_subject_runtime/lib/src/executors/llm_agent_executor.dart` | Fail-fast для API key |
| `aq_subject_registry/lib/src/subject_registry_client.dart` | `contextWithPolicy`, `create()` с context |

## Верификация

```
dart analyze aq_tool_runtime   → No issues ✅
dart analyze aq_subject_runtime → No issues ✅
dart test aq_sandbox            → 15/15 PASS ✅
dart test aq_subject_runtime    → 1/1 PASS ✅
```

Ошибки в `aq_sandbox` (3) и `aq_subject_registry` (5) — baseline, существовали до наших изменений (Uuid/pub_semver зависимости не установлены в CI окружении).

## Заблокированные задачи

Нет. Все CRITICAL задачи выполнены.

## Следующий шаг

Переход к HIGH группе: S-05, S-06, P-04, T-01, C-02, P-02.
