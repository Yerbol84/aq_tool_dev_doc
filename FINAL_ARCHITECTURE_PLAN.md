# AQ Platform — Финальный архитектурный план

> **Версия:** 1.0  
> **Дата:** 2026-04-28  
> **Статус:** APPROVED  
> Этот документ — единственный источник истины для реализации.

---

## 🎯 Три столпа архитектуры

```
┌──────────────────────────────────────────────────────────────┐
│  1. SUBJECT LAYER                                            │
│  Что запускается (Agent, Workflow, Service)                 │
│  • Декларирует зависимости от Tools                          │
│  • Версионируется (VersionedStorable)                        │
│  • Может стать Tool (exposeAsTool: true)                     │
└──────────────────────────────────────────────────────────────┘
                         ↓ uses
┌──────────────────────────────────────────────────────────────┐
│  2. TOOL LAYER                                               │
│  Атомарные операции (llm, fs, net, custom agents)           │
│  • Декларирует capabilities (что нужно для работы)           │
│  • Версионируется (VersionedStorable)                        │
│  • Граф зависимостей + детекция циклов                       │
└──────────────────────────────────────────────────────────────┘
                         ↓ executes in
┌──────────────────────────────────────────────────────────────┐
│  3. SANDBOX LAYER                                            │
│  Где и как это изолируется (Docker, WASM, LocalFS)          │
│  • Enforce capabilities (что разрешено делать)               │
│  • Ограничивает ресурсы (CPU, RAM, disk, time)              │
│  • Audit log (что было сделано)                             │
└──────────────────────────────────────────────────────────────┘
```

---

## 🔑 Ключевые принципы

### 1. Разделение concerns
- **Subject** — ЧТО запускается
- **Tool** — КАКИЕ операции доступны
- **Sandbox** — ГДЕ и КАК это изолируется

### 2. Dependency Inversion Principle
- Модули зависят от **интерфейсов**, не от реализаций
- Все зависимости через **dependency injection**
- Никакого прямого импорта реализаций

### 3. Версионирование везде
- Subject → `VersionedStorable`
- Tool → `VersionedStorable`
- Граф зависимостей учитывает версии

### 4. Граф зависимостей
- Subject → Tools (явный граф)
- Tool → Tool (через Subject, не напрямую)
- Циклы детектируются при регистрации
- Максимальная глубина: 3 уровня

### 5. Capability-based security
- Tool **декларирует** capabilities
- Sandbox **предоставляет** (или не предоставляет)
- Tool видит только granted capabilities через `RunContext`

### 6. Типизация
- Никаких `dynamic` без явной причины
- Все строки через `.keys` классы
- Sealed classes для закрытых иерархий

### 7. Полиморфизм
- Каждая сущность — отдельный класс
- Общее поведение через интерфейсы
- Композиция > наследование

---

## 📊 Таблица ответственности

| Ответственность | Subject | Tool | Sandbox | Registry |
|----------------|---------|------|---------|----------|
| Что запускается | ✅ | ❌ | ❌ | ❌ |
| Какие Tools использует | ✅ | ❌ | ❌ | ❌ |
| Какие capabilities нужны | ❌ | ✅ | ❌ | ❌ |
| Версионирование | ✅ | ✅ | ❌ | ✅ |
| Граф зависимостей | ❌ | ❌ | ❌ | ✅ |
| Детекция циклов | ❌ | ❌ | ❌ | ✅ |
| Где выполняется | ❌ | ❌ | ✅ | ❌ |
| Изоляция ресурсов | ❌ | ❌ | ✅ | ❌ |
| Enforce capabilities | ❌ | ❌ | ✅ | ❌ |
| Ограничение ресурсов | ❌ | ❌ | ✅ | ❌ |
| Audit log | ❌ | ❌ | ✅ | ❌ |
| Cleanup после выполнения | ❌ | ❌ | ✅ | ❌ |

---

## 🗂️ Структура пакетов

```
pkgs/
├── aq_schema/                              ← Контракты (интерфейсы + модели)
│   ├── lib/
│   │   ├── tools.dart                      ← Tool domain
│   │   ├── subject.dart                    ← Subject domain
│   │   ├── sandbox.dart                    ← Sandbox domain
│   │   └── data_layer.dart                 ← Data layer (уже есть)
│   └── pubspec.yaml
│       dependencies: ТОЛЬКО Dart SDK
│
├── aq_tool_registry/                       ← Реализация Tool Registry
│   ├── lib/
│   │   ├── aq_tool_registry.dart           ← Клиентский экспорт
│   │   └── client/
│   │       └── tool_registry_client.dart   ← IAQToolRegistry impl
│   └── pubspec.yaml
│       dependencies:
│         aq_schema: ^1.0.0
│
├── aq_tool_runtime/                        ← Реализация Tool Runtime
│   ├── lib/
│   │   ├── aq_tool_runtime.dart            ← Клиентский экспорт
│   │   └── client/
│   │       └── tool_runtime_client.dart    ← IAQToolRuntime impl
│   └── pubspec.yaml
│       dependencies:
│         aq_schema: ^1.0.0
│         aq_tool_registry: ^1.0.0          ← Зависимость через интерфейс
│
├── aq_subject_registry/                    ← Реализация Subject Registry
│   ├── lib/
│   │   ├── aq_subject_registry.dart        ← Клиентский экспорт
│   │   └── client/
│   │       └── subject_registry_client.dart ← IAQSubjectRegistry impl
│   └── pubspec.yaml
│       dependencies:
│         aq_schema: ^1.0.0
│         aq_tool_registry: ^1.0.0          ← Для создания Tool-обёрток
│
└── aq_sandbox/                             ← Реализация Sandbox
    ├── lib/
    │   ├── aq_sandbox.dart                 ← Клиентский экспорт
    │   └── client/
    │       └── sandbox_client.dart         ← ISandboxProvider impl
    └── pubspec.yaml
        dependencies:
          aq_schema: ^1.0.0
```

---

## 🔄 Жизненный цикл (полный)

### 1. Регистрация Subject

```dart
// Пользователь создаёт Subject
final descriptor = SubjectDescriptor(
  metadata: SubjectMetadata(
    name: 'my-agent',
    namespace: 'user/workspace',
    version: '1.0.0',
    exposeAsTool: true,  // ← Станет Tool
  ),
  spec: SubjectSpec(
    kind: SubjectKind.aqGraph,
    tools: {
      'llm': ToolRef('llm_complete', namespace: 'aq/llm'),
    },
  ),
);

// Registry проверяет граф зависимостей
await subjectRegistry.register(descriptor);
// → Сохраняет SubjectRecord (VersionedStorable)
// → Создаёт ToolRecord (если exposeAsTool)
// → Проверяет циклы
// → Вычисляет уровень вложенности
```

### 2. Создание Session

```dart
// Пользователь запускает Subject
final session = await subjectRegistry.createSession(
  'user/workspace/my-agent',
  SessionConfig(
    sandboxPolicy: SandboxPolicy.strict(),
    inputs: {'task': 'Analyze code'},
  ),
);
// → Создаёт Sandbox через ISandboxProvider
// → Создаёт RunContext с granted capabilities
// → Возвращает ISubjectSession
```

### 3. Выполнение

```dart
// Session выполняет Subject
final result = await session.send(SubjectInput(data: inputs));
// → Subject вызывает Tools через context.tools
// → Tools выполняются в Sandbox
// → Capabilities enforce на каждом вызове
// → Audit log записывается
```

### 4. Cleanup

```dart
// Пользователь завершает Session
await session.dispose();
// → Sandbox.dispose()
// → Все процессы убиты
// → Файлы удалены (если policy)
// → Audit log сохранён
```

---

## 🎯 Subject-as-Tool механизм

### Автоматическое создание Tool-обёртки

```
Subject регистрируется (exposeAsTool: true)
     ↓
SubjectRegistry создаёт ToolRecord
     ↓
ToolRegistry получает новый Tool
     ↓
Другой Subject может использовать этот Tool
     ↓
ToolRuntime маршрутизирует к SubjectToolExecutor
     ↓
SubjectToolExecutor создаёт Session и вызывает Subject
```

### Граф зависимостей

```
Level 0: Базовые Tools (aq/llm/*, aq/fs/*, aq/net/*)
     ↓
Level 1: Subject использует только Level 0
     ↓
Level 2: Subject использует Level 0 + Level 1
     ↓
Level 3: Subject использует Level 0 + Level 1 + Level 2
     ↓
Level 4+: ЗАПРЕЩЕНО (MaxDepthExceededException)
```

### Детекция циклов

```
Subject A → uses → Subject B
Subject B → uses → Subject A
     ↓
CyclicDependencyException при регистрации Subject B
```

---

## 🔐 Capability-based security

### Декларация (Tool)

```dart
final contract = ToolContract(
  requiredCaps: [
    NetOutCap('api.anthropic.com'),
    FsWriteCap('/workspace/**'),
  ],
);
```

### Policy (Sandbox)

```dart
final policy = SandboxPolicy(
  allowedCaps: [
    NetOutCap('*'),
    FsReadCap('/workspace/**'),  // ← Только READ, не WRITE
  ],
);
```

### Negotiation (Sandbox)

```dart
final grantedCaps = policy.negotiate(contract.requiredCaps);
// → [NetOutCap('api.anthropic.com')]  ← Granted
// → FsWriteCap DENIED
```

### RunContext (Tool видит)

```dart
final context = RunContext(
  net: NetContext(...),   // ✅ Granted
  fs: null,               // ❌ Denied (только READ был в policy)
);

// Tool пытается писать
await context.fs?.write('file.txt', 'data');  // null → ничего не происходит
```

---

## 📋 Правила реализации

### 1. Никаких `dynamic`
```dart
// ❌ ПЛОХО
Map<String, dynamic> data;

// ✅ ХОРОШО
final class ToolInput {
  final Map<String, Object?> data;
}
```

### 2. Все строки через `.keys`
```dart
// ❌ ПЛОХО
json['name']

// ✅ ХОРОШО
json[ToolRecord.keys.name]
```

### 3. Sealed classes для иерархий
```dart
// ✅ ХОРОШО
sealed class ToolCapability {}
final class NetOutCap extends ToolCapability {}
final class FsReadCap extends ToolCapability {}
```

### 4. Dependency injection
```dart
// ❌ ПЛОХО
class ToolRuntime {
  final registry = ToolRegistry();  // Прямая зависимость
}

// ✅ ХОРОШО
class ToolRuntime {
  final IAQToolRegistry _registry;  // Через интерфейс
  ToolRuntime(this._registry);
}
```

### 5. Интерфейсы в `aq_schema`
```dart
// aq_schema/lib/tools/interfaces/i_aq_tool_registry.dart
abstract interface class IAQToolRegistry {
  Future<ToolContract> resolve(ToolRef ref);
}

// aq_tool_registry/lib/client/tool_registry_client.dart
class ToolRegistryClient implements IAQToolRegistry {
  @override
  Future<ToolContract> resolve(ToolRef ref) async {
    // Реализация
  }
}
```

---

## ✅ Чеклист реализации

### Фаза 0: Абстракции в `aq_schema`

- [x] `lib/tools.dart` — barrel + интерфейсы-порты с синглтонами
- [x] `lib/subject.dart` — barrel
- [x] `lib/sandbox.dart` — barrel
- [x] Subject модели (SubjectDescriptor, SubjectSpec, SubjectSource, etc.)
- [x] Sandbox модели (Policy, Spec, RunContext)
- [x] Sandbox интерфейсы (IFsContext, INetContext, IProcContext, ISandboxProvider)
- [x] Subject интерфейсы (ISubjectSession, IAQSubjectRegistry, ISubjectSessionFactory)
- [x] Tool интерфейсы-порты (IToolHandlerRegistry, IToolRuntimeExecutor, IToolExecutorFactory)
- [x] LlmToolKeys, JsonSchemaKeys — константы протоколов

### Фаза 1: Tool Registry

- [x] `aq_tool_registry` пакет
- [x] `ToolRegistryClient implements IAQToolRegistrySimple`
- [x] Semver resolution

### Фаза 2: Subject Registry

- [x] `aq_subject_registry` пакет
- [x] `SubjectRegistryClient implements IAQSubjectRegistry`
- [x] `createSession()` через порты (ISandboxProvider, ISubjectSessionFactory, IToolExecutorFactory)
- [ ] Граф зависимостей + детекция циклов — TODO
- [ ] Автоматическое создание Tool-обёрток (exposeAsTool) — TODO

### Фаза 3: Sandbox

- [x] `aq_sandbox` пакет
- [x] InMemory runtime
- [x] LocalFS runtime
- [x] Capability enforcement (FsWriteCap, FsReadCap, NetOutCap, ProcSpawnCap)
- [x] Path escape protection
- [ ] Docker runtime — TODO (Фаза 5)
- [ ] WASM runtime — TODO (Фаза 8)

### Фаза 4: Tool Runtime

- [x] `aq_tool_runtime` пакет
- [x] `ToolRuntime implements IToolHandlerRegistry, IToolRuntimeExecutor`
- [x] CircuitBreaker (CLOSED/OPEN/HALF_OPEN, failFast/retry/fallback)
- [x] Handlers: write_file, read_file, list_files, http_request, llm (OpenAI-compatible)
- [x] ToolsProxy — HTTP сервер для агентов на любом языке
- [ ] SubjectToolExecutor (Subject-as-Tool) — TODO

### Фаза 4+: Subject Runtime + MCP

- [x] `aq_subject_runtime` — SubjectSession, LlmAgentExecutor, RestrictedToolExecutor
- [x] `aq_mcp` — McpClient, HTTP/stdio транспорты, McpRegistrar, McpGitHubProvisioner

### Фаза 5: Docker Runtime + GitRepo Subject — TODO

### Фаза 6: GraphSubject — TODO

### Фаза 7: REST API + SDK — TODO

### Фаза 8: Polygon + Marketplace — TODO
- [ ] Circuit breaker

---

## 🎯 Критерии успеха

1. ✅ Subject может стать Tool
2. ✅ Циклы детектируются
3. ✅ Глубина ограничена (max 3)
4. ✅ Версионирование работает
5. ✅ Capabilities enforce
6. ✅ Никаких прямых зависимостей между пакетами
7. ✅ Все через интерфейсы
8. ✅ Типизация везде

---

**Этот документ — закон. Любые отклонения должны быть задокументированы.**
