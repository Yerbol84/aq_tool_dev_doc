# AQ Platform — Архитектурное видение и план развития

> Дата: 2026-05-02  
> Статус: Vision document — основа для следующих сессий разработки

---

## 1. Что построено сейчас

### Пакеты (все компилируются, 0 ошибок)

| Пакет | Роль |
|---|---|
| `aq_schema` | Все абстракции, интерфейсы-порты, доменные модели |
| `aq_tool_registry` | Реестр инструментов, SemVer resolution |
| `aq_tool_runtime` | Выполнение инструментов, CircuitBreaker, ToolsProxy |
| `aq_sandbox` | LocalFS + Docker runtime, WarmPool, GitRepoProvisioner |
| `aq_subject_runtime` | LlmAgentExecutor, GitRepoExecutor, SubjectSession |
| `aq_subject_registry` | Регистрация субъектов, граф зависимостей, Subject-as-Tool |
| `aq_mcp` | MCP клиент, транспорты, McpGitHubProvisioner |

### Что реально работает (подтверждено тестами)

- LLM агент (Gemini 2.0 Flash) с tool use в изолированном sandbox
- write_file / read_file / list_files / http_request инструменты
- FsWriteCap / NetOutCap capability enforcement (whitelist по хостам и путям)
- git clone + кеш через GitRepoProvisioner
- DockerSandboxHandle — создание/удаление контейнеров через Docker CLI
- WarmPool — 3 прогретых контейнера, 151ms acquire vs 7s cold start
- Параллельное выполнение задач в разных контейнерах
- Subject-as-Tool — агент A вызывает агент B как инструмент
- Граф зависимостей субъектов — детекция циклов, max depth=3
- CircuitBreaker — все состояния (closed/open/half-open)
- System prompt передаётся агенту (role: system)
- REST API сервер (6 эндпоинтов + SSE)

### Тесты

- `aq_sandbox/test/capability_negotiation_test.dart` — 15 тестов PASS
- `aq_subject_runtime/test/llm_agent_executor_test.dart` — 1 тест PASS
- `aq_tool_runtime/test/circuit_breaker_test.dart` — 12 тестов PASS
- `aq_subject_registry/test/dependency_graph_test.dart` — 16 тестов PASS

---

## 2. Три независимые плоскости — главная архитектурная идея

Система состоит из трёх независимых плоскостей, которые встречаются только в момент выполнения сессии.

```
Subject Plane    — кто выполняет (агент, граф, скрипт, API)
Tool Plane       — что использует (инструменты, LLM, MCP серверы)
Sandbox Plane    — где выполняется (изоляция, ресурсы, сеть, файлы)
```

### Почему это правильно

**Независимое масштабирование.** Tool Plane под нагрузкой — добавляешь инстансы только туда. Sandbox Plane требует мощных машин с Docker — выносишь на отдельные ноды. Subject Plane лёгкий — крутится везде.

**Независимое развёртывание.** Enterprise клиент хочет свои инструменты с закрытым кодом — разворачивает только Tool Plane у себя, подключает к общей экосистеме через контракт. Не делится кодом, не открывает секреты. Субъекты и sandbox берёт из облака.

**Изоляция отказов.** Упал Tool Plane — Sandbox Plane жив, Subject Plane жив, CircuitBreaker отрабатывает.

**Контракт как граница.** `IToolRuntimeExecutor`, `ISandboxProvider`, `IAQSubjectRegistry` — уже есть в `aq_schema`. Это и есть контракты между плоскостями. Построено, просто не развёрнуто как отдельные сервисы.

---

## 3. Целевая архитектура

```
                    ┌─────────────────────┐
                    │    API Gateway      │
                    │  (тонкий: routing   │
                    │   + auth check)     │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ↓                    ↓                    ↓
  ┌───────────────┐   ┌────────────────┐   ┌───────────────┐
  │ Subject Plane │   │  Tool Plane    │   │ Sandbox Plane │
  │               │   │                │   │               │
  │ - Registry    │   │ - Registry     │   │ - Provider    │
  │ - Sessions    │   │ - Runtime      │   │ - WarmPool    │
  │ - Dep. Graph  │   │ - MCP          │   │ - Provisioner │
  │ - Lifecycle   │   │ - CircuitBkr   │   │ - Artifacts   │
  └───────┬───────┘   └───────┬────────┘   └───────┬───────┘
          │                   │                    │
          └───────────────────┼────────────────────┘
                              ↓
                   ┌──────────────────────┐
                   │    Shared Layer      │
                   │                      │
                   │  Data Layer          │ ← уже есть (dart_vault)
                   │  Auth Service        │ ← уже есть (aq_security)
                   │  Metrics / Tracing   │ ← уже есть (IMetricsService)
                   └──────────────────────┘
```

### API Gateway — тонкий, не god gateway

Знает только: проверить токен → направить в нужную плоскость → вернуть ответ.  
Не знает о субъектах, инструментах, sandbox.  
Реализация: nginx/envoy или минимальный Dart shelf сервер.

---

## 4. Как три плоскости появятся из того что есть

Контракты уже есть. Нужно добавить **транспортный слой** к существующим интерфейсам.

### Шаг 1 — сейчас (in-process)
```dart
IToolRuntimeExecutor.instance  →  ToolRuntime (in-process)
ISandboxProvider.instance       →  SandboxProvider (in-process)
IAQSubjectRegistry.instance     →  SubjectRegistryClient (in-process)
```

### Шаг 2 — следующий (remote transport)
```dart
IToolRuntimeExecutor.instance  →  RemoteToolRuntimeExecutor (HTTP/gRPC → Tool Plane)
ISandboxProvider.instance       →  RemoteSandboxProvider (HTTP/gRPC → Sandbox Plane)
IAQSubjectRegistry.instance     →  RemoteSubjectRegistry (HTTP/gRPC → Subject Plane)
```

Subject Plane не знает разницы — вызывает `IToolRuntimeExecutor.instance.execute()` как раньше.  
Логика не переписывается. Добавляется только транспорт.

---

## 5. Что нужно подключить из существующих слоёв

### Data Layer (dart_vault — уже есть)

Нужно подключить к трём плоскостям:

| Что хранить | Где |
|---|---|
| SubjectRecord (зарегистрированные субъекты) | Subject Plane → vault |
| ToolRecord (зарегистрированные инструменты) | Tool Plane → vault |
| SessionState (активные сессии) | Subject Plane → vault/redis |
| SandboxArtifacts (файлы из sandbox) | Sandbox Plane → vault/S3 |
| SubjectDependencyGraph | Subject Plane → vault |

Текущая проблема: всё в памяти. Перезапуск = потеря всего.  
Решение: реализовать `ISubjectRepository`, `IToolRepository` через vault клиент.

### Auth Service (aq_security — уже есть)

Нужно добавить в API Gateway и в каждую плоскость:

- JWT middleware в REST API сервере
- Namespace isolation — субъекты одного namespace не видят другой
- `IAQAuthService.instance.canAccess(userId, subjectId, 'invoke')` перед каждой сессией

### Metrics (IMetricsService — уже есть, NoopMetricsService)

Нужна реализация через OpenTelemetry:

- Счётчики вызовов по субъектам и инструментам
- Гистограммы времени ответа LLM
- CircuitBreaker состояния → Prometheus
- Audit log сессий

---

## 6. Subject Marketplace — бизнес-модель платформы

### Идея

Субъект = единица ценности платформы. Каждый субъект — это отдельная услуга:

```
llm_agent      → облачный LLM агент с инструментами
git_repo       → твой код в Docker контейнере
aq_graph       → визуальный воркфлоу (граф)
api_endpoint   → чужой HTTP сервис как субъект
mcp_server     → любой MCP-совместимый агент
docker_image   → готовый Docker образ
```

### Для конечного пользователя

"Выбери агента из каталога → дай задачу → получи результат."  
Не знает что внутри Docker, capability negotiation, CircuitBreaker.

### Для программиста

"Опиши субъекта в JSON/YAML → загрузи → он доступен через API."  
Никакого Dart кода, никакой перекомпиляции.

```yaml
# subject.yaml
kind: AQSubject
metadata:
  name: code-reviewer
  namespace: my-company
  version: 1.0.0
spec:
  kind: git_repo
  source:
    url: https://github.com/my-company/code-reviewer
    branch: main
    entrypoint: python agent.py
  capabilities:
    required:
      - type: fs_read
        pathPattern: "**"
      - type: net_out
        hostPattern: "api.openai.com"
```

### Для enterprise

"Разверни Tool Plane у себя → подключи к нашей экосистеме → твои инструменты доступны твоим субъектам."  
Код не покидает периметр. Секреты не уходят в облако.

---

## 7. Что нужно сделать — приоритизированный список

### Критично (без этого нельзя в production)

1. **Persistence** — подключить Data Layer к Subject Registry и Tool Registry
2. **Auth middleware** — JWT в REST API, namespace isolation
3. **Streaming** — SSE от LLM до клиента (sendStream реализация)

### Важно (нужно для платформы)

4. **Remote транспорт** — RemoteToolRuntimeExecutor, RemoteSandboxProvider
5. **Subject YAML descriptor** — регистрация без Dart кода
6. **Metrics реализация** — OpenTelemetry вместо NoopMetricsService
7. **CPU/RAM enforcement** — Docker --memory/--cpus через SandboxResourceBudget

### Желательно (для продукта)

8. **Subject Marketplace** — каталог, установка, версионирование
9. **Developer Portal** — web UI для создания и тестирования субъектов
10. **SDK** — Python, JS клиенты для Subject/Tool API
11. **Polygon Mode** — изолированная среда для тестирования субъектов
12. **GraphSubject** — AQ Graph через SubjectSession (Фаза 6)

---

## 8. Известные баги из тестирования

| ID | Пример | Баг | Приоритет |
|---|---|---|---|
| B-01 | sandbox_01 | read_file возвращает List вместо String | HIGH |
| B-02 | sandbox_03 | Tool output не truncate перед передачей в LLM (огромный JSON) | MEDIUM |
| B-03 | sandbox_04 | Inline python3 -c entrypoint — кавычки конфликтуют с shell | MEDIUM |
| B-04 | sandbox_05 | Python dict comprehension в sh -c — скобки не экранированы | LOW |

---

## 9. Ключевые файлы для следующих сессий

```
Правила архитектуры:
  aq_platform_ai_rules/dip_ports_rules.xml
  aq_platform_ai_rules/dart_constants_rules.xml
  aq_platform_ai_rules/package_design_rules.xml
  aq_platform_ai_rules/package_work_rules.xml
  aq_platform_ai_rules/agent_framework.xml

Целевая архитектура:
  aq_tool_dev_doc/target_doc/AQSandbox + AQTools — plan.md
  aq_tool_dev_doc/target_doc/AQ Tools & Sandbox- arch.md
  aq_tool_dev_doc/target_doc/AQSubject-doc.md

Отчёты текущей сессии:
  work_doc/PHASE_5_IMPLEMENTATION_REPORT.md
  work_doc/TEST_REPORT.md
  work_doc/FINAL_IMPLEMENTATION_REPORT.md

Примеры (5 sandbox сценариев):
  aq_tools_example_app/bin/sandbox_01_file_agent.dart
  aq_tools_example_app/bin/sandbox_02_script_runner.dart
  aq_tools_example_app/bin/sandbox_03_data_analyst.dart
  aq_tools_example_app/bin/sandbox_04_docker_git_repo.dart
  aq_tools_example_app/bin/sandbox_05_warm_pool_parallel.dart
```

---

## 10. Принципы которые нельзя нарушать

- **DIP** — каждый пакет зависит только от `aq_schema`, не от других пакетов
- **Синглтоны через порты** — `Interface.instance` + `initialize()` + `reset()`
- **Константы через Model.keys** — никакого хардкода строк между пакетами
- **Одна сессия = один пакет** — не менять несколько пакетов одновременно
- **aq_schema readonly** в контексте работы с конкретным пакетом
- **Фаза = рабочий сценарий** — не "добавлены интерфейсы", а "этот код работает"
