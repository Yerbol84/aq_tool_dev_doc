# ARCHITECTURE REVIEW REPORT — AQ Platform

> Дата: 2026-05-02  
> Роль: Staff/Principal Engineer  
> Метод: Deep Architecture & System Design Review

---

## 1. Восстановленная модель системы

### Что решает система

AQ Platform — это **execution platform for AI subjects**: среда где любой исполнитель (LLM агент, граф, скрипт, внешний API) получает изолированное окружение, набор инструментов и управляемый жизненный цикл.

Ключевая ценность: **унификация разнородных исполнителей за единым контрактом**. Клиент не знает — это LLM, граф или Python скрипт. Он знает: `session.send(input)` → `output`.

### Основные компоненты

```
aq_schema          — контракты (интерфейсы, модели, порты)
aq_subject_registry — реестр и жизненный цикл субъектов
aq_subject_runtime  — выполнение субъектов (LLM, git_repo)
aq_tool_registry    — реестр инструментов с версионированием
aq_tool_runtime     — выполнение инструментов + CircuitBreaker
aq_sandbox          — изоляция (LocalFS, Docker, WarmPool)
aq_mcp              — MCP протокол (внешние tool серверы)
```

### Потоки данных

```
Client
  → IAQSubjectRegistry.createSession(subjectId, config)
    → ISandboxProvider.create(spec)           [Sandbox Plane]
    → IToolExecutorFactory.create(tools, ctx) [Tool Plane]
    → ISubjectSessionFactory.createSession()  [Subject Plane]
  → session.send(input)
    → LlmAgentExecutor.execute()
      → toolExecutor.execute(ToolRef, ToolInput)
        → IToolRuntimeExecutor.execute(contract, input, ctx)
          → IToolHandler.execute(input, ctx)  [реальная работа]
  → session.dispose()
    → ISandboxProvider.release(sandboxId)
```

### Ключевые зависимости

Все пакеты зависят только от `aq_schema`. Это соблюдается строго.  
Точка сборки — `aq_tools_example_app` — единственное место где пакеты знают друг о друге.

---

## 2. Ценность и идея

### Реальная ценность

**Сильная:** Абстракция субъекта — это правильная идея. Kubernetes сделал то же самое для контейнеров: не важно что внутри Pod, важен контракт. AQ делает это для AI исполнителей.

**Сильная:** Capability-based security на уровне платформы, а не приложения. `FsWriteCap('/tmp/**')` — это не просто проверка, это декларативный контракт который нельзя обойти снизу.

**Сильная:** DIP через `aq_schema` как единственный источник истины. Это редкость в реальных проектах — обычно зависимости расползаются.

### Где идея недораскрыта

**Субъект как услуга** — заявлено, но не реализовано. Сейчас субъект = Dart объект в памяти. Для "услуги" нужен lifecycle: deployed → running → suspended → terminated. Этого нет.

**Tool Plane как независимый сервис** — заявлено в vision, но контракт `IToolRuntimeExecutor` не содержит ничего для remote вызова: нет serialization hints, нет версии протокола, нет идемпотентности.

**Marketplace** — упомянут как цель, но нет ни одного элемента инфраструктуры под него: нет подписей пакетов, нет sandbox для untrusted subjects, нет review процесса.

### Где иллюзия ценности

`SubjectKindPlugin` упомянут в документации как механизм расширения, но не реализован. Сейчас `SubjectKind` — это enum. Добавить новый kind = изменить enum в `aq_schema` = пересобрать все пакеты. Это не расширяемость, это hardcode с красивым названием.

---

## 3. Сильные стороны

**DIP соблюдён строго.** Ни один пакет не импортирует другой пакет платформы. Это редкость и это правильно. Позволяет менять реализации независимо.

**Capability negotiation работает.** `DefaultCapabilityMatcher` с glob-matching — это не заглушка, это реальная security boundary. Подтверждено тестами.

**CircuitBreaker полный.** Все три состояния, все три стратегии (fail-fast, retry, fallback). 12 тестов. Это production-grade компонент.

**WarmPool реален.** 151ms acquire vs 7s cold start — измерено. Это не теория.

**Sealed classes везде где нужно.** `SubjectSource`, `SubjectProtocol`, `ToolCapability` — закрытые иерархии. Компилятор проверяет exhaustiveness. Это предотвращает целый класс runtime ошибок.

**Model.keys паттерн.** Нет хардкода строк между пакетами. Изменение ключа = compile error везде. Это правильно.

---

## 4. Слабые места

### Критические

**Статические синглтоны — глобальное состояние.**  
`ISandboxProvider._instance` — статическое поле класса. Это означает:
- Один процесс = одна конфигурация платформы. Нельзя запустить два изолированных стека в одном процессе (тесты, multi-tenant в одном процессе).
- Thread safety не гарантирована. Dart изолирует по Isolate, но если кто-то запустит в разных Isolate — синглтон не виден.
- `reset()` в тестах — это симптом проблемы, не решение.

**Нет персистентности — это не "tech debt", это отсутствие продукта.**  
Перезапуск сервиса = потеря всех субъектов, инструментов, сессий. Это не MVP, это прототип. Каждый раз нужно заново регистрировать всё через код. Для реального использования это блокер первого дня.

**Session state не переживает перезапуск.**  
Активная сессия = объект в памяти. Если сервис упал во время выполнения — клиент не знает что произошло, сессия потеряна, sandbox не очищен (Docker контейнер висит).

**`sendStream` — UnimplementedError.**  
Для LLM агентов streaming — это не фича, это базовое UX требование. Пользователь не будет ждать 30 секунд без обратной связи. Это заглушка в критическом пути.

### Серьёзные

**RunContext передаётся как value object, но содержит живые объекты.**  
`RunContext` содержит `IWritableFsContext`, `INetContext`, `IProcContext` — это не данные, это живые соединения/ресурсы. Передача через конструктор создаёт неявное владение: кто отвечает за закрытие? Сейчас — никто явно.

**SubjectToolExecutor создаёт новую сессию на каждый вызов.**  
Агент A вызывает агент B как tool → создаётся новая сессия B → новый sandbox → новый Docker контейнер. При 10 tool calls = 10 контейнеров. Это не масштабируется и не было протестировано под нагрузкой.

**Граф зависимостей субъектов — только в памяти.**  
`SubjectDependencyGraph` пересчитывается при каждом старте. При перезапуске — пустой граф. Если субъект A зависит от B, но B ещё не зарегистрирован в этом запуске — граф не знает об этой зависимости.

**Tool output не truncate.**  
Подтверждено тестом: GitHub API вернул 50KB JSON, агент попытался передать его целиком в следующий LLM вызов. Это не баг примера — это архитектурная дыра: нет контракта на максимальный размер tool output.


---

## 5. Масштабируемость

### Где система упрётся первой

**Синглтон ISandboxProvider — один провайдер на процесс.**  
WarmPool держит N контейнеров. При горизонтальном масштабировании Subject Plane (3 инстанса) — каждый держит свой WarmPool. Нет координации: инстанс 1 создал контейнер, инстанс 2 не знает о нём. Нет shared pool. Это первый bottleneck при масштабировании.

**LLM вызовы — синхронные, блокирующие.**  
`LlmAgentExecutor` делает последовательные round-trips: LLM → tool → LLM → tool. Каждый round = HTTP запрос. При 100 параллельных сессиях = 100 открытых HTTP соединений к LLM провайдеру. Нет connection pooling, нет rate limiting на уровне платформы.

**Docker socket — единая точка отказа.**  
`DockerSandboxHandle` вызывает `docker` CLI через `Process.run`. Это означает: один Docker daemon на хосте, один socket, нет failover. При падении Docker daemon — все sandbox операции падают.

**In-memory Tool Registry — не шардируется.**  
`ToolRegistryClient` хранит все инструменты в `Map<String, List<ToolRecord>>`. При тысячах инструментов — это нормально. При миллионах (marketplace) — нет. Но это не первый bottleneck.

### Рост данных

SubjectRecord, ToolRecord, SessionState — всё в памяти. Рост данных = рост потребления RAM процесса. Нет eviction, нет pagination в listAll(). При тысячах субъектов `listAll()` вернёт всё сразу.

### Рост команды

Монорепо с жёсткими правилами (один пакет за сессию, aq_schema readonly) — это хорошо для маленькой команды. При росте команды: кто владеет `aq_schema`? Любое изменение схемы требует координации всех команд. Нет процесса для этого.

---

## 6. Скорость разработки

### Где разработка замедлится

**aq_schema — узкое горло.**  
Любая новая фича требует изменения `aq_schema` (новый интерфейс, новая модель). По правилам — это отдельная сессия. На практике: добавить поле в `SessionConfig` = отдельный PR в `aq_schema` + обновление всех пакетов которые используют `SessionConfig`. Это правильно архитектурно, но медленно операционно.

**Отсутствие integration тестов.**  
Сейчас: unit тесты отдельных компонентов. Нет ни одного теста который проверяет полный flow: register → provision → createSession → send → dispose. Баги на стыке компонентов обнаруживаются только при ручном запуске примеров.

**Bootstrap в каждом примере.**  
Каждый пример повторяет 15-20 строк инициализации синглтонов. `sandbox_bootstrap.dart` частично решает это, но не полностью. При добавлении нового синглтона — нужно обновить все примеры и все тесты.

### Где появится хаос

**Версионирование контрактов между плоскостями не определено.**  
Когда Tool Plane станет отдельным сервисом — как Subject Plane узнает что Tool Plane поддерживает новый метод? Нет версии API, нет capability negotiation между сервисами (только между tools и sandbox).

**`SubjectKind` как enum — хрупкость при расширении.**  
Добавить новый kind = изменить enum в `aq_schema` + добавить case в `SubjectSession.send()` switch + добавить executor. Если забыл добавить case — runtime exception. Компилятор не поможет если switch не exhaustive (а он не exhaustive для `_` default case).

---

## 7. Риски

### Single Points of Failure

| Компонент | Риск | Последствие |
|---|---|---|
| Docker daemon | Падение | Все sandbox операции недоступны |
| LLM провайдер | Недоступность | Все llm_agent сессии падают |
| In-memory state | Перезапуск процесса | Потеря всех субъектов и сессий |
| `aq_schema` | Некорректное изменение | Ломает все пакеты одновременно |

### Нестабильные решения

**`docker` CLI через `Process.run`** — это не production подход. Docker SDK (через HTTP API) надёжнее: нет зависимости от PATH, нет shell injection риска, есть structured errors. Сейчас `docker rm -f` может упасть тихо если контейнер уже удалён.

**Статические синглтоны без scope** — при параллельных тестах синглтоны конфликтуют. `reset()` между тестами — это race condition если тесты параллельные.

**`GitRepoProvisioner` — нет lock при параллельном clone.**  
Два параллельных вызова `provision()` с одним `cacheKey` → два одновременных `git clone` в одну директорию → corruption. Нет mutex, нет atomic check-and-set.

### Критические зависимости

`LlmAgentExecutor` жёстко привязан к OpenAI-compatible API формату. Если провайдер меняет формат tool_calls (Anthropic делает это иначе) — нужно менять executor. Нет адаптерного слоя между форматами LLM провайдеров.

---

## 8. Непроработанные зоны

### Отсутствующие части архитектуры

**Нет механизма обновления субъекта.**  
`register()` добавляет новую версию. Но что происходит с активными сессиями старой версии? Нет graceful migration, нет drain period.

**Нет health check для субъектов.**  
`provision()` клонирует репо и считает что всё готово. Нет проверки что entrypoint реально работает. Нет liveness/readiness probe как в Kubernetes.

**Нет retry политики для сессий.**  
Если `session.send()` упал из-за transient ошибки — клиент должен создать новую сессию с нуля. Нет at-least-once delivery, нет idempotency keys.

**Нет quota и rate limiting.**  
Один субъект может создать бесконечное количество сессий, каждая создаёт Docker контейнер. Нет лимитов на namespace уровне.

### Неучтённые сценарии

**Долгоживущие сессии.** Что если сессия работает 2 часа? Docker контейнер жив, LLM делает 50 round-trips. Нет heartbeat, нет timeout enforcement на уровне сессии (только на уровне одного `send()` вызова через `maxExecutionTime`).

**Субъект вызывает субъект вызывает субъект.** Max depth=3 в графе зависимостей — это правило регистрации, не правило выполнения. Во время выполнения Subject-as-Tool может создать цепочку глубже если субъекты зарегистрированы независимо.

**Sandbox escape.** `LocalFsContext` ограничивает пути через capability matching. Но `SimpleProcContext` запускает процессы с `workingDirectory`. Процесс может сделать `cd /` и работать вне sandbox. Нет chroot, нет namespace isolation на уровне OS для LocalFS runtime.

**Concurrent writes в один sandbox.** Два tool call одновременно пишут в один файл в sandbox — нет file locking.


---

## 9. Сравнение с индустрией

### Singleton pattern vs Dependency Injection

| Аспект | AQ Platform (сейчас) | Индустрия (production) |
|---|---|---|
| Инициализация | `Interface.initialize(impl)` статически | DI контейнер (get_it, riverpod, injectable) |
| Scope | Глобальный, один на процесс | Request scope, session scope, singleton scope |
| Тестируемость | `reset()` между тестами | Mock injection без глобального состояния |
| Multi-tenant | Невозможен в одном процессе | Разные scope для разных tenants |

**Почему это важно:** При переходе к multi-tenant или при запуске нескольких изолированных стеков в одном процессе (тесты, staging) — статические синглтоны станут блокером. Это не теоретический риск — это первое что сломается при написании нормальных integration тестов.

### Capability Security

| Аспект | AQ Platform | E2B / Modal |
|---|---|---|
| Модель | Capability-based (декларативная) | Конфигурационная (imperative) |
| Enforcement | Application level (Dart code) | OS level (seccomp, namespaces) |
| Escape risk | Высокий для LocalFS | Низкий (kernel enforced) |

**Вывод:** Capability model правильная и более выразительная чем у конкурентов. Но enforcement только на уровне приложения — это не security boundary, это best-effort. Для production нужен OS-level enforcement (Docker уже даёт это для docker runtime, но LocalFS — нет).

### Subject Lifecycle vs Kubernetes Pod

| Аспект | AQ Subject | Kubernetes Pod |
|---|---|---|
| Состояния | creating → ready → disposed | Pending → Running → Succeeded/Failed |
| Health checks | Нет | liveness + readiness + startup probes |
| Restart policy | Нет | Always / OnFailure / Never |
| Resource limits | Declared, not enforced (LocalFS) | Enforced by cgroups |
| Graceful shutdown | dispose() | terminationGracePeriodSeconds |

**Вывод:** AQ Subject — это упрощённый Pod без lifecycle management. Для production нужны хотя бы health checks и restart policy.

### CircuitBreaker

| Аспект | AQ Platform | Resilience4j / Polly |
|---|---|---|
| Состояния | closed/open/half-open | То же |
| Метрики | Нет экспорта | Prometheus/Micrometer интеграция |
| Bulkhead | Нет | Есть |
| Rate limiter | Нет | Есть |
| Timeout | Есть (Future.timeout) | Есть |

CircuitBreaker реализован правильно. Не хватает экспорта метрик и bulkhead паттерна.

---

## 10. Рекомендации

### R-01: Заменить статические синглтоны на ServiceLocator с scope

**Проблема:** Глобальное состояние, нет multi-tenant, тесты конфликтуют.

**Решение:** Ввести `AQPlatformContext` — объект который держит все зависимости и передаётся явно или через zone-local storage.

```dart
// Вместо: ISandboxProvider.instance
// Стать:
final ctx = AQPlatformContext.current; // zone-local
ctx.sandboxProvider.create(spec);
```

Это не переписывание — это добавление слоя. Старый `Interface.instance` может делегировать к `AQPlatformContext.current.interface`.

**Влияние:** Высокое. Затрагивает все пакеты. Но это фундамент для multi-tenant и нормальных тестов.  
**Сложность:** Средняя. 2-3 недели.

### R-02: Persistence через существующий Data Layer — немедленно

**Проблема:** Перезапуск = потеря всего.

**Решение:** Реализовать `ISubjectRepository` и `IToolRepository` через `dart_vault`. Модели уже имеют `toJson()`/`fromJson()`. Это механическая работа.

**Влияние:** Критическое. Без этого нет продукта.  
**Сложность:** Низкая. 3-5 дней.

### R-03: Tool output size contract

**Проблема:** Агент получает 50KB JSON от tool и передаёт в LLM → timeout/error.

**Решение:** Добавить `maxOutputBytes` в `ToolContract`. `IToolRuntimeExecutor` truncate output если превышен лимит. Агент получает truncated output + флаг `truncated: true`.

**Влияние:** Низкое на архитектуру, высокое на надёжность.  
**Сложность:** Низкая. 1 день.

### R-04: Заменить docker CLI на Docker HTTP API

**Проблема:** `Process.run('docker', ...)` — нет structured errors, нет connection pooling, shell injection риск.

**Решение:** Использовать Docker Engine API напрямую через HTTP (`/var/run/docker.sock`). Dart `http` пакет поддерживает Unix sockets через `HttpClient`.

**Влияние:** Средняя надёжность улучшится. Нет влияния на интерфейсы.  
**Сложность:** Средняя. 1 неделя.

### R-05: Mutex в GitRepoProvisioner

**Проблема:** Параллельные clone в одну директорию → corruption.

**Решение:** `Map<String, Completer>` как lock per cacheKey. Второй вызов ждёт первый.

**Влияние:** Нулевое на архитектуру. Критично для надёжности.  
**Сложность:** Низкая. 2 часа.

### R-06: Integration тесты для полного flow

**Проблема:** Нет тестов на стыке компонентов.

**Решение:** Один integration тест: register → provision → createSession → send → dispose. С mock LLM handler. Запускается в CI.

**Влияние:** Высокое на качество. Поймает регрессии немедленно.  
**Сложность:** Низкая. 1 день.

---

## 11. Альтернативные подходы

### Альтернатива 1: Event-driven вместо request-response

**Сейчас:** `session.send(input)` → синхронный ответ (или timeout).

**Альтернатива:** Subject получает задачу через очередь (NATS/Redis Streams), публикует результат в другую очередь. Клиент подписывается на результат.

**Плюсы:**
- Долгоживущие задачи без timeout
- Retry из коробки
- Субъект может быть на другой машине без HTTP сервера
- Backpressure естественный

**Минусы:**
- Сложнее для простых сценариев
- Нужна инфраструктура (брокер)
- Streaming ответа сложнее

**Когда применять:** Когда задачи занимают минуты/часы, когда нужна надёжная доставка, когда субъекты распределены по машинам.

**Вывод:** Не замена, а дополнение. Текущий request-response правильный для интерактивных сценариев. Event-driven нужен для batch/async задач. Оба нужны.

### Альтернатива 2: WASM вместо Docker для изоляции

**Сейчас:** Docker контейнер для изоляции субъектов.

**Альтернатива:** WASM runtime (wasmtime/wasmer) для субъектов написанных на языках с WASM target.

**Плюсы:**
- 10ms startup vs 5s Docker cold start
- Нет Docker daemon зависимости
- Работает в браузере (edge computing)
- Меньше overhead

**Минусы:**
- Не все языки компилируются в WASM
- WASM Component Model ещё не стабилен
- Меньше возможностей (нет полного POSIX)

**Когда применять:** Для лёгких субъектов (скрипты, трансформации). Не для полноценных агентов с git_repo.

**Вывод:** WasmModuleSource уже есть в схеме как заглушка. Правильная долгосрочная цель для лёгких субъектов.

---

## 12. Итоговая оценка

### Что оценивается

| Критерий | Оценка | Комментарий |
|---|---|---|
| Архитектурная идея | 9/10 | Три плоскости + capability security — сильно |
| Реализация идеи | 5/10 | Прототип, не продукт. Нет persistence, нет streaming |
| Масштабируемость | 4/10 | Статические синглтоны, in-memory state, один Docker daemon |
| Надёжность | 5/10 | CircuitBreaker есть, но нет health checks, нет retry, нет persistence |
| Скорость разработки | 7/10 | DIP соблюдён, контракты чистые, но нет integration тестов |
| Безопасность | 6/10 | Capability model правильная, но enforcement только application-level |
| Готовность к production | 3/10 | Нет persistence, нет auth, нет streaming, нет мониторинга |

### Главный вывод

Архитектурная идея — **сильная и правильная**. Три плоскости, capability-based security, DIP через aq_schema — это не просто красивые слова, это реально построено и работает.

Проблема в разрыве между идеей и реализацией. Идея описывает production platform. Реализация — это хорошо структурированный прототип. Разрыв конкретный:

1. Нет persistence → нет продукта
2. Нет streaming → нет UX
3. Статические синглтоны → нет масштабирования
4. LocalFS без OS isolation → нет реальной безопасности

Хорошая новость: все эти проблемы решаемы без переписывания архитектуры. Контракты правильные. Нужно добавить реализации, не менять интерфейсы.

**Приоритет действий:**
1. Persistence (R-02) — 3-5 дней, разблокирует всё остальное
2. Tool output contract (R-03) — 1 день, критично для надёжности
3. Integration тесты (R-06) — 1 день, предотвращает регрессии
4. Mutex в GitRepoProvisioner (R-05) — 2 часа, критичный баг
5. AQPlatformContext (R-01) — 2-3 недели, фундамент для масштабирования

Идею не нужно менять. Нужно довести реализацию до уровня идеи.
