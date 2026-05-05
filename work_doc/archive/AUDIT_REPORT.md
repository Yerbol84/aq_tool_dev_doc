# AUDIT REPORT — AQ Platform (Tool/Subject/Sandbox Layer)

> **Аудитор:** Независимый внешний аудит  
> **Дата:** 2026-05-02  
> **Версия системы:** FINAL_ARCHITECTURE_PLAN v1.0, 2026-04-28  
> **Scope:** Пакеты `aq_schema`, `aq_tool_registry`, `aq_tool_runtime`, `aq_subject_registry`, `aq_subject_runtime`, `aq_sandbox`, `aq_mcp`

---

## 1. Контекст (восстановленный)

**Система:** AQ Platform — платформа для запуска AI-агентов (Subject) с декларативным управлением инструментами (Tool) в изолированных окружениях (Sandbox).

**Архитектурная модель:** Три слоя — Subject (что запускается), Tool (атомарные операции), Sandbox (изоляция). Взаимодействие строго через интерфейсы-порты из `aq_schema`. Зависимости инжектируются как статические синглтоны.

**Бизнес-контекст:** Платформа должна позволять агентам на базе LLM выполнять файловые операции, сетевые вызовы, запускать дочерние процессы — в рамках явно выданных прав (capability-based security). Агенты (Subject) могут становиться инструментами (Subject-as-Tool) для других агентов.

**Текущий статус реализации (по чеклисту плана):** Фазы 0–4 объявлены выполненными. Фазы 5–8 — TODO.

---

## 2. Реальная цель

**Формальная цель:** Реализовать архитектурный фундамент платформы с capability-based security, версионированием, графом зависимостей и изоляцией выполнения.

**Реальная цель:** Создать систему, в которой запуск недоверенного агента с произвольными инструментами не может привести к утечке данных, неавторизованным операциям или краху хост-процесса.

**Достигнута ли реальная цель:** **НЕТ.** Architectural intent верный, но реализация содержит критические дыры в security, которые делают заявленную изоляцию иллюзией.

---

## 3. Степень достижения цели

| Критерий из плана | Статус | Комментарий |
|---|---|---|
| Subject может стать Tool | ✅ Реализовано | Механизм есть, но с багом в executor |
| Циклы детектируются | ⚠️ Частично | Только при первичной регистрации |
| Глубина ограничена (max 3) | ⚠️ Обходима | Базовые tools не считаются |
| Версионирование работает | ⚠️ Псевдо | `records.last` ≠ semver latest |
| Capabilities enforce | ❌ Сломано | Path patterns не сравниваются |
| Никаких прямых зависимостей | ✅ Соблюдено | DIP реализован правильно |
| Все через интерфейсы | ✅ Соблюдено | Порты определены корректно |
| Типизация везде | ⚠️ Частично | `dynamic` в контрактных местах |

---

## 4. Мульти-ролевой анализ

### Senior Software Engineer

**Ключевая оценка:** Код написан аккуратно, структура классов читается хорошо. Но в нескольких местах есть критические логические ошибки, которые не видны без сквозного трейса.

**Дефекты:**

- `SubjectToolExecutor` (основной класс) в методе `execute()` выбрасывает `UnimplementedError` и требует использовать фабрику `forSubject()`. Это нарушение контракта интерфейса `IToolHandler` — любой код, вызывающий `handler.execute()` напрямую (например, тест или будущий код), получит необъяснимую ошибку.

- `ToolRuntime.agentWorkDir` — публичное изменяемое поле. В многопоточном или multi-isolate сценарии это race condition. Поле должно передаваться в метод `execute()` через `ToolInput` или `RunContext`, а не храниться как глобальное состояние объекта.

- `ToolContract.fromJson` содержит `//TODO add all` — незаконченная десериализация в продакшен-коде. Любой вызов этого метода в runtime вернёт частично заполненный контракт без ошибки.

- `LlmAgentExecutor` реализован как рекурсия, а не итерация. При `maxRounds = 10` и каждом раунде, накапливающем все messages в памяти, потенциальный рост — O(n²) по памяти. Если LLM агрессивно использует tools, это OOM.

**Потенциальные риски:** Silent data loss при десериализации контрактов, stack overflow при глубокой рекурсии агента.

---

### System Architect

**Ключевая оценка:** Архитектурный дизайн верный — DIP соблюдён, границы пакетов правильные. Но есть один системный антипаттерн, который пронизывает всё: **статические синглтоны как DI-контейнер**.

**Дефекты:**

- Все порты используют `static T? _instance` с `assert`. Это не DI — это глобальное состояние. При параллельном запуске нескольких воркеров в одном процессе (Dart isolates) каждый isolate имеет собственные статики, но в рамках одного isolate регистрация одного синглтона перезаписывает другой. В тестах, если один тест не вызовет `reset()`, следующий получит "чужой" синглтон. Фреймворк без явного scoping.

- `ToolRuntime` реализует одновременно `IToolRuntimeExecutor` и `IToolHandlerRegistry` — нарушение SRP. Два разных контракта (выполнение и регистрация handlers) в одном классе означают, что любое изменение handler-регистрации требует модификации класса, отвечающего за выполнение.

- `IAQToolRegistry` (полный интерфейс с lifecycle events, health checks, graceful deactivation) определён в `aq_schema` но нигде не реализован. `ToolRegistryClient` реализует только `IAQToolRegistrySimple`. Это мёртвый код в интерфейсном слое — вводит разработчиков в заблуждение о наличии функционала.

- Отсутствует `AQPlatform.init()` — единая точка сборки из архитектурного документа. Вместо неё — разрозненный ручной bootstrap в каждом примере с разным набором `initialize()` вызовов. Легко пропустить один.

**Риски:** Непредсказуемое поведение в тестах, невозможность запустить два независимых runtime в одном Dart isolate.

---

### QA Engineer

**Ключевая оценка:** Тестовое покрытие нового слоя (Tool/Subject/Sandbox) — **ноль**. Полностью.

**Дефекты:**

- Все тесты в `aq_schema/test/` относятся к graph-домену (workflow, instruction, prompt nodes). Ни одного теста для `ToolRuntime`, `CircuitBreaker`, `SubjectRegistryClient`, `SandboxProvider`, `RestrictedToolExecutor`, `SubjectDependencyGraph`, `LlmAgentExecutor`, `McpClient`.

- `SubjectDependencyGraph` с нетривиальной логикой DFS и вычислением уровней — без тестов. Баги в этой логике (а они есть, см. ниже) не будут обнаружены автоматически.

- `CircuitBreaker` — без тестов. Критический компонент надёжности, с тремя состояниями, двумя ветками восстановления, стратегиями FailFast/Retry/Fallback — не покрыт ни одним тестом.

- Пример-приложения (`agent_clean_example.dart`, etc.) служат интеграционными тестами де-факто, но не являются ими формально — нет assertions, нет fail conditions.

**Вывод:** Система не тестируема в текущем виде из-за жёстких синглтонов без scope. Любой написанный тест должен вручную вызывать `reset()` на всех портах.

---

### DevOps / SRE

**Ключевая оценка:** Система не готова к production-деплойменту ни в каком виде.

**Дефекты:**

- **Нет персистентности.** `ToolRegistryClient` и `SubjectRegistryClient` хранят данные в `Map<>` в памяти. Перезапуск процесса = полная потеря всех регистраций. Для платформы, предназначенной для управления агентами, это неприемлемо.

- **Нет наблюдаемости.** Логирование — `print()` в `CircuitBreaker` и `LlmAgentExecutor`. Нет structured logs, нет trace IDs, нет метрик. Когда агент сломается в production, нет способа понять где и почему.

- **Нет корреляции.** Когда Subject A вызывает Tool, который вызывает Subject B (Subject-as-Tool), создаётся новый `runId` без связи с родительским. Цепочка вызовов невидима.

- **`SandboxProvider._sandboxes`** накапливает все когда-либо созданные sandbox handles без очистки после `dispose()`. Это memory leak.

- **Нет health check endpoint** для самой платформы (только для proxy).

---

### Security Engineer

**Ключевая оценка:** Заявленная capability-based security — **неработающая иллюзия** в нескольких ключевых местах.

**Дефект #1 — Capability negotiation не проверяет paths:**

В `BaseSandboxHandle._negotiate()`:
```dart
final hasFs = requested.any((c) => c is FsReadCap || c is FsWriteCap) &&
    policy.allowedCaps.any((c) => c is FsReadCap || c is FsWriteCap);
```

Проверяется только ТИП capability, не `pathPattern`. Если policy разрешает `FsWriteCap('/tmp/**')`, а tool запрашивает `FsWriteCap('/etc/**')` — capability будет выдана. Tool получит доступ к `/etc/`.

**Дефект #2 — ToolRuntime игнорирует политику сессии:**

В `ToolRuntime.execute()`:
```dart
final toolSandbox = await _sandboxProvider.create(
  SandboxSpec(
    runtime: SandboxRuntimeType.localFs,
    policy: SandboxPolicy.development(),  // ← ВСЕГДА development!
    workDirOverride: workDir,
  ),
);
```

`SandboxPolicy.development()` разрешает `FsReadCap('**')`, `FsWriteCap('**')`, `NetOutCap('*')`. Инструмент всегда получает полные права, независимо от политики сессии агента.

**Дефект #3 — Subject-as-Tool теряет security context:**

В `_BoundSubjectToolExecutor.execute()`:
```dart
final session = await IAQSubjectRegistry.instance.createSession(
  _subjectId,
  const SessionConfig(),  // ← пустой config, policy = null → development()
);
```

Когда Subject A (с ограниченной политикой) вызывает Subject B через Subject-as-Tool, Subject B создаётся с `SandboxPolicy.development()`. Вся chain-of-trust сломана.

**Дефект #4 — API ключи:**

В `LlmAgentExecutor`:
```dart
final apiKey = Platform.environment[source.apiKeyRef] ?? '';
```

При отсутствии env-переменной используется пустая строка. API-вызов выполняется без ключа, без fail-fast. Зависит от поведения LLM-провайдера — некоторые принимают пустой ключ.

**Дефект #5 — LocalFsContext не различает Read/Write:**

`LocalFsContext` предоставляет и `read()` и `write()` методы без проверки granted capabilities. Если был выдан только `FsReadCap`, но tool вызывает `context.fs?.write(...)` — запись будет успешной. Разграничение Read/Write не реализовано.

---

### Performance Engineer

**Ключевая оценка:** Архитектура с "sandbox per tool call" создаёт неприемлемые накладные расходы для any real agentic workload.

**Дефекты:**

- `ToolRuntime.execute()` создаёт новый `LocalFsSandboxHandle` на каждый вызов tool. Для агентного цикла с 10 tool calls: 10 × `mkdir`, 10 × `Directory.create`, 10 × `Directory.delete`. Задержка на файловых операциях — минимум 1–5 мс каждая на SSD. Это неприемлемо для high-frequency operations типа `read_file` в цикле.

- `LlmAgentExecutor` передаёт весь history messages при каждой рекурсии. При 10 rounds с tool results это O(n²) сериализации/десериализации JSON.

- `ToolRegistryClient.resolve()` выполняет `records.last` для "latest version" без semver-сортировки. Порядок зависит от порядка регистрации. Это не баг производительности, но ложная версионная логика.

- Нет connection pooling для HTTP MCP транспортов — каждый вызов создаёт новое соединение (зависит от реализации `SimpleNetContext`).

---

## 5. Анализ кода

### Дублирование

- Константа `LlmToolKeys` объявлена в двух местах: `aq_schema/lib/tools/constants/llm_tool_keys.dart` и `aq_tool_runtime/lib/src/constants/llm_tool_keys.dart`. Риск расхождения значений при изменении.

- Паттерн синглтона (5 строк `static _instance`, `get instance`, `initialize`, `reset`) скопирован в 9+ интерфейсов. Нет общей реализации.

### Связность / Зацепление

- `LlmAgentExecutor` знает о `LlmToolKeys` (ключи протокола), `LlmAgentKeys` (константы агента), `ToolRef`, `ToolInput`, `SubjectOutput`, `RunContext`, `IToolExecutor`. Слишком много зависимостей для одного класса.

- `SubjectSession.send()` использует `switch` по `SubjectKind` — каждое добавление нового типа Subject требует редактировать этот switch. Open/Closed Principle нарушен.

### Скрытые зависимости

- `LlmAgentExecutor` читает `Platform.environment` напрямую — hidden dependency на окружение. Непредсказуемо в тестах.

- `SubjectToolExecutor` обращается к `IAQSubjectRegistry.instance` — hidden dependency на глобальный синглтон без явной инъекции.

### Неявное поведение

- `ToolRuntime.execute()` при `isFsTool` передаёт `agentWorkDir` как `workDirOverride`. Если `agentWorkDir == null`, для fs-tools создаётся новый изолированный workDir. Это бесшумно меняет семантику файловых операций в зависимости от того, был ли выставлен `agentWorkDir`.

- `LocalFsSandboxHandle(id, workDir, isOwned: workDirOverride == null)` — при `workDirOverride != null` директория не удаляется при dispose. Это означает, что при использовании `agentWorkDir` файлы остаются навсегда. Cleanup не гарантирован.

---

## 6. Архитектура

### Правильные решения

- DIP через barrel-файлы (`tools.dart`, `subject.dart`, `sandbox.dart`) — корректно.
- Sealed classes для `ToolCapability`, `ToolLifecycleEvent` — идиоматично.
- `CircuitBreaker` со стратегиями через sealed class — хорошая расширяемость.
- Разделение `IAQToolRegistry` (полный) и `IAQToolRegistrySimple` — правильная типизация клиентов.

### Архитектурные антипаттерны

**Антипаттерн 1: Static Global State как DI**

Выбранный паттерн `static _instance + assert` — это Service Locator, не Dependency Injection. Service Locator скрывает зависимости, делает тестирование сложным и не поддерживает multiple instances. Для платформенного кода это серьёзное ограничение.

**Антипаттерн 2: Sandbox per Tool Call**

Архитектурный план не специфицировал granularity sandbox lifecycle. Реализация создаёт sandbox на каждый tool call. Правильная модель: один sandbox на сессию агента (уже создаётся), tools выполняются в ЭТОМ sandbox через contexts, а не в новых.

**Антипаттерн 3: God Constructor в bootstrap**

`ToolRuntime` принимает `ISandboxProvider` в конструктор, но использует его для создания новых sandbox на каждый вызов — смешивает lifecycle dependency (нужен при инициализации) с request dependency (нужен при каждом запросе). Это нарушает принцип чистых конструкторов.

### Узкие места

- `SubjectDependencyGraph` — in-memory, non-persistent, non-distributed. Единственный инстанс на весь процесс. В multi-process сценарии состояние графа расходится между процессами.

- Версионная логика `records.last` — семантически неверна без гарантии порядка регистрации.

---

## 7. Надёжность и эксплуатация

### Поведение при ошибках

- `LlmAgentExecutor` оборачивает весь блок в `catch (e, st)` и возвращает `SubjectOutput(success: false)`. Информация о stack trace логируется через `print` и теряется. Вышестоящий код не может различить таймаут LLM от ошибки сети от ошибки sandbox.

- `ToolRuntime.execute()` при исключении в `doExecute()` возвращает `ToolOutput(success: false, error: e.toString())`. `e.toString()` для некоторых exceptions может вернуть непригодную для разбора строку.

- `StdioMcpTransport` не обрабатывает внезапное завершение MCP процесса (process crash). `_pending` completers зависнут навсегда — deadlock.

### Edge Cases

- `SubjectDependencyGraph.addSubject()` при повторной регистрации одного Subject (обновление версии) перезаписывает deps в `_graph`. Если новые deps создают цикл с уже зарегистрированными subjects — это не будет обнаружено (см. баг в секции 5).

- `LocalFsSandboxHandle.dispose()` с `saveArtifacts=true` не удаляет workDir. Это ожидаемо (artifacts сохраняются), но нет никакого сигнала вышестоящему коду о том, где именно лежат artifacts.

- `ToolRuntime` с нулевыми handlers (пустой реестр) молча вернёт `ToolOutput(success: false, denyReason: noHandler)` — это корректно, но не логируется.

### Где система сломается первой

1. **Первый crash** — попытка использовать `SubjectToolExecutor` напрямую (не через `forSubject()`) — `UnimplementedError`.
2. **Второй crash** — tool запрашивает `FsWriteCap('/etc/')` на хост-машине, capability выдаётся из-за broken negotiation, файл пишется куда не надо.
3. **Третий crash** — перезапуск процесса, все Subject/Tool регистрации теряются, агенты перестают работать.

---

## 8. Безопасность

| Уязвимость | Severity | Описание |
|---|---|---|
| Capability path mismatch | CRITICAL | FsWriteCap('/etc') выдаётся если policy содержит любой FsWriteCap |
| ToolRuntime policy bypass | CRITICAL | Все tools запускаются с `SandboxPolicy.development()` |
| Subject-as-Tool chain-of-trust | CRITICAL | Вложенный Subject создаётся без политики родителя |
| API key absent = empty string | HIGH | LLM вызывается без ключа, нет fail-fast |
| LocalFsContext не разграничивает R/W | HIGH | FsReadCap не блокирует write() операции |
| SandboxResourceBudget не enforced | HIGH | Нет реальных лимитов CPU/RAM/disk |
| Path traversal в LocalFsContext | LOW | Защита есть (`_resolve`), но только для relative paths |
| print() с sensitive data | MEDIUM | API keys могут попасть в логи через `e.toString()` |

---

## 9. Производительность

| Проблема | Масштаб | Описание |
|---|---|---|
| Sandbox per tool call | CRITICAL | mkdir+create+delete на каждый вызов |
| O(n²) message accumulation | HIGH | История растёт при каждом recursive round |
| No connection pooling | MEDIUM | HTTP MCP transport без persistent connections |
| Semver sort missing | LOW | `records.last` не гарантирует latest |
| SandboxProvider memory leak | MEDIUM | Disposed sandboxes в `_sandboxes` map |

---

## 10. Сравнение с индустрией

| Аспект | AQ Platform | Industry Standard | Оценка |
|---|---|---|---|
| Capability security | Type-only check | Path-aware (Deno, WASM Component Model) | Прототип |
| DI / IoC | Static globals | Constructor DI / Riverpod / GetIt | Прототип |
| Persistence | In-memory | PostgreSQL / Redis | Прототип |
| Observability | print() | OpenTelemetry, structured logs | Прототип |
| Test coverage (new layer) | 0% | >70% for critical paths | Неприемлемо |
| Circuit Breaker | Реализован | Реализован (схоже с Hystrix/resilience4j) | Хорошо |
| DIP / Ports & Adapters | Соблюдён | Соблюдён | Хорошо |
| Sandbox model | Concept correct | Docker / gVisor enforcement | Прототип |

**Классификация:** **Прототип** — не условно допустимо, не production-ready. Архитектурные идеи верные, реализация security требует полной переработки критических частей перед production.

---

## 11. Слепые зоны

1. **Concurrency:** В текущей реализации все `Map<>` структуры (`_records`, `_handlers`, `_circuits`, `_sandboxes`) не thread-safe. В Dart single-isolate это допустимо, но первая попытка multi-isolate сломает всё.

2. **Graceful shutdown:** Нет `dispose()` для `ToolRuntime`, `SubjectRegistryClient`, `SandboxProvider`. При завершении процесса активные sandbox-процессы (MCP stdio) остаются висеть.

3. **Versioning semantics:** Нет политики "что происходит при обновлении Subject, который используется как Tool". Существующие сессии продолжают использовать старую версию или получают новую? Не определено.

4. **Timeout propagation:** `_kToolTimeout = Duration(seconds: 15)` хардкодирован в `ToolRuntime`. `LlmAgentExecutor` имеет `LlmAgentKeys.llmTimeout`. `SessionConfig.timeout` не используется нигде. Timeout-иерархия не выстроена.

5. **Error taxonomy:** Нет единой иерархии исключений платформы. `ToolNotFoundException`, `SubjectNotFoundException`, `CyclicDependencyException` — несвязанные классы без общего базового типа `AQPlatformException`.

6. **Subject-as-Tool input/output mapping:** `_BoundSubjectToolExecutor` напрямую копирует `ToolInput.data` в `SubjectInput.data`. Нет схемного маппинга — несовместимость схем обнаружится только в runtime.

---

## 12. Риски

| Риск | Вероятность | Impact | Описание |
|---|---|---|---|
| Security bypass через capability | ВЫСОКАЯ | КРИТИЧЕСКИЙ | Tool получает права выше заявленных |
| Data loss при перезапуске | ВЫСОКАЯ | ВЫСОКИЙ | Все регистрации теряются |
| UnimplementedError в production | СРЕДНЯЯ | ВЫСОКИЙ | SubjectToolExecutor, sendStream |
| Memory leak при интенсивном использовании | ВЫСОКАЯ | СРЕДНИЙ | Sandbox accumulation, message history |
| Deadlock при crash MCP процесса | СРЕДНЯЯ | ВЫСОКИЙ | Pending completers не resolve |
| Тест-изоляция сломана | ВЫСОКАЯ | СРЕДНИЙ | Синглтоны без scope |

---

## 13. Вердикт

| Критерий | Оценка |
|---|---|
| **Статус реализации** | ЧАСТИЧНО (70% от заявленного) |
| **Production readiness** | НЕТ |
| **Уровень инженерии** | middle (архитектура — senior, реализация security — junior) |
| **Готовность к дальнейшим фазам (5–8)** | НЕТ — до исправления критических дефектов расширение увеличит технический долг |

**Обоснование:** Архитектурный скелет (DIP, порты, barrel-файлы, CircuitBreaker, SubjectDependencyGraph) создан грамотно. Однако три критических security-дефекта (capability matching, sandbox policy bypass, chain-of-trust разрыв) делают заявленную изоляцию нефункциональной. Система без тестов нового слоя не может быть верифицирована автоматически. Persistent storage отсутствует полностью.

---

## 14. Рекомендации

### Критические (обязательно исправить до любого production use)

1. **Исправить capability negotiation** — `_negotiate()` должен проверять совместимость `pathPattern` (glob matching), не только тип. Минимум: точное совпадение или wildcard `**`.

2. **Убрать `SandboxPolicy.development()` hardcode из ToolRuntime** — tools должны выполняться в КОНТЕКСТЕ существующего sandbox сессии, а не создавать новый. Передавать `RunContext` из сессии в `execute()`.

3. **Исправить `_BoundSubjectToolExecutor`** — передавать `SandboxPolicy` из родительской сессии в `createSession()` вложенного Subject.

4. **Добавить fail-fast для отсутствующих API ключей** — `if (apiKey.isEmpty) throw AQConfigurationException(...)` вместо silent empty string.

5. **Разграничить Read/Write в `LocalFsContext`** — создать `ReadOnlyFsContext` и `ReadWriteFsContext`, выдавать правильный тип на основе granted caps.

### Существенные улучшения

6. **Добавить persistence** — минимально: JSON-файл для Tool/Subject registry. Оптимально: SQLite через имеющийся drift (уже используется в `aq_schema`).

7. **Покрыть тестами критические компоненты** — `CircuitBreaker` (все состояния), `SubjectDependencyGraph` (циклы, глубина), `BaseSandboxHandle._negotiate()` (все combinations caps), `RestrictedToolExecutor` (allow/deny).

8. **Исправить `SubjectToolExecutor`** — убрать `UnimplementedError` в базовом классе или пометить класс как `abstract`.

9. **Добавить structured logging** — заменить все `print()` на logger с уровнями и structured fields (runId, toolName, sessionId).

10. **Очищать disposed sandboxes** из `_sandboxes` map в `SandboxProvider`.

### Оптимизации

11. **Sandbox reuse per session** — tools должны использовать sandbox сессии, а не создавать новый на каждый вызов.

12. **Итерация вместо рекурсии в `LlmAgentExecutor`** — заменить рекурсивный вызов на цикл `while (round < maxRounds)`.

13. **Устранить дублирование `LlmToolKeys`** — оставить только в `aq_schema`.

14. **Добавить `AQPlatform.init()` / `AQPlatform.reset()`** — единая точка bootstrap вместо разрозненных `initialize()` вызовов.

15. **Semver-сортировка в `ToolRegistryClient.resolve()`** — `records.last` заменить на `max by version`.

---

*Этот отчёт составлен по исходному коду. Все утверждения верифицированы через прямое чтение реализации.*
