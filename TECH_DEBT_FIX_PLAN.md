# Tech Debt Fix Plan

> **Дата:** 2026-04-29  
> **Основание:** Архитектурная прожарка  
> **Правила:** dart_constants_rules.xml, dip_ports_rules.xml, package_design_rules.xml, FINAL_ARCHITECTURE_PLAN.md  
> **Принцип:** каждое исправление — минимальный код, максимальная корректность

---

## Фаза 1 — Константы (нарушение dart_constants_rules.xml)

### 1.1 ToolsProxyKeys в aq_tool_runtime

**Проблема:** `ToolsProxy` использует хардкод строк для HTTP API:
`'/health'`, `'/tools'`, `'name'`, `'description'`, `'inputSchema'`, `'ok'`, `'error'`, `'GET'`, `'POST'`

**Почему критично:** Это межязыковой контракт. Python агент использует те же ключи.
Изменение `'tools'` → `'available_tools'` сломает Python в runtime без compile-time ошибки.
По `dart_constants_rules.xml` Уровень 2 — константы между файлами/пакетами обязательны.

**Реализация:**
- Создать `ToolsProxyKeys` в `aq_tool_runtime/lib/src/proxy/tools_proxy_keys.dart`
- Заменить все хардкоды в `ToolsProxy` на `ToolsProxyKeys.*`
- Экспортировать из barrel — Python агент может читать документацию по константам

### 1.2 McpProvisionerKeys в aq_mcp

**Проблема:** `McpGitHubProvisioner` и `McpRuntimeDetector` хардкодят:
`'git'`, `'clone'`, `'npm'`, `'install'`, `'python3'`, `'pip3'`, `'node'`, `'/opt/flutter/bin/dart'`

**Почему критично:** `/opt/flutter/bin/dart` — путь специфичный для этой среды.
На другой машине dart может быть в `/usr/bin/dart` или `~/.pub-cache/bin/dart`.
По `dart_constants_rules.xml` — числа и строки в коде запрещены.

**Реализация:**
- Создать `McpProvisionerKeys` в `aq_mcp/lib/src/provisioner/mcp_provisioner_keys.dart`
- Dart executable определять через `Platform.resolvedExecutable` (правильный путь всегда)
- Заменить все хардкоды

---

## Фаза 2 — DIP нарушения (нарушение dip_ports_rules.xml)

### 2.1 ToolsProxy — убрать конструктор с параметрами

**Проблема:** `ToolsProxy` принимает `IAQToolRegistrySimple` и `IToolRuntimeExecutor` в конструктор.
По `dip_ports_rules.xml` rule `always_via_instance` — пакет использует порт через `.instance`, не через конструктор.
Конструктор с параметрами создаёт возможность передать "не тот" экземпляр и нарушает единственность синглтона.

**Реализация:**
- Убрать параметры из конструктора `ToolsProxy`
- Использовать `IAQToolRegistrySimple.instance` и `IToolRuntimeExecutor.instance` напрямую
- Обновить примеры

### 2.2 IAQSubjectRegistry не инициализируется

**Проблема:** Синглтон `IAQSubjectRegistry` создан в schema, но нигде не вызывается
`IAQSubjectRegistry.initialize(subjectRegistry)`. Любой вызов `IAQSubjectRegistry.instance` упадёт с assert.

**Реализация:**
- Добавить `IAQSubjectRegistry.initialize(subjectRegistry)` в все примеры где создаётся `SubjectRegistryClient`

### 2.3 ISubjectSessionFactory порт — утечка деталей реализации

**Проблема:** `ISubjectSessionFactory.createSession()` принимает `List<ToolRef> allowedTools`.
`allowedTools` — это деталь `RestrictedToolExecutor`, не контракт сессии.
По `dip_ports_rules.xml` rule `port_defines_need_not_how` — порт описывает потребность, не реализацию.

**Реализация:**
- Убрать `allowedTools` из `ISubjectSessionFactory`
- Вернуть `IToolExecutor? toolExecutor` — это правильный уровень абстракции
- `SubjectRegistryClient` создаёт `RestrictedToolExecutor` сам (он знает о tools из descriptor)
- `SubjectSessionFactory` просто принимает готовый `toolExecutor`

---

## Фаза 3 — Архитектурные долги

### 3.1 _demoCircuitBreaker — нарушение синглтонов

**Проблема:** Создаёт новый `ToolRegistryClient` и `ToolRuntime` без переинициализации синглтонов.
`SubjectSessionFactory` использует `IAQToolRegistrySimple.instance` — старый registry.
Это тихая ошибка — работает только потому что demo не идёт через registry path.

**Реализация:**
- Добавить `IAQToolRegistrySimple.initialize(registry)` и `IToolRuntimeExecutor.initialize(toolRuntime)` в `_demoCircuitBreaker`
- Или явно сбросить через `reset()` после demo

### 3.2 McpResponse.result — dynamic без обоснования

**Проблема:** `final dynamic result` нарушает "никаких dynamic" из `FINAL_ARCHITECTURE_PLAN.md`.
Причина есть (JSON может быть Map, List, String, null), но не задокументирована.

**Реализация:**
- Добавить комментарий с обоснованием
- Тип оставить `dynamic` — это единственный корректный тип для JSON result

### 3.3 ToolsProxy — нет error boundary на запрос

**Проблема:** Необработанное исключение в одном запросе может уронить весь сервер.
По `agent_framework.xml` rule `complete_implementation` — обработка ошибок обязательна.

**Реализация:**
- Обернуть каждый запрос в try/catch (уже есть в `_handle`, но нужно убедиться что покрывает всё)

### 3.4 McpGitHubProvisioner — нет timeout на git clone

**Проблема:** Клонирование большого репо может висеть вечно.
По `AQSandbox + AQTools — plan.md` — `max_execution_minutes` обязателен.

**Реализация:**
- Добавить `timeout` параметр в `provision()` (по умолчанию 5 минут)
- Использовать `Process.run` с timeout через `Future.timeout`

---

## Фаза 4 — Тесты (отдельный стрим)

> Тесты реализуются ПОСЛЕ всех исправлений как отдельная задача.
> Каждый тест — минимальный, проверяет один инвариант.

### 4.1 CircuitBreaker — unit тесты (aq_tool_runtime/test/)
- CLOSED → OPEN после N ошибок
- OPEN → HALF_OPEN после recoveryTimeout
- HALF_OPEN → CLOSED при успехе
- HALF_OPEN → OPEN при ошибке
- failFast стратегия
- retry стратегия

### 4.2 McpClient — unit тесты с mock транспортом (aq_mcp/test/)
- `connect()` вызывает initialize
- `listTools()` парсит tools/list ответ
- `callTool()` возвращает text content
- `callTool()` бросает при isError: true
- JSON-RPC error → McpProtocolException

### 4.3 RestrictedToolExecutor — unit тесты (aq_subject_runtime/test/)
- Разрешённый tool выполняется
- Запрещённый tool → ToolDenyReason.notAllowed
- Несуществующий tool → ToolDenyReason.notFound
- grantTool() добавляет доступ

### 4.4 ToolsProxy — integration тест (aq_tool_runtime/test/)
- GET /health → 200
- GET /tools → список
- POST /tools/{name} → результат
- POST /tools/unknown → 404

### 4.5 McpRuntimeDetector — unit тесты (aq_mcp/test/)
- package.json с bin → node command
- package.json с main → node command
- pyproject.toml → python3 command
- pubspec.yaml → dart command
- нет файлов → McpRuntimeDetectionException

---

## Статус: ✅ ЗАВЕРШЕНО (Фазы 1-3)

Фаза 4 (тесты) — отдельный стрим.

```
Фаза 1 (константы)     → Фаза 2 (DIP)     → Фаза 3 (долги)
     ↓                        ↓                    ↓
ToolsProxyKeys          ToolsProxy без       _demoCircuitBreaker
McpProvisionerKeys      конструктора         McpResponse comment
                        IAQSubjectRegistry   ToolsProxy error boundary
                        ISubjectSession      McpGitHub timeout
                        Factory fix
     ↓
dart analyze — 0 errors
все примеры работают
     ↓
Фаза 4 (тесты) — отдельный стрим
```

---

## Критерий успеха

```bash
# Все пакеты чистые
dart analyze → No issues (все 7 пакетов)

# Все примеры работают
dart run bin/main.dart
dart run bin/agent_clean_example.dart
dart run bin/agent_full_example.dart
dart run bin/mcp_http_example.dart
dart run bin/mcp_stdio_example.dart
dart run bin/mcp_agent_example.dart
dart run bin/mcp_github_example.dart
dart run bin/mcp_github_provisioner_example.dart
dart run bin/tools_proxy_example.dart
dart run bin/tools_proxy_python_example.dart

# Нет хардкода строк в межпакетных контрактах
grep -rn "'/tools'\|'name'\|'description'\|'ok'\|'error'" aq_tool_runtime/lib/src/proxy/
# → только через ToolsProxyKeys.*
```
