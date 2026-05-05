# AQ Graph как субъект AQRuntime

> **Дата:** 2026-05-04  
> **Статус:** Architecture Design

---

## Главный принцип

**Граф — клиент AQRuntime, как и любой другой.**

AQRuntime не знает о графе. Граф знает об AQRuntime и использует его API.

Граф развивается сам по себе: новые типы узлов, новые стратегии выполнения, новый UI — это дела графового движка. AQRuntime не меняется от того что граф добавил новый тип узла.

AQRuntime развивается сам по себе: новые плоскости, новые транспорты, новые инструменты — это дела AQRuntime. Граф не меняется от того что AQRuntime добавил новый sandbox runtime.

---

## Что такое граф в контексте AQRuntime

Пользователь настраивает процесс в графовом движке — визуально, без кода. Например: процесс увольнения сотрудника.

```
[Получить заявку] → [Проверить документы] → [Уведомить HR] → [Отозвать доступы] → [Закрыть тикет]
```

Каждый шаг — узел графа. На каждом шаге граф может обратиться к AQRuntime:
- Запустить агента проверки документов в sandbox
- Вызвать инструмент отправки письма
- Вызвать инструмент отзыва доступов

Граф не реализует эти вещи сам. Он делегирует их AQRuntime.

---

## Как граф регистрируется как субъект

Граф — это `SubjectKind.aqGraph`. Пользователь описывает его как любой другой субъект:

```yaml
kind: AQSubject
metadata:
  name: employee-offboarding
  namespace: hr-department
  version: 1.0.0
spec:
  kind: aq_graph
  source:
    blueprintId: "offboarding-v2"
    versionId: "stable"
  capabilities:
    required:
      - type: net_out
        hostPattern: "hr-system.company.com"
      - type: fs_write
        pathPattern: "**"
  tools:
    - llm
    - http_request
    - write_file
    - read_file
```

Это обычный субъект. Клиент создаёт сессию, отправляет задачу, получает результат — через тот же API что и для LLM агента или Python скрипта.

---

## Что граф берёт из AQRuntime

### Инструменты (AQ Tool Platform)

На каждом Tool-узле граф вызывает инструмент. Граф не реализует инструменты — он их запрашивает.

```
Граф: "выполни инструмент 'check_document' с аргументами {doc_id: 123}"
AQ Tool Platform: выполняет, возвращает результат
```

Граф получает список доступных инструментов при старте сессии. Список ограничен whitelist из `SubjectDescriptor.spec.tools` — capability enforcement работает автоматически.

### Sandbox (AQSandbox)

Если граф запускает агента или скрипт — это происходит в изолированном sandbox. Граф не управляет sandbox напрямую. AQ Subject Runtime создаёт sandbox при создании сессии.

### Субъекты (AQ Subject Runtime)

SubGraph-узел в графе — это вызов другого субъекта. Граф вызывает `IAQSubjectRegistry.createSession(subjectId)` и получает результат. Это обычный Subject-as-Tool механизм.

---

## Порты для интеграции

Граф знает только `aq_schema`. Два новых порта:

### IGraphToolBridge

Граф вызывает инструменты через этот порт. Реализация в `aq_tool_runtime` адаптирует вызов к `IToolRuntimeExecutor`.

```dart
// В aq_schema — граф знает только этот интерфейс:
abstract interface class IGraphToolBridge {
  Future<List<GraphToolDescriptor>> listAvailable(String sessionId);
  Future<GraphToolResult> execute(String sessionId, String toolName, Map<String, dynamic> args);
}
```

Граф не знает о `ToolContract`, `IToolHandler`, `CircuitBreaker`. Он просто вызывает инструмент по имени.

### AqGraphSubjectExecutor

Адаптер на стороне AQRuntime. Принимает `SubjectInput`, запускает граф через `IGraphEngineClient`, возвращает `SubjectOutput`.

```dart
// В aq_subject_runtime:
final class AqGraphSubjectExecutor implements ISubjectExecutor {
  Future<SubjectOutput> execute(descriptor, input, context, sandbox, toolExecutor, ...) async {
    final request = GraphRunRequest(
      blueprintId: (descriptor.spec.source as AqGraphSource).blueprintId,
      metadata: {'session_id': context.sessionId},
    );
    // Слушаем события графа, возвращаем SubjectOutput
    return await _runAndCollect(request);
  }
}
```

---

## Жизненный цикл

```
1. Пользователь настраивает граф в Graph Engine UI
2. Клиент: IAQSubjectRegistry.createSession('hr/employee-offboarding', config)
3. AQRuntime: создаёт sandbox, RunContext, ToolExecutor
4. AqGraphSubjectExecutor: вызывает IGraphEngineClient.run(request)
5. Graph Engine выполняет узлы:
   ├── Tool-узел → IGraphToolBridge.execute(sessionId, 'check_document', args)
   │     → AQ Tool Platform → IToolHandler → результат
   ├── LLM-узел → IGraphToolBridge.execute(sessionId, 'llm', {messages: [...]})
   │     → AQ Tool Platform → LlmHandler → ответ LLM
   ├── SubGraph-узел → IAQSubjectRegistry.createSession('hr/notify-agent', ...)
   │     → AQ Subject Runtime → агент выполняется → результат
   └── UserInput-узел → событие клиенту → клиент отвечает → граф продолжает
6. Graph Engine: completed
7. AqGraphSubjectExecutor: SubjectOutput(success: true, data: result)
8. Клиент: session.dispose()
```

---

## Что нужно реализовать

### Шаг 1 — Порты в aq_schema

```
lib/graph/engine/i_graph_tool_bridge.dart    ← новый порт
lib/subject/models/subject_kind.dart         ← добавить aqGraph константу
```

### Шаг 2 — AqGraphSubjectExecutor в aq_subject_runtime

```
lib/src/executors/aq_graph_subject_executor.dart
```

Зарегистрировать в `SubjectExecutorRegistry` в bootstrap.

### Шаг 3 — GraphToolBridgeImpl в aq_tool_runtime

```
lib/src/graph/graph_tool_bridge_impl.dart
```

Адаптирует `IGraphToolBridge` → `IToolRuntimeExecutor`.

### Шаг 4 — Интеграционный пример

```
aq_tools_example_app/bin/sandbox_06_graph_subject.dart
```

Сценарий: граф с двумя узлами (LLM + write_file), выполняется как субъект.

---

## Что не меняется

- DIP: граф знает только `aq_schema`
- Граф развивается независимо
- Существующие субъекты (llmAgent, gitRepo) не меняются
- Существующие тесты не меняются
- AQRuntime не знает о деталях графового движка
