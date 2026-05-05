# AQRuntime — Полный обзор платформы

> **Дата:** 2026-05-04  
> **Статус:** Living Document

---

## Оглавление

1. [Бизнес-идея](#1-бизнес-идея)
2. [Что такое AQRuntime](#2-что-такое-aqruntime)
3. [Архитектура трёх плоскостей](#3-архитектура-трёх-плоскостей)
4. [Что есть на земле](#4-что-есть-на-земле)
5. [Чего нет и почему это нужно](#5-чего-нет-и-почему-это-нужно)
6. [Путь к продукту](#6-путь-к-продукту)

---

## 1. Бизнес-идея

### Проблема

Любой автоматизированный процесс — увольнение сотрудника, проверка документов на заводе, обработка заявки в банке — требует:
- Выполнить код в изолированной среде
- Вызвать инструменты (проверить документ, отправить письмо, записать в базу)
- Управлять субъектами (агент, скрипт, LLM, внешний сервис)

Сегодня каждая команда строит это с нуля. Каждый раз — изоляция, инструменты, lifecycle, безопасность.

### Решение

**AQRuntime** — инфраструктурная платформа для выполнения автоматизированных процессов.

Три независимые плоскости:
- **AQSandbox** — изолированная среда выполнения
- **AQ Tool Platform** — реестр и runtime инструментов
- **AQ Subject Runtime** — управление субъектами (агентами, скриптами, сервисами)

Любой клиент — графовый движок, Telegram бот, UI, другой агент — подключается к AQRuntime и получает готовую инфраструктуру.

### Кто клиенты AQRuntime

AQRuntime не знает и не должен знать кто его использует. Он предоставляет API. Клиенты:

```
AQ Graph Engine    — визуальный воркфлоу, шаги процесса
Telegram Bot       — бот который выполняет задачи
Flutter UI         — пользовательский интерфейс
LLM Agent          — автономный AI агент
CI/CD Pipeline     — автоматизация разработки
Внешний сервис     — любой HTTP клиент
```

Все они — равноправные клиенты. Ни один не имеет привилегий. Ни один не диктует архитектуру.

### Примеры реальных сценариев

**Процесс увольнения сотрудника (через граф):**
Пользователь настраивает граф: шаг 1 — проверить документы, шаг 2 — уведомить HR, шаг 3 — отозвать доступы. На каждом шаге граф обращается к AQRuntime: запускает агента проверки документов в sandbox, вызывает инструмент отправки письма, вызывает инструмент отзыва доступов.

**Контроль качества на заводе (через граф):**
Датчик фиксирует отклонение → граф запускает агента анализа → агент в sandbox обрабатывает данные → инструмент записывает в базу → инструмент отправляет алерт.

**Telegram бот (прямой клиент):**
Пользователь пишет боту задачу → бот создаёт сессию в AQ Subject Runtime → агент выполняется в AQSandbox с нужными инструментами → бот получает результат.

**Автономный LLM агент:**
Агент сам решает какие инструменты вызвать, в каком порядке, с какими параметрами. AQRuntime обеспечивает изоляцию и capability enforcement.

---

## 2. Что такое AQRuntime

### Три независимые плоскости

```
┌─────────────────────────────────────────────────────────┐
│                      AQRuntime                          │
│                                                         │
│  ┌─────────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │  AQ Subject     │  │  AQ Tool     │  │ AQSandbox │  │
│  │  Runtime        │  │  Platform    │  │           │  │
│  │                 │  │              │  │           │  │
│  │  Кто выполняет  │  │  Что делает  │  │  Где      │  │
│  └─────────────────┘  └──────────────┘  └───────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
         ↑                    ↑                  ↑
    Graph Engine         Telegram Bot         Flutter UI
    LLM Agent            CI/CD               Внешний сервис
```

Каждая плоскость — независимый сервис с собственным API. Клиент может использовать одну, две или все три.

### AQSandbox

**Что делает:** Создаёт изолированную среду выполнения. Управляет ресурсами. Enforces capabilities.

**Ценность:** Любой код выполняется в изоляции. Агент не может выйти за пределы своего sandbox. Capability-based security — не на уровне приложения, а на уровне платформы.

**Клиент получает:**
- Изолированный контейнер (LocalFS или Docker)
- Файловую систему с path enforcement
- Сеть с whitelist хостов
- Процессы с whitelist бинарей
- WarmPool для быстрого старта (151ms vs 7s)

### AQ Tool Platform

**Что делает:** Реестр инструментов с версионированием. Runtime выполнения с CircuitBreaker. MCP для внешних tool серверов.

**Ценность:** Инструмент регистрируется один раз — доступен всем клиентам. CircuitBreaker защищает от каскадных отказов. Subject-as-Tool — субъект становится инструментом.

**Клиент получает:**
- Реестр с SemVer resolution
- Выполнение инструментов с timeout и retry
- CircuitBreaker (closed/open/half-open)
- MCP клиент для внешних серверов
- Subject-as-Tool с детекцией циклов

### AQ Subject Runtime

**Что делает:** Управляет субъектами — агентами, скриптами, сервисами. Lifecycle сессий. Граф зависимостей.

**Ценность:** Любой исполнитель (LLM, Python скрипт, Docker образ, граф) описывается декларативно и управляется через единый API.

**Клиент получает:**
- Реестр субъектов с версионированием
- Создание и управление сессиями
- LlmAgentExecutor, GitRepoExecutor
- Граф зависимостей субъектов
- Subject-as-Tool

### Контракты между плоскостями

Все три плоскости знают только `aq_schema` — пакет контрактов. Ни одна плоскость не знает о реализации другой.

```
IToolRuntimeExecutor  — Tool Platform предоставляет, Subject Runtime использует
ISandboxProvider      — AQSandbox предоставляет, Subject Runtime использует
IAQSubjectRegistry    — Subject Runtime предоставляет, клиенты используют
```

---

## 3. Архитектура трёх плоскостей

### DIP через aq_schema

```
aq_subject_runtime  ──┐
aq_tool_runtime     ──┼──→  aq_schema  (контракты, модели, порты)
aq_sandbox          ──┘
```

Ни один пакет не импортирует другой пакет платформы. Это позволяет:
- Менять реализацию любой плоскости без изменения остальных
- Тестировать каждую плоскость изолированно
- Добавлять remote transport без переписывания логики
- Разворачивать плоскости на разных серверах

### Capability-based security

Безопасность на уровне платформы, не приложения.

```
FsWriteCap('/workspace/**')  — может писать только в /workspace
NetOutCap('api.openai.com')  — может ходить только в OpenAI
ProcSpawnCap(['python3'])    — может запускать только python3
```

Агент не может обойти ограничения. Он даже не знает что они есть.

### AQPlatformContext — zone-local DI

Все синглтоны живут в `AQPlatformContext`. Тесты изолированы через Dart Zone.

```dart
await AQPlatformContext(
  sandboxProvider: ...,
  toolRuntimeExecutor: ...,
  subjectRegistry: ...,
).run(() async {
  // всё внутри изолировано
});
```

---

## 4. Что есть на земле

### Пакеты

| Пакет | Роль | Тесты |
|---|---|---|
| `aq_schema` | Контракты, модели, порты | — |
| `aq_tool_registry` | Реестр инструментов, SemVer | — |
| `aq_tool_runtime` | Выполнение, CircuitBreaker | 12 PASS |
| `aq_sandbox` | LocalFS + Docker + WarmPool | 15 PASS |
| `aq_subject_runtime` | LlmAgent + GitRepo executors | 1 PASS |
| `aq_subject_registry` | Registry + граф зависимостей | 16 PASS |
| `aq_mcp` | MCP клиент, транспорты | — |
| `aq_tools_example_app` | Примеры + REST API | 4 PASS |

**Итого:** 48 тестов PASS, 0 ошибок анализатора.

### Что реально работает

**AQSandbox:**
- ✅ LocalFS sandbox с path enforcement
- ✅ Docker sandbox через HTTP API (не CLI)
- ✅ Docker multiplexed stream демультиплексируется корректно
- ✅ WarmPool (151ms acquire vs 7s cold start)
- ✅ GitRepoProvisioner с кешем и mutex
- ✅ Capability negotiation
- ✅ SandboxResources lifecycle (LIFO dispose)
- ✅ WarmPool.acquire() возвращает (handle, context, resources)

**AQ Tool Platform:**
- ✅ ToolRegistry с SemVer resolution
- ✅ ToolRuntime с CircuitBreaker
- ✅ Handlers: read_file, write_file, list_files, http_request
- ✅ Tool output truncation (8192 байт)
- ✅ textContent в ToolOutput (LLM получает чистый текст)
- ✅ MCP клиент (stdio, HTTP, SSE)
- ✅ SubjectSessionPool для Subject-as-Tool

**AQ Subject Runtime:**
- ✅ SubjectRegistry с версионированием
- ✅ LlmAgentExecutor с настоящим SSE streaming
- ✅ GitRepoExecutor с List<String> entrypoint
- ✅ Subject-as-Tool с детекцией циклов (max depth=3)
- ✅ Session lifecycle с dispose (удаляет из репозитория)
- ✅ ISubjectToolPoolManager (lifecycle пулов)
- ✅ Health checks
- ✅ REST API (6 эндпоинтов + SSE)
- ✅ AQPlatformContext (zone-local DI)

---

## 5. Чего нет и почему это нужно

### CRITICAL

#### Persistence (TD-01/02)

**Что:** Всё в памяти. Перезапуск = потеря всего.

**Почему нужно:** Нельзя зарегистрировать агента и уйти. Нельзя посмотреть историю. Нельзя resume после перезапуска.

**Что делать:** Реализовать `VaultSubjectRepository`, `VaultToolRepository` через `dart_vault`. Порты уже есть в `aq_schema`.

**Блокирует:** всё остальное.

#### Auth & Namespace Isolation

**Что:** REST API без auth. `namespace` в метаданных есть, enforcement нет.

**Почему нужно:** Multi-tenant. Клиент A не должен видеть субъектов клиента B.

**Что делать:** JWT middleware + проверка namespace в `SubjectRegistryClient`. `aq_security` уже есть в экосистеме.

**Блокирует:** enterprise, marketplace.

#### Subject YAML Descriptor

**Что:** Субъект регистрируется через Dart код. Нельзя дать UI.

**Почему нужно:** Клиент не должен писать Dart. Декларативное описание — суть платформы.

**Что делать:** YAML парсер + валидатор. `SubjectDescriptor.fromJson` уже есть.

**Блокирует:** UI, no-code adoption.

### HIGH

#### Remote Transport

**Что:** Всё in-process. Нельзя масштабировать плоскости независимо.

**Почему нужно:** Tool Platform под нагрузкой — добавить инстансы только туда. AQSandbox на GPU-нодах.

**Что делать:** `RemoteToolRuntimeExecutor`, `RemoteSandboxProvider` — HTTP обёртки над существующими контрактами. Логика не меняется.

#### Metrics & Observability

**Что:** `NoopMetricsService`. Нет мониторинга.

**Почему нужно:** Production. Billing (нельзя считать usage без метрик).

**Что делать:** OpenTelemetry реализация `IMetricsService`.

### MEDIUM

- CPU/RAM enforcement через Docker `--memory`/`--cpus`
- Artifact storage (файлы из sandbox → S3)
- Quota service (реальная реализация)
- Health check scheduler

---

## 6. Путь к продукту

### Этап 1 — MVP

**Цель:** Клиент регистрирует субъекта через YAML, запускает, субъект переживает перезапуск.

1. Persistence (dart_vault)
2. Subject YAML descriptor
3. Auth middleware + namespace isolation

### Этап 2 — Product

**Цель:** Платформа масштабируется, есть billing.

1. Remote transport
2. Metrics (OpenTelemetry)
3. Marketplace субъектов
4. Billing (usage tracking)

### Этап 3 — Ecosystem

**Цель:** Любой клиент подключается к AQRuntime через SDK.

1. SDK: Python, JS, Go
2. Enterprise: свой Tool Platform + namespace isolation
3. Community: marketplace, документация
4. AQ Graph как субъект (см. GRAPH_AS_SUBJECT.md)
