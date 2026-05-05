# POST-AUDIT RESOLUTION PLAN — AQ Platform

> **Основание:** AUDIT_REPORT.md, 2026-05-02  
> **Принцип:** одна проблема = одна корневая причина = одно чёткое решение  
> **Правило:** никаких костылей, только системные изменения

---

## 1. Обзор проблем

| ID | Название | Тип | Приоритет |
|---|---|---|---|
| S-01 | Capability negotiation не проверяет path patterns | Security | CRITICAL |
| S-02 | ToolRuntime hardcodes `SandboxPolicy.development()` | Security | CRITICAL |
| S-03 | Subject-as-Tool разрывает chain-of-trust | Security | CRITICAL |
| S-04 | API key absent = silent empty string | Security | CRITICAL |
| S-05 | LocalFsContext не разграничивает Read/Write | Security | HIGH |
| S-06 | SandboxResourceBudget не enforced | Security | HIGH |
| A-01 | Static singleton pattern без scope | Архитектурная | HIGH |
| A-02 | Sandbox per tool call (не per session) | Архитектурная | HIGH |
| A-03 | ToolRuntime нарушает SRP | Архитектурная | MEDIUM |
| A-04 | IAQToolRegistry (full) — dead code | Архитектурная | MEDIUM |
| C-01 | SubjectToolExecutor.execute() — UnimplementedError | Кодовая | CRITICAL |
| C-02 | ToolContract.fromJson — неполная десериализация | Кодовая | HIGH |
| C-03 | Дублирование LlmToolKeys | Кодовая | MEDIUM |
| C-04 | SubjectSession.sendStream — UnimplementedError | Кодовая | MEDIUM |
| C-05 | LlmAgentExecutor — рекурсия вместо итерации | Кодовая | MEDIUM |
| C-06 | agentWorkDir — публичное изменяемое поле | Кодовая | MEDIUM |
| P-01 | Нет персистентности | Эксплуатационная | HIGH |
| P-02 | Нет structured logging | Эксплуатационная | HIGH |
| P-03 | SandboxProvider memory leak | Эксплуатационная | MEDIUM |
| P-04 | StdioMcpTransport deadlock при crash процесса | Эксплуатационная | HIGH |
| T-01 | Ноль тестов для нового слоя Tool/Subject/Sandbox | Процессная | HIGH |
| T-02 | Bootstrap без единой точки сборки | Процессная | MEDIUM |

---

## 2. Детальный разбор

---

### S-01 — Capability negotiation не проверяет path patterns

**Описание**  
`BaseSandboxHandle._negotiate()` выдаёт capability если совпадает только тип (`FsWriteCap`), игнорируя `pathPattern`. Tool с `FsWriteCap('/etc/**')` получает разрешение от политики с `FsWriteCap('/tmp/**')`.

**Тип:** Security

**Root Cause**  
Метод `_negotiate` сравнивает capability через `is FsReadCap` (тип) вместо semantic match. Разработчик реализовал "есть ли хоть один" вместо "совместим ли конкретный запрос с конкретным разрешением".

**Почему это произошло**  
Semantics capability matching (glob patterns) сложнее простой type-check. Без тестов ошибка не обнаружена. Архитектурный план описал модель ("path patterns"), но не специфицировал алгоритм matching.

**Решение (основное)**  
Ввести интерфейс `CapabilityMatcher` в `aq_schema` с методом `bool allows(ToolCapability requested, ToolCapability granted)`. Реализовать glob-matching для path patterns.

```dart
// aq_schema/lib/sandbox/capability_matcher.dart

abstract interface class CapabilityMatcher {
  bool allows(ToolCapability requested, ToolCapability granted);
}

final class DefaultCapabilityMatcher implements CapabilityMatcher {
  const DefaultCapabilityMatcher();

  @override
  bool allows(ToolCapability requested, ToolCapability granted) {
    return switch ((requested, granted)) {
      (FsReadCap r, FsReadCap g)   => _globMatch(r.pathPattern, g.pathPattern),
      (FsWriteCap r, FsWriteCap g) => _globMatch(r.pathPattern, g.pathPattern),
      (NetOutCap r, NetOutCap g)   => _hostMatch(r.hostPattern, g.hostPattern),
      (ProcSpawnCap r, ProcSpawnCap g) => _binaryAllowed(r, g),
      _                            => false,
    };
  }

  bool _globMatch(String requested, String granted) {
    if (granted == '**' || granted == '*') return true;
    // Использовать пакет `glob` для полноценного glob-matching
    return Glob(granted).matches(requested);
  }

  bool _hostMatch(String requested, String granted) {
    if (granted == '*') return true;
    if (granted.startsWith('*.')) {
      final suffix = granted.substring(1); // '.example.com'
      return requested.endsWith(suffix) || requested == suffix.substring(1);
    }
    return requested == granted;
  }

  bool _binaryAllowed(ProcSpawnCap requested, ProcSpawnCap granted) {
    return requested.allowedBinaries.every(
      (b) => granted.allowedBinaries.contains(b),
    );
  }
}
```

`BaseSandboxHandle._negotiate()` заменить на:
```dart
_GrantedCaps _negotiate(List<ToolCapability> requested, SandboxPolicy policy) {
  final matcher = const DefaultCapabilityMatcher();
  bool isGranted(ToolCapability req) =>
      policy.allowedCaps.any((g) => matcher.allows(req, g));

  final hasRead  = requested.whereType<FsReadCap>().any(isGranted);
  final hasWrite = requested.whereType<FsWriteCap>().any(isGranted);
  final hasNet   = requested.whereType<NetOutCap>().any(isGranted);
  final hasProc  = requested.whereType<ProcSpawnCap>().any(isGranted);

  return _GrantedCaps(hasRead || hasWrite, hasNet, hasProc);
}
```

**Impact Analysis**  
Затронуты: `BaseSandboxHandle`, все тесты capability negotiation (которые нужно написать). Поведение существующих агентов с `SandboxPolicy.development()` не изменится (`**` matches all).

**Риски решения**  
Glob matching требует зависимости `glob` в `aq_schema`. Альтернатива — написать minimal glob только для `**` и prefix `*.`.

**Как предотвратить в будущем**  
Property-based тесты: `∀ FsWriteCap(path) ∉ policy → capability NOT granted`. Добавить в CI.

**Приоритет:** CRITICAL

---

### S-02 — ToolRuntime hardcodes `SandboxPolicy.development()`

**Описание**  
В `ToolRuntime.execute()` каждый tool запускается в новом sandbox с `SandboxPolicy.development()` — полные права. Политика сессии агента полностью игнорируется при выполнении tools.

**Тип:** Security + Архитектурная

**Root Cause**  
Архитектурное решение "sandbox per tool call" потребовало создавать sandbox прямо в `execute()`. Политику взять неоткуда — `ToolContract` не содержит `SandboxPolicy`, `RunContext` (если бы передавался) — содержит.

**Почему это произошло**  
`IToolHandler.execute(ToolInput, RunContext)` передаёт `RunContext` в handler, но `ToolRuntime` создаёт новый контекст вместо передачи существующего. Путаница между "контекст для tool" и "контекст сессии".

**Решение (основное)**  
Устранить "sandbox per tool call". Tools должны выполняться в sandbox сессии агента. Передавать `RunContext` сессии через `execute()`.

**Изменение в `ToolRuntime`:**
```dart
// БЫЛО:
Future<ToolOutput> execute(ToolContract contract, ToolInput input) async {
  // создаёт новый sandbox каждый раз
  final toolSandbox = await _sandboxProvider.create(SandboxSpec(...));
  ...
}

// СТАЛО:
Future<ToolOutput> execute(
  ToolContract contract,
  ToolInput input,
  RunContext sessionContext,  // ← контекст сессии агента
) async {
  final handler = _handlers[contract.ref.name];
  if (handler == null) { ... }

  Future<ToolOutput> doExecute() => handler.execute(input, sessionContext);

  final circuit = _circuits[contract.ref.name];
  return circuit != null ? await circuit.call(doExecute) : await doExecute();
}
```

`IToolRuntimeExecutor` обновить соответственно. `RestrictedToolExecutor.execute()` получает `RunContext` из `SubjectSession` (который уже хранит `_context`).

**Альтернатива (если sandbox per tool обязателен по дизайну)**  
Передавать `SandboxPolicy` из родительского `RunContext` при создании tool sandbox:
```dart
final toolSandbox = await _sandboxProvider.create(
  SandboxSpec(
    runtime: spec.runtime,
    policy: sessionContext.policy,  // ← из родителя
  ),
);
```
Это хуже первого варианта, но лучше текущего hardcode.

**Impact Analysis**  
Изменяется сигнатура `IToolRuntimeExecutor.execute()` — breaking change для всех реализаций. `RestrictedToolExecutor` и `SubjectToolExecutor` нужно обновить. Все примеры — обновить.

**Приоритет:** CRITICAL

---

### S-03 — Subject-as-Tool разрывает chain-of-trust

**Описание**  
`_BoundSubjectToolExecutor` создаёт вложенный Subject с `const SessionConfig()` (пустая политика → `SandboxPolicy.development()`), игнорируя политику вызывающего Subject.

**Тип:** Security

**Root Cause**  
`IToolHandler.execute(ToolInput, RunContext)` получает `RunContext` родителя, но `_BoundSubjectToolExecutor` не использует его policy при `createSession()`. `SessionConfig` не принимает `RunContext`.

**Решение (основное)**  
`_BoundSubjectToolExecutor.execute()` должен извлекать политику из родительского контекста. Для этого `RunContext` должен содержать ссылку на `SandboxPolicy`:

```dart
// RunContext — добавить поле:
final SandboxPolicy policy;

// _BoundSubjectToolExecutor:
@override
Future<ToolOutput> execute(ToolInput input, RunContext context) async {
  final session = await IAQSubjectRegistry.instance.createSession(
    _subjectId,
    SessionConfig(
      sandboxPolicy: context.policy,  // ← наследуем политику родителя
    ),
  );
  ...
}
```

**Impact Analysis**  
`RunContext` в `aq_schema` — breaking change для всего кода, использующего `RunContext`. Все `createContext()` вызовы должны передавать `policy`. `BaseSandboxHandle.createContext()` получает `policy` как параметр — уже! Нужно только сохранить в `RunContext`.

**Как предотвратить в будущем**  
Правило code review: любое `createSession()` с `const SessionConfig()` — red flag. Добавить lint rule или статический анализатор.

**Приоритет:** CRITICAL

---

### S-04 — API key absent = silent empty string

**Описание**  
`final apiKey = Platform.environment[source.apiKeyRef] ?? ''` — при отсутствии env-переменной используется пустая строка, LLM вызов продолжается.

**Тип:** Security + Кодовая

**Root Cause**  
`??` оператор для "удобного дефолта" применён к security-sensitive полю. Отсутствие API ключа — это ошибка конфигурации, не "пустое значение по умолчанию".

**Решение:**
```dart
final apiKey = Platform.environment[source.apiKeyRef];
if (apiKey == null || apiKey.isEmpty) {
  return SubjectOutput(
    success: false,
    data: {
      LlmAgentKeys.error:
          'API key not found: env variable "${source.apiKeyRef}" is not set.',
    },
  );
}
```

**Приоритет:** CRITICAL

---

### S-05 — LocalFsContext не разграничивает Read/Write

**Описание**  
`LocalFsContext` предоставляет методы `read()` и `write()` независимо от того, какие capabilities были выданы. Sandbox может выдать только `FsReadCap`, но tool всё равно сможет писать через `context.fs?.write()`.

**Тип:** Security

**Root Cause**  
`IFsContext` определяет единый интерфейс с обоими методами. Нет разделения на `IReadableFsContext` и `IWritableFsContext`.

**Решение (основное)**  
Разделить интерфейс:
```dart
// aq_schema:
abstract interface class IReadableFsContext {
  Future<String> read(String relativePath);
  Future<List<String>> list({String? subDir});
  Future<bool> exists(String relativePath);
}

abstract interface class IWritableFsContext implements IReadableFsContext {
  Future<void> write(String relativePath, String content);
  Future<void> writeBytes(String relativePath, List<int> bytes);
  Future<void> delete(String relativePath);
}
```

`RunContext`:
```dart
final IReadableFsContext? fsRead;    // FsReadCap
final IWritableFsContext? fsWrite;   // FsWriteCap (extends IReadableFsContext)
```

`BaseSandboxHandle._negotiate()` выдаёт соответствующий тип:
```dart
final hasRead  = requested.whereType<FsReadCap>().any(isGranted);
final hasWrite = requested.whereType<FsWriteCap>().any(isGranted);
// ...
fsRead:  (hasRead || hasWrite) ? LocalReadableFsContext(workDir) : null,
fsWrite: hasWrite ? LocalWritableFsContext(workDir) : null,
```

**Приоритет:** HIGH

---

### S-06 — SandboxResourceBudget не enforced

**Описание**  
`SandboxResourceBudget` объявляет лимиты (maxMemoryMb, maxCpuPercent, maxExecutionTime, maxDiskMb), но ни один из них не применяется в `LocalFsSandboxHandle` или `InMemorySandboxHandle`.

**Тип:** Security + Эксплуатационная

**Root Cause**  
`SandboxResourceBudget` создан как модель данных без механизма enforcement. Реализация sandbox игнорирует budget из `SandboxSpec`.

**Решение (основное)**  
Реализовать минимальный enforcement для LocalFs:
- `maxExecutionTime` — через `Future.timeout()` в `BaseSandboxHandle.createContext()` (оборачивать выполнение).
- `maxDiskMb` — периодическая проверка размера workDir (через `du` или `Directory.list`).
- `maxMemoryMb`, `maxCpuPercent` — требуют OS-level isolation (Docker/cgroups). Для LocalFs — задокументировать как "not enforced, requires Docker runtime".

**Tech Debt:** Full enforcement для CPU/RAM требует Docker runtime (Фаза 5 плана). Зафиксировать как `// TECH_DEBT(phase-5): maxMemoryMb and maxCpuPercent enforced only in DockerRuntime`.

**Приоритет:** HIGH

---

### A-01 — Static singleton pattern без scope

**Описание**  
Все порты (`ISandboxProvider`, `IAQToolRegistry`, etc.) используют статические `_instance` переменные. Это делает тесты зависимыми друг от друга (если не вызывать `reset()`) и исключает multiple instances в одном isolate.

**Тип:** Архитектурная

**Root Cause**  
Service Locator выбран вместо Constructor DI как "простой" подход. Архитектурный план упоминал `AQPlatform.init()`, но не был реализован как полноценный DI-контейнер.

**Решение (основное)**  
Ввести `AQPlatform` как явный DI-контейнер (не глобальный, а передаваемый):

```dart
// aq_schema/lib/app/aq_platform.dart

final class AQPlatform {
  final ISandboxProvider sandbox;
  final IAQToolRegistrySimple toolRegistry;
  final IToolRuntimeExecutor toolRuntime;
  final IToolHandlerRegistry toolHandlerRegistry;
  final IToolExecutorFactory toolExecutorFactory;
  final ISubjectSessionFactory sessionFactory;
  final IAQSubjectRegistry subjectRegistry;

  const AQPlatform({
    required this.sandbox,
    required this.toolRegistry,
    required this.toolRuntime,
    required this.toolHandlerRegistry,
    required this.toolExecutorFactory,
    required this.sessionFactory,
    required this.subjectRegistry,
  });

  // Опциональный global instance для simple apps:
  static AQPlatform? _global;
  static AQPlatform get global {
    assert(_global != null, 'AQPlatform.global not initialized');
    return _global!;
  }
  static void setGlobal(AQPlatform platform) => _global = platform;
  static void resetGlobal() => _global = null;
}
```

Сервисы, требующие платформу, получают её через конструктор, а не через `Interface.instance`. В тестах создаётся отдельный `AQPlatform` на каждый тест.

**Переходный период (Tech Debt):** Текущие `Interface.initialize()` / `Interface.instance` оставить как proxy к `AQPlatform.global`. Удалить в рамках Фазы 7 (REST API).

**Impact Analysis**  
Большой breaking change. Все `initialize()` вызовы заменяются конструктором `AQPlatform`. Все `Interface.instance` — заменяются на `platform.field`. Затронуты все пакеты.

**Приоритет:** HIGH (начать с тестового scope, production migration — Фаза 7)

---

### A-02 — Sandbox per tool call

**Описание**  
`ToolRuntime.execute()` создаёт новый sandbox для каждого tool call. Это приводит к ~10–20 мс overhead на каждый вызов плюс засорение файловой системы.

**Тип:** Архитектурная + Performance

**Root Cause**  
Дизайн-решение принято неявно: `ToolRuntime` имеет `_sandboxProvider` как зависимость и использует его внутри `execute()`. Не было явного обсуждения "где sandbox lifecycle?"

**Решение**  
Как описано в S-02: tools выполняются в sandbox сессии агента. `ToolRuntime.execute()` получает `RunContext` из сессии. `ISandboxProvider` убирается из `ToolRuntime` — он больше не нужен для tool execution.

`ToolRuntime` оставляет `_sandboxProvider` только для `SubjectToolExecutor` (вложенный Subject создаёт свой sandbox). Но и там — используется policy из родительского контекста.

**Приоритет:** HIGH (вместе с S-02)

---

### A-03 — ToolRuntime нарушает SRP

**Описание**  
`ToolRuntime implements IToolRuntimeExecutor, IToolHandlerRegistry` — два несвязанных контракта в одном классе.

**Тип:** Архитектурная

**Root Cause**  
Удобство — один класс вместо двух. Нет enforcement SRP в code review.

**Решение**  
Разделить на два класса:
```dart
// Регистрация handlers — отдельный класс:
final class ToolHandlerRegistry implements IToolHandlerRegistry {
  final Map<String, IToolHandler> _handlers = {};
  void registerHandler(String toolName, IToolHandler handler) { ... }
  Future<ToolOutput> execute(ToolContract contract, ToolInput input) { ... }
}

// Выполнение с circuit breaker — делегирует в registry:
final class ToolRuntimeExecutor implements IToolRuntimeExecutor {
  final IToolHandlerRegistry _registry;
  final Map<String, CircuitBreaker> _circuits = {};
  ToolRuntimeExecutor(this._registry);
  Future<ToolOutput> execute(ToolContract contract, ToolInput input, RunContext ctx) { ... }
}
```

**Приоритет:** MEDIUM

---

### C-01 — SubjectToolExecutor.execute() — UnimplementedError

**Описание**  
`SubjectToolExecutor` реализует `IToolHandler`, но его `execute()` бросает `UnimplementedError`. Это нарушение контракта интерфейса.

**Тип:** Кодовая

**Root Cause**  
Попытка создать "направляющий" класс через исключение вместо proper design. Нарушение Liskov Substitution Principle.

**Решение**  
Сделать `SubjectToolExecutor` abstract и убрать из регистрации как конкретный handler:
```dart
// Убрать implements IToolHandler с базового класса.
// Сделать forSubject() единственным публичным API:
abstract final class SubjectToolExecutor {
  static IToolHandler forSubject(String subjectId) =>
      _BoundSubjectToolExecutor(subjectId);

  // Нет execute() — нет нарушения контракта.
}
```

**Приоритет:** CRITICAL

---

### C-02 — ToolContract.fromJson — неполная десериализация

**Описание**  
`ToolContract.fromJson` содержит `//TODO add all` — не десериализует `outputSchema`, `requiredCaps`, `optionalCaps`, `deprecatedSince`, `replacedBy`.

**Тип:** Кодовая

**Root Cause**  
Частичная реализация попала в кодовую базу без механизма обнаружения.

**Решение**  
Полная реализация `fromJson`. Пока не реализована — добавить `throw UnimplementedError('ToolContract.fromJson is not fully implemented')` вместо тихого частичного парсинга, чтобы ошибка была явной.

**Как предотвратить:** CI rule — `grep -r "//TODO" lib/` fails build при наличии TODO в production code (warning или error уровень).

**Приоритет:** HIGH

---

### C-05 — LlmAgentExecutor — рекурсия вместо итерации

**Описание**  
`LlmAgentExecutor.execute()` вызывает сам себя рекурсивно с накоплением всего message history. При 10 rounds O(n²) memory, риск stack overflow в edge cases.

**Тип:** Кодовая

**Root Cause**  
Рекурсия — естественный способ представить "агентный цикл" при функциональном мышлении. Но Dart не оптимизирует tail recursion.

**Решение**  
```dart
Future<SubjectOutput> execute(...) async {
  final messages = List<Map<String, dynamic>>.from(
    (input.data[LlmAgentKeys.messages] as List? ?? [])
        .cast<Map<String, dynamic>>(),
  );

  for (var round = 0; round < LlmAgentKeys.maxRounds; round++) {
    final llmOutput = await _callLlm(..., messages);
    if (!llmOutput.success) return SubjectOutput(success: false, ...);

    final toolCalls = llmOutput.data?[LlmToolKeys.toolCalls] as List?;
    if (toolCalls == null || toolCalls.isEmpty) {
      return SubjectOutput(success: true, data: ...);
    }

    // Выполняем tools и добавляем в messages
    messages.add(assistantMsg);
    messages.addAll(toolResults);
  }

  return SubjectOutput(success: false, data: {LlmAgentKeys.error: 'Max rounds exceeded'});
}
```

**Приоритет:** MEDIUM

---

### P-01 — Нет персистентности

**Описание**  
`ToolRegistryClient` и `SubjectRegistryClient` хранят данные только в памяти. Перезапуск = полная потеря всех регистраций.

**Тип:** Эксплуатационная

**Root Cause**  
Намеренное решение для MVP (упомянуто в `SubjectDependencyGraph` комментарии). Но без чёткого срока перехода к persistence это становится постоянным риском.

**Решение (основное)**  
Для aq_schema уже используется Drift (SQLite) в других частях системы. Создать `aq_data` адаптер:
```
aq_tool_registry_sqlite/  — SQLiteToolRegistry implements IAQToolRegistrySimple
aq_subject_registry_sqlite/ — SQLiteSubjectRegistry implements IAQSubjectRegistry
```

**Минимальный быстрый fix (Tech Debt):** JSON-файл persistence через `dart:io`:
```dart
// При register() — сериализовать в файл.
// При старте — загружать из файла если существует.
```

**Пометить как:** `// TECH_DEBT(p-01): in-memory only. Replace with SQLite before phase-5.`

**Приоритет:** HIGH (необходимо до Фазы 5)

---

### P-02 — Нет structured logging

**Описание**  
Production-код содержит `print()` для circuit breaker events и tool execution results. Нет structured logging, нет trace IDs.

**Тип:** Эксплуатационная

**Root Cause**  
`print()` — быстрый способ отладки при разработке. Без code review rule — остаётся в production.

**Решение**  
Добавить зависимость `logging: ^1.2.0` (Dart standard library). Заменить все `print()` на:
```dart
final _log = Logger('ToolRuntime');
_log.fine('Circuit OPEN for "$toolName" after $_failures failures');
_log.info('Tool call: $toolName');
_log.warning('Tool timeout: $toolName after ${timeout}s');
```

Trace context: в `RunContext` добавить `traceId` (UUID), передавать через все слои. Логировать с `traceId` для корреляции Subject → Tool → Subject цепочек.

**Приоритет:** HIGH

---

### P-03 — SandboxProvider memory leak

**Описание**  
`SandboxProvider._sandboxes` добавляет handles, никогда не удаляя disposed entries.

**Тип:** Эксплуатационная

**Root Cause**  
Метод `dispose()` вызывается на `ISandboxHandle`, но не уведомляет `SandboxProvider` о необходимости удалить запись.

**Решение**  
Два подхода:
1. `ISandboxHandle.dispose()` принимает `onDisposed` callback → `SandboxProvider` подписывается.
2. `SandboxProvider.dispose(sandboxId)` — явный метод очистки. `SubjectSession.dispose()` вызывает его.

Вариант 2 проще и не требует изменений интерфейса:
```dart
// SandboxProvider:
Future<void> release(String sandboxId) async {
  _sandboxes.remove(sandboxId);
}
```

**Приоритет:** MEDIUM

---

### P-04 — StdioMcpTransport deadlock при crash процесса

**Описание**  
Если MCP процесс завершается неожиданно, `_pending` completers никогда не получают результат — deadlock.

**Тип:** Эксплуатационная

**Root Cause**  
Нет обработки `_process.exitCode` для отмены pending запросов. `_stdoutSub` получает `done` event когда процесс завершается, но completer не resolve с ошибкой.

**Решение**  
```dart
// В start():
unawaited(_process!.exitCode.then((code) {
  _handleProcessExit(code);
}));

void _handleProcessExit(int exitCode) {
  final error = McpProcessCrashException(exitCode);
  for (final completer in _pending.values) {
    if (!completer.isCompleted) completer.completeError(error);
  }
  _pending.clear();
  _process = null;
}
```

**Приоритет:** HIGH

---

### T-01 — Ноль тестов для нового слоя

**Описание**  
Весь Tool/Subject/Sandbox слой без тестов. Критические компоненты (CircuitBreaker, DependencyGraph, capability negotiation) работают "на честном слове".

**Тип:** Процессная

**Root Cause**  
Разработка шла в режиме "сначала архитектура, потом тесты". Без жёсткого правила "no merge without tests" этот долг накапливается.

**Решение — минимальный обязательный тест-план:**

```
aq_tool_registry/test/
  tool_registry_client_test.dart
    ✓ register and resolve by exact version
    ✓ resolve latest (semver sorted)
    ✓ ToolNotFoundException for unknown tool
    ✓ ToolVersionNotFoundException for unknown version

aq_tool_runtime/test/
  circuit_breaker_test.dart
    ✓ CLOSED → OPEN after N failures
    ✓ OPEN → HALF_OPEN after recovery timeout
    ✓ HALF_OPEN → CLOSED on success
    ✓ HALF_OPEN → OPEN on failure
    ✓ FailFast strategy returns error immediately
    ✓ Fallback strategy returns fallback result
    ✓ manual reset() returns to CLOSED

aq_sandbox/test/
  capability_negotiation_test.dart
    ✓ FsWriteCap('/etc') NOT granted when policy has FsWriteCap('/tmp')
    ✓ FsWriteCap('/tmp/x') granted when policy has FsWriteCap('/tmp/**')
    ✓ NetOutCap('api.x.com') NOT granted when policy has NetOutCap('api.y.com')
    ✓ NetOutCap('any') granted when policy has NetOutCap('*')
  local_fs_context_test.dart
    ✓ path escape attempt throws PathEscapeError
    ✓ read returns file content
    ✓ write creates file

aq_schema/test/subject/
  dependency_graph_test.dart
    ✓ direct cycle A→B, B→A detected
    ✓ transitive cycle A→B→C→A detected
    ✓ max depth 3 enforced
    ✓ base tools (unregistered) count as depth 0
    ✓ re-registration with new deps checks cycles

aq_subject_runtime/test/
  restricted_tool_executor_test.dart
    ✓ allowed tool executes successfully
    ✓ disallowed tool returns notAllowed
    ✓ grantTool allows previously denied tool
    ✓ unknown tool returns notFound
```

**Как предотвратить в будущем**  
CI rule: новый класс в `lib/` без соответствующего файла в `test/` — warning. `dart test --coverage` + coverage gate 70% для критических пакетов.

**Приоритет:** HIGH

---

### T-02 — Bootstrap без единой точки сборки

**Описание**  
Каждый пример по-своему инициализирует синглтоны. Легко пропустить `IAQSubjectRegistry.initialize()` или другой порт.

**Тип:** Процессная

**Root Cause**  
`AQPlatform.init()` описан в архитектурном документе, но не реализован.

**Решение**  
```dart
// aq_schema или новый aq_platform пакет:
final class AQPlatformBuilder {
  late final ISandboxProvider _sandbox;
  late final IAQToolRegistrySimple _toolRegistry;
  // ... другие зависимости

  AQPlatformBuilder withSandbox(ISandboxProvider sandbox) {
    _sandbox = sandbox;
    return this;
  }
  // ... другие методы

  AQPlatform build() {
    final platform = AQPlatform(sandbox: _sandbox, ...);
    // Инициализировать все синглтоны:
    ISandboxProvider.initialize(platform.sandbox);
    IAQToolRegistrySimple.initialize(platform.toolRegistry);
    // ...
    return platform;
  }
}
```

Тогда bootstrap:
```dart
final platform = AQPlatformBuilder()
  .withSandbox(SandboxProvider('playground'))
  .withToolRegistry(ToolRegistryClient())
  // ...
  .build();
```

**Приоритет:** MEDIUM

---

## 3. План внедрения

### Этап 1 (CRITICAL — блокирует всё остальное): 1–2 дня
1. **S-02 + A-02** — убрать sandbox per tool call, передавать `RunContext` сессии (вместе, т.к. связаны)
2. **S-01** — исправить capability path matching
3. **S-03** — chain-of-trust через `context.policy`
4. **S-04** — fail-fast для API keys
5. **C-01** — убрать UnimplementedError из SubjectToolExecutor

### Этап 2 (HIGH — до первого production use): 3–5 дней
6. **S-05** — разделить IReadableFsContext / IWritableFsContext
7. **S-06** — enforce maxExecutionTime через timeout
8. **P-04** — fix StdioMcpTransport deadlock
9. **T-01** — написать тесты по минимальному плану
10. **C-02** — полная десериализация ToolContract.fromJson
11. **P-02** — заменить print() на Logger

### Этап 3 (MEDIUM — до Фазы 5 плана): 1 неделя
12. **P-01** — JSON-file persistence (Tech Debt до SQLite)
13. **A-01** — AQPlatform builder + тестовый scope
14. **C-05** — итерация вместо рекурсии в LlmAgentExecutor
15. **P-03** — cleanup disposed sandboxes
16. **T-02** — единый bootstrap builder

### Этап 4 (LOW — технический долг, Фаза 7):
17. **A-03** — разделить ToolRuntime на два класса
18. **A-04** — реализовать IAQToolRegistry или удалить как dead code
19. **C-03** — устранить дублирование LlmToolKeys
20. Полная SQLite persistence

---

## 4. Изменения в процессах

### Code Review
- **Обязательная проверка:** любой `SessionConfig()` без явной policy — требует объяснения
- **Обязательная проверка:** `Platform.environment[key] ?? ''` для security-sensitive полей — блокирующий комментарий
- **Обязательная проверка:** новый `static _instance` паттерн — обсуждение с архитектором
- **Обязательная проверка:** `print()` в production code — блокирующий комментарий

### CI/CD
```yaml
# Добавить в CI pipeline:
- name: No print() in lib/
  run: grep -r "print(" */lib/ && exit 1 || exit 0

- name: No TODO in lib/
  run: grep -rn "//TODO\|// TODO" */lib/ --include="*.dart" | wc -l

- name: Test coverage gate
  run: dart test --coverage=coverage && dart run coverage:format_coverage --lcov && lcov --summary coverage/lcov.info
  # Minimum: 70% для aq_sandbox, aq_tool_runtime, aq_subject_runtime
```

### Документирование архитектурных решений
- Каждый `dynamic` в коде — обязательный комментарий с объяснением ("MCP JSON response can be Map, List, String, null — only correct type")
- Каждый `Tech Debt` — ID, описание, условие снятия (фаза или событие)

---

## 5. Список технического долга

| ID | Описание | Условие снятия |
|---|---|---|
| TD-01 | In-memory Tool/Subject registry | Реализация SQLite persistence (Фаза 5) |
| TD-02 | maxMemoryMb, maxCpuPercent не enforced | Docker runtime (Фаза 5) |
| TD-03 | Static singleton pattern | Переход на AQPlatform DI (Фаза 7) |
| TD-04 | sendStream — UnimplementedError | Streaming support (Фаза 7) |
| TD-05 | IAQToolRegistry (full) не реализован | Реализация lifecycle management (Фаза 6) |
| TD-06 | SubjectDependencyGraph non-persistent | Persistence (Фаза 5) |

---

*Каждая проблема имеет одну корневую причину и одно системное решение. Применение этого плана устраняет причины, а не симптомы.*
