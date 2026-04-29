# MCP Integration Plan

> **Версия:** 1.0  
> **Дата:** 2026-04-29  
> **Статус:** IN PROGRESS  
> Каждая фаза = рабочий сценарий. Галочки ставятся по завершении.

---

## Концепция

MCP (Model Context Protocol) — JSON-RPC 2.0 протокол.  
Клиент (наш агент) ↔ Сервер (MCP server).

### Два режима работы

**Режим A — Managed (мы поднимаем MCP сервер)**  
Пользователь указывает команду запуска или GitHub репо.  
Система запускает процесс внутри нашего sandbox.  
Физический контроль: sandbox ограничивает что процесс может делать (workDir, binaries, network).  
Логический контроль: whitelist разрешённых tools.

**Режим B — External (пользователь поднял сам)**  
Пользователь передаёт endpoint уже работающего MCP сервера.  
Это может быть: HTTP endpoint, или контейнер который пользователь поднял сам.  
Физический контроль: только NetOutCap (к каким хостам агент может обращаться).  
Логический контроль: whitelist разрешённых tools.

### Принцип контроля

```
MCP сервер объявляет: tools/list → ["read_file", "write_file", "exec_shell"]
Пользователь разрешает: allowed_tools: ["read_file", "write_file"]
RestrictedToolExecutor блокирует: exec_shell (не в whitelist)
Sandbox блокирует физически: выход за workDir, запрещённые хосты
```

Двойной контроль = логический (whitelist) + физический (sandbox capabilities).

---

## Транспорты

| Транспорт | Когда | Режим |
|---|---|---|
| `StdioMcpTransport` | локальный процесс (команда или GitHub) | Managed |
| `HttpMcpTransport` | HTTP endpoint (уже развёрнут) | External |
| `SseMcpTransport` | HTTP+SSE streaming | External (заглушка) |

---

## Архитектура пакета aq_mcp

```
dev/aq_mcp/
├── lib/
│   ├── aq_mcp.dart                          ← barrel export
│   └── src/
│       ├── transport/
│       │   ├── i_mcp_transport.dart          ← интерфейс транспорта
│       │   ├── stdio_mcp_transport.dart      ← stdio (локальный процесс)
│       │   ├── http_mcp_transport.dart       ← HTTP endpoint
│       │   └── sse_mcp_transport.dart        ← SSE streaming (заглушка)
│       ├── protocol/
│       │   ├── mcp_request.dart              ← JSON-RPC request модель
│       │   ├── mcp_response.dart             ← JSON-RPC response модель
│       │   ├── mcp_tool_info.dart            ← описание tool из tools/list
│       │   └── mcp_keys.dart                 ← константы протокола (Уровень 2)
│       ├── client/
│       │   └── mcp_client.dart               ← высокоуровневый клиент
│       └── handler/
│           └── mcp_tool_handler.dart         ← IToolHandler адаптер
├── pubspec.yaml
└── test/
    └── mcp_client_test.dart
```

---

## Фазы реализации

### Фаза 1 — Протокол и транспорты
- [x] 1.1 `McpKeys` — константы JSON-RPC и MCP протокола (Уровень 2)
- [x] 1.2 `McpRequest` / `McpResponse` — модели JSON-RPC 2.0
- [x] 1.3 `McpToolInfo` — модель из `tools/list` ответа
- [x] 1.4 `IMcpTransport` — интерфейс транспорта
- [x] 1.5 `HttpMcpTransport` — HTTP POST JSON-RPC (Режим B)
- [x] 1.6 `StdioMcpTransport` — stdio процесс (Режим A)
- [x] 1.7 `SseMcpTransport` — заглушка с TODO

### Фаза 2 — MCP Client
- [x] 2.1 `McpClient` — `initialize()`, `listTools()`, `callTool()`
- [x] 2.2 Обработка ошибок JSON-RPC (error codes)
- [x] 2.3 `McpToolHandler implements IToolHandler` — адаптер в нашу систему

### Фаза 3 — Интеграция в ToolRuntime
- [x] 3.1 `McpRegistrar.register()` — регистрация MCP сервера
- [x] 3.2 При регистрации: вызов `tools/list` → создание `McpToolHandler` для каждого tool
- [x] 3.3 Добавить `mcp_` prefix в имена tools (избежать коллизий)

### Фаза 4 — Примеры (все сценарии)
- [x] 4.1 `mcp_http_example.dart` — Режим B: внешний HTTP endpoint
- [x] 4.2 `mcp_stdio_example.dart` — Режим A: локальный процесс
- [x] 4.3 `mcp_agent_example.dart` — агент использует MCP tools через сессию

---

## Сценарии использования

### Сценарий 1: Внешний MCP endpoint (Режим B)
```dart
// Пользователь поднял MCP сервер сам (или это чужой сервис)
await toolRuntime.registerMcpServer(
  McpServerConfig(
    name: 'my-server',
    transport: HttpMcpTransport('https://my-mcp.example.com/mcp'),
    allowedTools: ['read_resource', 'write_resource'], // whitelist
  ),
);
// Агент получает доступ к tools: mcp_my-server_read_resource, mcp_my-server_write_resource
```

### Сценарий 2: Локальный процесс (Режим A)
```dart
// Система запускает MCP сервер как процесс
await toolRuntime.registerMcpServer(
  McpServerConfig(
    name: 'filesystem',
    transport: StdioMcpTransport(
      command: 'npx',
      args: ['-y', '@modelcontextprotocol/server-filesystem', '/workspace'],
    ),
    allowedTools: null, // null = все tools разрешены
  ),
);
```

### Сценарий 3: Агент использует MCP tools
```dart
// В SubjectDescriptor агент объявляет MCP tools как обычные tools
// Агент не знает что это MCP — он просто вызывает tool по имени
// RestrictedToolExecutor проверяет whitelist
// McpToolHandler транслирует в JSON-RPC
```

---

## Константы протокола MCP (McpKeys)

```
Методы:    initialize, tools/list, tools/call
Поля:      jsonrpc, id, method, params, result, error
Tool info: name, description, inputSchema
Tool call: name, arguments
```

---

## Связь с архитектурой

По `FINAL_ARCHITECTURE_PLAN.md`:
- MCP executor — один из типов исполнителей в ToolRuntime
- Инструмент не знает о транспорте — он видит только `IToolHandler` интерфейс
- Sandbox контролирует физический доступ (NetOutCap для HTTP, ProcSpawnCap для stdio)
- RestrictedToolExecutor контролирует логический доступ (whitelist)

По `AQ Tools & Sandbox — arch.md` Фаза 4:
- McpExecutor реализует `IAQToolExecutor`
- Транспорт: stdio или http
- Интеграция через ToolsProxy для субъектов внутри sandbox
