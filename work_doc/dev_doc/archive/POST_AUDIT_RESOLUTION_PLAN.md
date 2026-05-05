# POST-AUDIT RESOLUTION PLAN — AQ Platform

> Основание: ARCHITECTURE_REVIEW.md  
> Принцип: одна проблема = одна корневая причина = одно чёткое решение  
> Правило: никаких костылей, только системные изменения

---

## 1. Обзор проблем

| ID | Название | Тип | Приоритет |
|---|---|---|---|
| P-01 | Статические синглтоны — глобальное состояние | Архитектурная | CRITICAL |
| P-02 | Нет персистентности | Эксплуатационная | CRITICAL |
| P-03 | Session state не переживает перезапуск | Эксплуатационная | CRITICAL |
| P-04 | `sendStream` — UnimplementedError | Продуктовая | HIGH |
| P-05 | RunContext владеет живыми ресурсами без явного ownership | Архитектурная | HIGH |
| P-06 | SubjectToolExecutor — новый контейнер на каждый tool call | Архитектурная | HIGH |
| P-07 | Tool output без size contract | Кодовая | HIGH |
| P-08 | GitRepoProvisioner — нет lock при параллельном clone | Кодовая | HIGH |
| P-09 | docker CLI через Process.run | Эксплуатационная | MEDIUM |
| P-10 | SubjectKind как enum — хрупкость при расширении | Архитектурная | MEDIUM |
| P-11 | Нет integration тестов | Процессная | MEDIUM |
| P-12 | LocalFS sandbox escape через ProcContext | Архитектурная | MEDIUM |
| P-13 | LlmAgentExecutor жёстко привязан к OpenAI формату | Архитектурная | MEDIUM |
| P-14 | Нет health check и lifecycle для субъектов | Продуктовая | MEDIUM |
| P-15 | Нет quota и rate limiting | Эксплуатационная | LOW |

---

## 2. Детальный разбор

---

### P-01 — Статические синглтоны — глобальное состояние

**Описание**  
`ISandboxProvider._instance`, `IToolRuntimeExecutor._instance` и все остальные порты — статические поля класса. Один процесс = одна конфигурация платформы навсегда.

**Тип:** Архитектурная

**Root Cause**  
Синглтоны реализованы как статические поля потому что DI контейнер не был заложен с самого начала. Выбор "проще сейчас" — статика — создал глобальное состояние.

Почему это произошло (5 Whys):
1. Почему синглтоны статические? → Нужен глобальный доступ без передачи зависимостей.
2. Почему нужен глобальный доступ? → Пакеты не могут зависеть друг от друга, нет способа передать зависимость через конструктор.
3. Почему нет способа передать через конструктор? → DIP требует что пакет A не знает о пакете B.
4. Почему не использован DI контейнер? → Не был заложен в архитектуру изначально.
5. Почему не заложен? → Статика казалась достаточной для прототипа, но стала архитектурным решением.

**Решение (основное)**  
Ввести `AQPlatformContext` — scoped контейнер зависимостей, передаваемый через Dart Zone.

```dart
// aq_schema/lib/core/aq_platform_context.dart
final class AQPlatformContext {
  final ISandboxProvider sandboxProvider;
  final IToolRuntimeExecutor toolRuntime;
  final IAQSubjectRegistry subjectRegistry;
  // ... все зависимости

  static final _key = Object();

  static AQPlatformContext get current {
    final ctx = Zone.current[_key];
    assert(ctx != null, 'AQPlatformContext not set. Use AQPlatformContext.run().');
    return ctx as AQPlatformContext;
  }

  Future<T> run<T>(Future<T> Function() body) =>
      runZoned(body, zoneValues: {_key: this});
}
```

Старый `Interface.instance` становится делегатом:
```dart
static ISandboxProvider get instance => AQPlatformContext.current.sandboxProvider;
```

Обратная совместимость сохраняется. Статический `initialize()` остаётся для точки сборки — он устанавливает default context.

**Альтернативы**
- `get_it` пакет — готовый DI контейнер. Плюс: меньше кода. Минус: внешняя зависимость в `aq_schema`, нарушает принцип минимальных зависимостей схемы.
- Передача через конструктор везде — правильно теоретически, но требует переписывания всех пакетов.

**Impact Analysis**
- Затронуты: все пакеты (используют `Interface.instance`)
- Изменение обратно совместимо если `instance` делегирует к context
- Тесты: `reset()` заменяется на `context.run(() => test())`

**Риски решения**  
Zone-local storage — нестандартный паттерн для Dart разработчиков. Нужна документация.

**Как предотвратить в будущем**  
Правило в `package_work_rules.xml`: "Новые зависимости добавляются в `AQPlatformContext`, не как отдельные статические синглтоны."

**Приоритет:** CRITICAL — но не первый. Зависит от P-02 (persistence) который проще и критичнее для продукта.

---

### P-02 — Нет персистентности

**Описание**  
Все данные (субъекты, инструменты, сессии) хранятся в `Map` в памяти. Перезапуск процесса = потеря всего.

**Тип:** Эксплуатационная

**Root Cause**  
Persistence не была реализована потому что Data Layer (`dart_vault`) существует как отдельный сервис, а интеграция с ним не была приоритизирована. Разработка шла "снизу вверх" — сначала логика, потом хранение.

Почему это произошло (5 Whys):
1. Почему нет persistence? → `SubjectRegistryClient` использует `Map<String, List<SubjectRecord>>`.
2. Почему Map? → Быстро реализовать, достаточно для прототипа.
3. Почему прототип стал основой? → Не было явного критерия перехода от прототипа к production.
4. Почему не было критерия? → Фазы разработки определены по функциональности, не по production-readiness.
5. Почему так? → Архитектурный план (target_doc) фокусируется на фичах, не на операционных требованиях.

**Решение (основное)**  
Реализовать `ISubjectRepository` и `IToolRepository` как порты в `aq_schema`, подключить через `dart_vault`.

Шаг 1 — добавить порты в `aq_schema`:
```dart
abstract interface class ISubjectRepository {
  static ISubjectRepository get instance => AQPlatformContext.current.subjectRepository;
  Future<void> save(SubjectRecord record);
  Future<SubjectRecord?> findById(String id);
  Future<List<SubjectRecord>> findAll({String? namespace});
  Future<void> delete(String id);
}
```

Шаг 2 — реализовать через vault в `aq_subject_registry`:
```dart
final class VaultSubjectRepository implements ISubjectRepository {
  // IAQVaultClient.instance.write/read через SubjectRecord.keys
}
```

Шаг 3 — `SubjectRegistryClient` использует `ISubjectRepository.instance` вместо Map.

Модели уже имеют `toJson()`/`fromJson()` и `Model.keys` — это механическая работа.

**Альтернативы**
- SQLite через `drift` пакет — автономно, без внешнего сервиса. Плюс: проще для single-node. Минус: не масштабируется горизонтально.
- PostgreSQL напрямую — production-grade. Плюс: полноценная БД. Минус: внешняя зависимость, сложнее для разработки.

**Impact Analysis**
- `aq_subject_registry`: заменить Map на ISubjectRepository
- `aq_tool_registry`: заменить Map на IToolRepository
- `aq_schema`: добавить два новых порта
- Точка сборки: инициализировать репозитории

**Риски решения**  
Vault клиент должен быть инициализирован до Subject Registry. Порядок инициализации важен.

**Как предотвратить в будущем**  
Добавить в Definition of Done: "Новый Registry компонент обязан иметь persistence реализацию. In-memory допустима только как тест-заглушка."

**Приоритет:** CRITICAL — первый в очереди.

---

### P-03 — Session state не переживает перезапуск

**Описание**  
Активная сессия = объект `SubjectSession` в памяти. При падении сервиса: сессия потеряна, Docker контейнер висит, клиент не знает что произошло.

**Тип:** Эксплуатационная

**Root Cause**  
Сессия спроектирована как ephemeral объект — создаётся, используется, уничтожается. Нет концепции "восстановимой сессии". Это правильно для простых сценариев, но неправильно для долгоживущих агентов.

Почему это произошло (5 Whys):
1. Почему сессия не восстанавливается? → Нет сохранения состояния сессии.
2. Почему нет сохранения? → `ISubjectSession` не имеет метода `checkpoint()`.
3. Почему нет checkpoint? → Не было требования к fault tolerance при проектировании.
4. Почему не было требования? → Фокус на функциональности, не на операционной надёжности.
5. Почему такой фокус? → Прототип → production переход не был явно спланирован.

**Решение (основное)**  
Разделить на два уровня:

**Уровень 1 (немедленно):** Session registry — хранить метаданные активных сессий в persistence layer. При старте сервиса — найти "orphaned" сессии и очистить их ресурсы (убить Docker контейнеры).

```dart
// При старте сервиса:
final orphaned = await ISessionRepository.instance.findActive();
for (final s in orphaned) {
  await ISandboxProvider.instance.forceRelease(s.sandboxId);
  await ISessionRepository.instance.markAbandoned(s.sessionId);
}
```

**Уровень 2 (долгосрочно):** Checkpoint/restore для долгоживущих сессий. Сохранять messages history, текущий round, состояние sandbox. Восстанавливать при reconnect.

**Impact Analysis**
- Новый порт `ISessionRepository` в `aq_schema`
- `SubjectSession.dispose()` должен удалять запись из репозитория
- Startup sequence в точке сборки: cleanup orphaned sessions

**Приоритет:** CRITICAL — решается вместе с P-02 (тот же механизм persistence).

---

### P-04 — `sendStream` — UnimplementedError

**Описание**  
`SubjectSession.sendStream()` бросает `UnimplementedError`. Для LLM агентов streaming — базовое UX требование.

**Тип:** Продуктовая

**Root Cause**  
Streaming требует изменений на трёх уровнях одновременно: LLM провайдер → executor → session → клиент. Это было отложено как "сложно", но сложность накапливается.

Почему это произошло (5 Whys):
1. Почему UnimplementedError? → Streaming не реализован.
2. Почему не реализован? → Требует SSE/chunked response от LLM + передачи chunks через сессию.
3. Почему это сложно? → `OpenAiCompatibleLlmHandler` не поддерживает stream mode.
4. Почему не поддерживает? → HTTP клиент читает response целиком, не как stream.
5. Почему так? → Dart `http` пакет требует явной работы с `StreamedResponse` для streaming.

**Решение (основное)**  
Реализовать streaming снизу вверх:

1. `OpenAiCompatibleLlmHandler` → добавить `executeStream()` через `http.Client.send()` + `StreamedResponse`
2. `LlmAgentExecutor` → `executeStream()` возвращает `Stream<SubjectOutputChunk>`
3. `SubjectSession.sendStream()` → делегирует к executor
4. REST API `/sessions/{id}/events` → уже есть SSE endpoint, подключить к реальному stream

Ключевое: streaming и non-streaming — разные code paths. Не нужно переписывать `send()`.

**Impact Analysis**
- `aq_subject_runtime`: новый метод в LlmAgentExecutor
- `aq_schema`: `SubjectOutputChunk` модель (возможно уже есть)
- REST API: подключить SSE к реальному stream

**Приоритет:** HIGH — после P-01, P-02, P-03.


---

### P-05 — RunContext владеет живыми ресурсами без явного ownership

**Описание**  
`RunContext` содержит `IWritableFsContext`, `INetContext`, `IProcContext` — живые объекты с ресурсами. Нет явного владельца, нет гарантии закрытия.

**Тип:** Архитектурная

**Root Cause**  
`RunContext` спроектирован как value object (передаётся по значению, immutable), но содержит mutable ресурсы. Это противоречие не было замечено при проектировании.

Почему это произошло:
1. Почему RunContext содержит живые объекты? → Нужно передать контекст выполнения в tool handlers.
2. Почему не через отдельный механизм? → Проще добавить в существующий RunContext.
3. Почему это проблема? → Value object не имеет lifecycle, ресурсы не закрываются явно.

**Решение (основное)**  
Разделить RunContext на два объекта:

```dart
// Неизменяемые метаданные — value object
final class RunContext {
  final String runId;
  final String sandboxId;
  final String sessionId;
  final SandboxPolicy? policy;
  // Без живых ресурсов
}

// Живые ресурсы — управляемый lifecycle
final class SandboxResources implements Disposable {
  final IWritableFsContext? fsWrite;
  final IReadableFsContext? fsRead;
  final INetContext? net;
  final IProcContext? proc;

  Future<void> dispose() async { /* закрыть все ресурсы */ }
}
```

`ISandboxHandle.createContext()` возвращает `(RunContext, SandboxResources)`. `ISandboxHandle.dispose()` вызывает `resources.dispose()`.

**Impact Analysis**  
Затрагивает `aq_schema`, `aq_sandbox`, `aq_tool_runtime`, `aq_subject_runtime`. Это breaking change интерфейсов — требует координации.

**Приоритет:** HIGH — но после P-01/P-02. Можно делать параллельно с P-04.

---

### P-06 — SubjectToolExecutor создаёт новый контейнер на каждый tool call

**Описание**  
Агент A вызывает агент B как tool → `SubjectToolExecutor` создаёт новую сессию B → новый sandbox → новый Docker контейнер. 10 tool calls = 10 контейнеров.

**Тип:** Архитектурная

**Root Cause**  
`SubjectToolExecutor` реализует паттерн "stateless tool" — каждый вызов независим. Это правильно для простых инструментов, но неправильно для субъектов которые имеют состояние и дорогой startup.

Почему это произошло:
1. Почему новая сессия на каждый вызов? → `SubjectToolExecutor` вызывает `registry.createSession()` в `execute()`.
2. Почему не переиспользует сессию? → Нет механизма session reuse для Subject-as-Tool.
3. Почему нет механизма? → Subject-as-Tool был реализован как расширение tool pattern, не как отдельный lifecycle.

**Решение (основное)**  
Ввести `SubjectSessionPool` — пул сессий субъекта, аналогичный WarmPool для контейнеров.

```dart
// В SubjectToolExecutor: получить сессию из пула, вернуть после вызова
final session = await _sessionPool.acquire(subjectId);
try {
  return await session.send(input);
} finally {
  await _sessionPool.release(session);
}
```

`SubjectSessionPool` создаётся при первом вызове субъекта как tool, уничтожается при dispose родительской сессии.

**Альтернатива**  
Stateless субъекты (без Docker) — создавать сессию каждый раз, но только для `llm_agent` kind (дешёвый старт). Для `git_repo`/`docker_image` — обязательно пул.

**Impact Analysis**  
`aq_tool_runtime`: изменить `SubjectToolExecutor`. `aq_subject_registry`: добавить `SubjectSessionPool`. Нет изменений в `aq_schema`.

**Приоритет:** HIGH — критично для production использования Subject-as-Tool.

---

### P-07 — Tool output без size contract

**Описание**  
`ToolOutput.data` не имеет ограничения на размер. Агент получает 50KB JSON и передаёт целиком в LLM → timeout или ошибка.

**Тип:** Кодовая

**Root Cause**  
`ToolContract` описывает input schema, но не output constraints. Нет контракта на максимальный размер ответа.

Почему это произошло:
1. Почему нет ограничения? → `ToolContract` не содержит `maxOutputBytes`.
2. Почему не содержит? → Output constraints не были включены в дизайн контракта.
3. Почему не включены? → Фокус был на input validation, output считался "что вернёт — то вернёт".

**Решение (основное)**  
Добавить `maxOutputBytes` в `ToolContract` (default: 8KB). `IToolRuntimeExecutor` применяет truncation перед возвратом.

```dart
// В ToolContract:
final int maxOutputBytes; // default 8192

// В ToolRuntime.execute():
if (output.data != null) {
  final json = jsonEncode(output.data);
  if (json.length > contract.maxOutputBytes) {
    return ToolOutput(
      success: output.success,
      data: {'_truncated': true, '_preview': json.substring(0, contract.maxOutputBytes)},
    );
  }
}
```

**Impact Analysis**  
`aq_schema`: добавить поле в `ToolContract`. `aq_tool_runtime`: добавить truncation в executor. Breaking change для существующих `ToolContract` — нужен default value.

**Приоритет:** HIGH — подтверждён реальным багом в тестировании.

---

### P-08 — GitRepoProvisioner — нет lock при параллельном clone

**Описание**  
Два параллельных вызова `provision()` с одним `cacheKey` → два `git clone` в одну директорию → corruption файловой системы.

**Тип:** Кодовая

**Root Cause**  
`GitRepoProvisioner._checkCache()` и `_cloneOrPull()` — не атомарная операция. Между check и clone другой поток может начать тот же clone.

Почему это произошло:
1. Почему нет lock? → Не был предусмотрен concurrent access.
2. Почему не предусмотрен? → Provisioner написан для single-caller сценария.
3. Почему single-caller? → WarmPool вызывает provision последовательно в `_refill()`.
4. Почему это проблема? → При горизонтальном масштабировании или прямых вызовах — concurrent access реален.

**Решение (основное)**  
`Map<String, Completer<ProvisionResult>>` как per-key lock:

```dart
final _locks = <String, Future<ProvisionResult>>{};

Future<ProvisionResult> provision({required String? cacheKey, ...}) async {
  final key = cacheKey ?? _urlToDir(url);
  if (_locks.containsKey(key)) return _locks[key]!; // ждём первый
  final completer = Completer<ProvisionResult>();
  _locks[key] = completer.future;
  try {
    final result = await _doProvision(...);
    completer.complete(result);
    return result;
  } catch (e) {
    completer.completeError(e);
    rethrow;
  } finally {
    _locks.remove(key);
  }
}
```

**Impact Analysis**  
Только `aq_sandbox/lib/src/provisioners/git_repo_provisioner.dart`. Нет изменений в интерфейсах.

**Как предотвратить в будущем**  
Правило: любой метод который пишет в файловую систему по ключу — обязан иметь per-key lock.

**Приоритет:** HIGH — критичный баг, 2 часа работы.

---

### P-09 — docker CLI через Process.run

**Описание**  
`DockerSandboxHandle` вызывает `docker run`, `docker exec`, `docker rm` через `Process.run('docker', args)`. Нет structured errors, нет connection pooling, потенциальный shell injection.

**Тип:** Эксплуатационная

**Root Cause**  
Docker CLI — самый быстрый способ начать работать с Docker. Но это не production подход: зависимость от PATH, нет типизированных ошибок, каждый вызов — новый процесс.

**Решение (основное)**  
Использовать Docker Engine HTTP API через Unix socket `/var/run/docker.sock`.

```dart
// Dart HttpClient поддерживает Unix sockets:
final client = HttpClient()
  ..connectionFactory = (uri, proxyHost, proxyPort) =>
      Socket.startConnect(InternetAddress('/var/run/docker.sock', type: InternetAddressType.unix), 0);
```

Создать `DockerClient` в `aq_sandbox` — тонкий HTTP клиент к Docker API. Все методы `DockerSandboxHandle` используют его вместо `Process.run`.

**Альтернатива**  
Оставить CLI но добавить structured error parsing + проверку exit codes. Это TECH DEBT — допустимо временно.

**Impact Analysis**  
Только `aq_sandbox`. Интерфейс `ISandboxHandle` не меняется.

**Приоритет:** MEDIUM — не блокирует функциональность, но критично для production надёжности.

---

### P-10 — SubjectKind как enum — хрупкость при расширении

**Описание**  
`SubjectKind` — enum в `aq_schema`. Добавить новый kind = изменить enum + добавить case в switch в `SubjectSession` + добавить executor. Если забыл case — runtime exception.

**Тип:** Архитектурная

**Root Cause**  
Enum выбран для типобезопасности, но закрывает систему для расширения. Нарушает Open/Closed Principle.

Почему это произошло:
1. Почему enum? → Sealed class или enum — стандартный Dart паттерн для закрытых иерархий.
2. Почему закрытая иерархия? → Все kinds известны заранее при проектировании.
3. Почему это проблема? → Marketplace требует добавления новых kinds без изменения aq_schema.

**Решение (основное)**  
Заменить enum на extensible registry:

```dart
// aq_schema: базовые kinds остаются как константы
abstract final class SubjectKinds {
  static const String llmAgent = 'llm_agent';
  static const String gitRepo  = 'git_repo';
  // ...
}

// SubjectKind становится value object
final class SubjectKind {
  final String value;
  const SubjectKind(this.value);
}

// SubjectSession использует registry вместо switch:
abstract interface class ISubjectExecutorRegistry {
  ISubjectExecutor? findExecutor(SubjectKind kind);
  void register(SubjectKind kind, ISubjectExecutor executor);
}
```

Новый kind = зарегистрировать executor в точке сборки. Не нужно менять `aq_schema`.

**Impact Analysis**  
Breaking change: `SubjectKind` меняет тип. Затрагивает `aq_schema`, `aq_subject_runtime`, `aq_subject_registry`, все примеры. Это большое изменение — делать отдельной фазой.

**Приоритет:** MEDIUM — не блокирует текущую функциональность, но блокирует Marketplace.


---

### P-11 — Нет integration тестов

**Описание**  
Нет ни одного теста который проверяет полный flow: register → provision → createSession → send → dispose. Баги на стыке компонентов обнаруживаются только при ручном запуске примеров.

**Тип:** Процессная

**Root Cause**  
Unit тесты писались для отдельных компонентов. Integration тесты требуют инициализации всего стека — это сложнее из-за статических синглтонов (P-01). Сложность отложила написание.

**Решение (основное)**  
Создать `aq_integration_test` пакет (или директорию в `aq_tools_example_app/test/`). Один тест = один полный сценарий с mock LLM handler.

```dart
// test/integration/full_flow_test.dart
test('register → session → send → dispose', () async {
  await AQPlatformContext(
    sandboxProvider: SandboxProvider('test_playground'),
    // ...
  ).run(() async {
    final registry = SubjectRegistryClient();
    final record = await registry.register(testDescriptor);
    final session = await registry.createSession(record.id, SessionConfig());
    final result = await session.send(SubjectInput(data: {'msg': 'hello'}));
    expect(result.success, isTrue);
    await session.dispose();
  });
});
```

**Как предотвратить в будущем**  
Definition of Done: "Каждая новая фича имеет integration тест. PR без integration теста не мержится."

**Приоритет:** MEDIUM — реализовать после P-01 (нужен AQPlatformContext для изоляции тестов).

---

### P-12 — LocalFS sandbox escape через ProcContext

**Описание**  
`SimpleProcContext` запускает процессы с `workingDirectory`. Процесс может сделать `cd /` и работать вне sandbox. Нет OS-level isolation для LocalFS runtime.

**Тип:** Архитектурная

**Root Cause**  
LocalFS sandbox — это "honour system": capability matching на уровне Dart кода, но нет принудительного ограничения на уровне OS. Процесс запущенный через `ProcContext` не ограничен chroot или namespace.

**Решение (основное)**  
Разделить runtime по уровню изоляции явно:

```dart
enum SandboxIsolationLevel {
  none,        // in-memory, нет FS
  softFs,      // LocalFS, capability matching (текущий LocalFS)
  hardFs,      // chroot или Docker volume mount
  container,   // Docker (полная изоляция)
}
```

`ProcSpawnCap` разрешать только для `container` isolation level. Для `softFs` — `ProcSpawnCap` запрещён или выполняется в chroot.

**Временное решение (TECH DEBT)**  
Документировать явно: "LocalFS runtime не обеспечивает OS-level isolation. Используйте Docker runtime для untrusted code." Добавить warning в `SandboxProvider.create()` если `ProcSpawnCap` запрошен с `localFs` runtime.

**Приоритет:** MEDIUM — критично для security, но требует OS-level работы. Временное решение — документация + warning.

---

### P-13 — LlmAgentExecutor жёстко привязан к OpenAI формату

**Описание**  
`LlmAgentExecutor` парсит `tool_calls` в OpenAI формате. Anthropic, Gemini native, Cohere — разные форматы. Нет адаптерного слоя.

**Тип:** Архитектурная

**Root Cause**  
OpenAI-compatible API выбран как стандарт (через omniroute). Но "compatible" не означает "идентичный" — разные провайдеры имеют нюансы в tool_calls формате.

**Решение (основное)**  
Ввести `ILlmResponseAdapter` — нормализатор ответов LLM:

```dart
abstract interface class ILlmResponseAdapter {
  LlmNormalizedResponse normalize(Map<String, dynamic> rawResponse);
}

final class OpenAiResponseAdapter implements ILlmResponseAdapter { ... }
final class AnthropicResponseAdapter implements ILlmResponseAdapter { ... }
```

`LlmAgentSource` указывает адаптер. `LlmAgentExecutor` использует адаптер вместо прямого парсинга.

**Impact Analysis**  
`aq_subject_runtime`: рефакторинг `LlmAgentExecutor`. `aq_schema`: новый интерфейс. Нет breaking changes для клиентов.

**Приоритет:** MEDIUM — актуально при добавлении новых LLM провайдеров.

---

### P-14 — Нет health check и lifecycle для субъектов

**Описание**  
`provision()` клонирует репо и считает субъект готовым. Нет проверки что entrypoint работает. Нет restart policy при падении.

**Тип:** Продуктовая

**Root Cause**  
Subject lifecycle спроектирован как: register → provision → createSession. Нет состояния "healthy/unhealthy". Нет мониторинга после provision.

**Решение (основное)**  
Добавить `SubjectHealthStatus` и health check в `IAQSubjectRegistry`:

```dart
enum SubjectHealthStatus { unknown, healthy, unhealthy, provisioning }

// В IAQSubjectRegistry:
Future<SubjectHealthStatus> checkHealth(String subjectId);
```

Для `git_repo`: health check = запустить entrypoint с `--health-check` флагом и проверить exit code 0.  
Для `llm_agent`: health check = тестовый вызов LLM API.

**Приоритет:** MEDIUM — важно для production, но не блокирует базовую функциональность.

---

### P-15 — Нет quota и rate limiting

**Описание**  
Один namespace может создать бесконечное количество сессий, каждая создаёт Docker контейнер. Нет защиты от resource exhaustion.

**Тип:** Эксплуатационная

**Root Cause**  
`createSession()` не проверяет лимиты. `SandboxResourceBudget` объявлен в схеме но не enforced на уровне registry.

**Решение (основное)**  
`IQuotaService` порт в `aq_schema`:

```dart
abstract interface class IQuotaService {
  Future<void> checkAndConsume(String namespace, QuotaResource resource);
  Future<QuotaStatus> getStatus(String namespace);
}
```

`SubjectRegistryClient.createSession()` вызывает `IQuotaService.instance.checkAndConsume()` перед созданием sandbox.

**Временное решение (TECH DEBT)**  
Добавить `maxConcurrentSessions` в `SessionConfig` на уровне namespace. Хранить счётчик в памяти. Это не масштабируется горизонтально, но защищает от очевидного abuse.

**Приоритет:** LOW — важно для multi-tenant, не критично для single-tenant.

---

## 3. План внедрения

### Этап 1 — Фундамент (1-2 недели)

**Зависимости:** P-08 не зависит ни от чего → делать первым.

```
День 1:   P-08 — Mutex в GitRepoProvisioner (2 часа)
День 1:   P-07 — Tool output size contract (1 день)
День 2-5: P-02 — Persistence: ISubjectRepository + IToolRepository через vault
День 5-6: P-03 — Session registry (orphaned session cleanup)
```

### Этап 2 — Надёжность (2-3 недели)

```
Неделя 2: P-04 — sendStream реализация
Неделя 2: P-06 — SubjectSessionPool для Subject-as-Tool
Неделя 3: P-05 — RunContext / SandboxResources разделение
Неделя 3: P-11 — Integration тесты (после P-01 context)
```

### Этап 3 — Архитектура (3-4 недели)

```
Неделя 4:   P-01 — AQPlatformContext (zone-local DI)
Неделя 4-5: P-09 — Docker HTTP API вместо CLI
Неделя 5:   P-13 — LLM response adapter
```

### Этап 4 — Расширяемость (отдельная фаза)

```
P-10 — SubjectKind extensible registry (breaking change, отдельный milestone)
P-12 — LocalFS isolation levels
P-14 — Health checks
P-15 — Quota service
```

### Зависимости между задачами

```
P-08 → независим, делать первым
P-07 → независим
P-02 → разблокирует P-03, P-11
P-01 → разблокирует P-11 (нормальные тесты)
P-05 → зависит от P-01 (breaking change требует context)
P-10 → зависит от P-01 (extensible registry требует context)
```

---

## 4. Изменения в процессах

### Code Review

- Новый чеклист: "Есть ли persistence для нового state?" — обязательный вопрос при ревью любого Registry компонента.
- "Есть ли per-key lock для операций с файловой системой?"
- "Есть ли integration тест для нового flow?"

### Definition of Done

Добавить к существующим правилам:
1. Новый Registry компонент → обязательна persistence реализация
2. Новый flow → обязателен integration тест
3. Новый tool handler → обязателен `maxOutputBytes` в контракте
4. `ProcSpawnCap` → только с Docker runtime, документировать явно

### CI/CD

- Integration тесты запускаются в CI с mock LLM handler
- Статический анализ: запрет на `Process.run('docker', ...)` вне `DockerClient` класса (custom lint rule)

---

## 5. Список технического долга

| ID | Описание | Условие удаления |
|---|---|---|
| TD-01 | In-memory Subject/Tool Registry | После реализации P-02 |
| TD-02 | Session state в памяти | После реализации P-03 |
| TD-03 | docker CLI через Process.run | После реализации P-09 |
| TD-04 | LocalFS без OS isolation | После реализации P-12 |
| TD-05 | sendStream UnimplementedError | После реализации P-04 |
| TD-06 | SubjectKind как enum | После реализации P-10 |
| TD-07 | Нет quota service | После реализации P-15 |
| TD-08 | Статические синглтоны без scope | После реализации P-01 |

Каждый TD помечен в коде комментарием `// TECH_DEBT(TD-XX): описание`.
