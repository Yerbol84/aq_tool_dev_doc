# AQ Platform — Статус и план следующей сессии

> **Дата:** 2026-04-29  
> **Ориентир:** target_doc/ (AQSandbox + AQTools — plan.md, AQ Tools & Sandbox — arch.md, AQSubject-doc.md)  
> **Правила:** dip_ports_rules.xml, dart_constants_rules.xml, package_design_rules.xml, package_work_rules.xml

---

## Что реализовано

### Пакеты (все чистые — 0 errors)

| Пакет | Что делает | Статус |
|---|---|---|
| `aq_schema` | Все абстракции, интерфейсы-порты с синглтонами | ✅ |
| `aq_tool_registry` | ToolRegistryClient, Semver resolution | ✅ |
| `aq_sandbox` | InMemory + LocalFS runtime, capability enforcement | ✅ |
| `aq_tool_runtime` | ToolRuntime, CircuitBreaker, handlers, ToolsProxy, SubjectToolExecutor | ✅ |
| `aq_subject_runtime` | SubjectSession, LlmAgentExecutor (с нормализацией имён), RestrictedToolExecutor | ✅ |
| `aq_subject_registry` | SubjectRegistryClient, createSession, граф зависимостей, Subject-as-Tool | ✅ |
| `aq_mcp` | McpClient, транспорты, McpRegistrar, McpGitHubProvisioner | ✅ |

### Sprint 01 — завершён

- ✅ Subject-as-Tool (`exposeAsTool: true` → ToolRecord автоматически)
- ✅ SubjectToolExecutor (Agent A вызывает Agent B через ToolRuntime)
- ✅ Граф зависимостей (CyclicDependencyException, MaxDepthExceededException)
- ✅ Нормализация имён tools для LLM API (`aq/agents/x` → `aq_agents_x`)
- ✅ Ollama поддержка (host.docker.internal:11434, proxy bypass)
- ✅ Совместимость arguments с Ollama (JSON строка вместо Map)

### Архитектурные принципы (соблюдены)

- ✅ DIP — каждый пакет зависит только от `aq_schema`
- ✅ Синглтоны через `Interface.instance` + `initialize()` + `reset()`
- ✅ Константы — нет хардкода строк в межпакетных контрактах
- ✅ Sealed classes для закрытых иерархий
- ✅ Порты не диктуют реализацию

### Рабочие примеры (10 штук)

```
main.dart                          — Sandbox + FS
agent_clean_example.dart           — Agent через SubjectRegistry
agent_full_example.dart            — LLM pipeline + CircuitBreaker demo
mcp_http_example.dart              — MCP Режим B (HTTP endpoint)
mcp_stdio_example.dart             — MCP Режим A (stdio процесс)
mcp_agent_example.dart             — Агент + MCP tools
mcp_github_example.dart            — Реальный npm MCP через npx
mcp_github_provisioner_example.dart — GitHub репо → MCP → агент
tools_proxy_example.dart           — ToolsProxy HTTP API
tools_proxy_python_example.dart    — Реальный Python агент через proxy
```

---

## Что осталось по target_doc

### Фаза 5 — Docker Runtime + GitRepo Subject (ГЛАВНЫЙ ПРИОРИТЕТ)

**Критерий приёмки** (`AQSandbox + AQTools — plan.md`, Фаза 5):
```dart
final subject = await registry.register(descriptor); // kind: git_repo
await registry.provision(subject.subjectId);         // git clone + docker build
final session = await registry.createSession(subject.subjectId, config);
final result = await session.send(SubjectInput(data: {'task': 'Найди баги'}));
// Агент внутри Docker вызвал LLM через AQ_TOOLS_ENDPOINT → получил ответ
```

**Что нужно:**
- [ ] `DockerRuntime implements ISandboxRuntime` — создаёт контейнер, монтирует volume
- [ ] `WarmPool` — пул прогретых контейнеров (200ms startup вместо 5s)
- [ ] `GitRepoProvisioner` — git clone + build steps + кеш артефакта
- [ ] `GitRepoSession` — распаковывает артефакт, запускает entrypoint, stdio/HTTP
- [ ] `ToolsProxy` как sidecar внутри Docker контейнера
- [ ] Env injection: `AQ_TOOLS_ENDPOINT`, `AQ_LLM_BASE_URL`, `AQ_WORK_DIR`

**Зависимости:** Docker daemon должен быть доступен.

---

### Фаза 6 — GraphSubject (AQ Graph через sandbox)

**Критерий приёмки:**
```dart
// AQ Graph Worker использует SubjectSession вместо прямого вызова движка
final session = await IAQSubjectRegistry.instance.createSession(subjectId, config);
final result = await session.send(SubjectInput(data: run.inputs));
```

**Что нужно:**
- [ ] `AqGraphSubjectProvisioner` — загружает граф из vault
- [ ] `AqGraphSession` — запускает граф через IAQGraphEngineClient
- [ ] Маппинг `GraphRunEvent` → `SubjectSessionEvent`
- [ ] Миграция AQ Graph Worker на SubjectSession

---

### Фаза 7 — REST API + SDK

**Критерий приёмки:** curl-команды работают против dev-сервера.

**Что нужно:**
```
POST   /api/v1/subjects                    ← register
POST   /api/v1/subjects/{id}/provision     ← provision
POST   /api/v1/subjects/{id}/sessions      ← createSession
POST   /api/v1/sessions/{id}/invoke        ← send
DELETE /api/v1/sessions/{id}               ← dispose
GET    /api/v1/sessions/{id}/events        ← SSE stream
```

- [ ] HTTP сервер (shelf или dart:io)
- [ ] Subject descriptor validation endpoint
- [ ] Dart SDK клиент (`aq_sandbox_client` пакет)
- [ ] OpenAPI spec

---

### Фаза 8 — Polygon Mode + Marketplace

- [ ] `createPolygon()` — изолированная среда для тестирования
- [ ] ToolPackage marketplace API
- [ ] WASM runtime (заглушка уже есть в `SseMcpTransport`)

---

### Незакрытые пункты из FINAL_ARCHITECTURE_PLAN.md

- [ ] **Subject-as-Tool** — `exposeAsTool: true` → автоматически создаёт `ToolRecord`
  - `SubjectRegistryClient.register()` должен вызывать `IAQToolRegistry.instance.register()`
  - `SubjectToolExecutor` в `aq_tool_runtime` — заглушка с TODO
- [ ] **Граф зависимостей** — `SubjectDependencyGraph` в schema есть, но не используется в `register()`
  - Детекция циклов при регистрации Subject
  - Max depth = 3
- [ ] **Audit logging** — `ISandboxHandle.dispose()` должен писать audit log
- [ ] **Тесты** — отдельный стрим после Фазы 5

---

## Порядок следующей сессии

```
1. System prompt для LLM агентов (30 мин)
   → Добавить system prompt в LlmAgentExecutor
   → Инструкция: использовать относительные пути
   → Это исправит llama3.1 path escape проблему

2. Docker Runtime + GitRepo Subject (основная работа)
   → DockerRuntime + WarmPool
   → GitRepoProvisioner
   → Пример: git_repo агент в Docker с AQ_TOOLS_ENDPOINT

3. REST API (после Docker)
4. Тесты (отдельный стрим)
```

### LLM для тестирования

```bash
# Gemini (рекомендуется — полный tool use)
export $(cat .env | xargs)
dart run bin/agent_full_example.dart

# Ollama llama3.1 (базовые тесты, частичный tool use)
export $(cat .env | xargs)
OMNI_BASE_URL=http://host.docker.internal:11434/v1 OMNI_API_KEY=ollama OMNI_MODEL=llama3.1:8b \
  dart run bin/agent_full_example.dart
```

Подробный анализ моделей: `doc/LLM_COMPATIBILITY_REPORT.md`

---

## Ключевые файлы для следующей сессии

```
Правила:
  /app/ai_work/dip_ports_rules.xml
  /app/ai_work/dart_constants_rules.xml
  /app/ai_work/package_design_rules.xml
  /app/ai_work/package_work_rules.xml
  /app/ai_work/agent_framework.xml

Архитектура:
  /app/ai_work/doc/FINAL_ARCHITECTURE_PLAN.md
  /app/ai_work/doc/target_doc/AQSandbox + AQTools — plan.md
  /app/ai_work/doc/target_doc/AQ Tools & Sandbox — arch.md
  /app/ai_work/doc/target_doc/AQSubject-doc.md

Текущие планы:
  /app/ai_work/doc/MCP_IMPLEMENTATION_PLAN.md  (✅ завершён)
  /app/ai_work/doc/DIP_REFACTORING_PLAN.md     (✅ завершён)
  /app/ai_work/doc/TECH_DEBT_FIX_PLAN.md       (✅ завершён, тесты pending)

Dart SDK: /opt/flutter/bin/dart (3.11.4)
```

---

## Быстрый старт следующей сессии

```bash
# Проверить что всё работает
cd /app/ai_work/dev && for pkg in aq_tool_registry aq_sandbox aq_tool_runtime aq_subject_runtime aq_subject_registry aq_mcp aq_example_app; do echo -n "$pkg: "; /opt/flutter/bin/dart analyze $pkg 2>&1 | grep -E "No issues|[0-9]+ issue"; done

# Запустить базовый пример
cd /app/ai_work/dev/aq_example_app && /opt/flutter/bin/dart run bin/agent_clean_example.dart
```
