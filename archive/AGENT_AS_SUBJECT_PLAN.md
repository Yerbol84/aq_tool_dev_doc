# План: Agent как Subject

## Цель
Реализовать Agent как Subject с безопасным вызовом Tools через IToolExecutor.

---

## Фаза 1: aq_schema (обновления)

### 1.1. SubjectKind
- [x] Добавить `llmAgent('llm_agent')` в enum

### 1.2. SubjectSource
- [x] Создать `LlmAgentSource` с полями:
  - provider, model, apiKeyRef, maxTokens, temperature
- [x] Добавить в `fromJson()` switch

### 1.3. IToolExecutor
- [x] Создать интерфейс `i_tool_executor.dart`:
  - `execute(ToolRef, ToolInput) -> ToolOutput`
  - `listAvailable() -> List<ToolContract>`
- [x] Создать `ToolNotAllowedException`

### 1.4. ISubjectSession
- [x] Добавить `IToolExecutor? get toolExecutor`

### 1.5. Barrel
- [x] Экспортировать `i_tool_executor.dart`

---

## Фаза 2: aq_subject_runtime (новый пакет)

### 2.1. Структура
- [x] Создана структура пакета

### 2.2. RestrictedToolExecutor
- [x] Реализовать `IToolExecutor`
- [x] Проверка `_allowedTools` в `execute()`
- [x] Фильтрация в `listAvailable()`

### 2.3. LlmAgentExecutor
- [x] Метод `execute()`:
  - Получить tools через `toolExecutor.listAvailable()`
  - Вызвать LLM (заглушка)
  - Если tool_calls - выполнить через `toolExecutor.execute()`
  - Рекурсия с результатами

### 2.4. SubjectSession
- [x] Реализовать `ISubjectSession`
- [x] Роутинг по `SubjectKind` в `send()`
- [x] Передача `toolExecutor` в executor

### 2.5. LLMClient
- [x] Заглушка с методом `chat(messages, tools)`

---

## Фаза 3: aq_subject_registry (обновления)

### 3.1. SubjectRegistryClient
- [x] Добавить зависимости: `IAQToolRuntime`, `ISandboxProvider`
- [x] Реализовать `createSession()` (заглушка)

---

## Фаза 4: Пример

### 4.1. agent_example.dart
- [x] Создан пример
- [x] Показывает архитектуру
- [x] Работает без ошибок

---

## Архитектура (псевдокод)

```
// User
session = subjectRegistry.createSession(agentRef)
response = session.send(input)

// SubjectRegistry
createSession(ref):
  descriptor = resolve(ref)
  sandbox = sandboxProvider.create(spec)
  context = sandbox.createContext(caps)
  toolExecutor = RestrictedToolExecutor(toolRuntime, descriptor.tools)
  return SubjectSession(descriptor, context, toolExecutor, sandbox)

// SubjectSession
send(input):
  executor = selectExecutor(descriptor.kind)
  return executor.execute(descriptor, input, context, toolExecutor)

// LlmAgentExecutor
execute(descriptor, input, context, toolExecutor):
  tools = toolExecutor.listAvailable()
  llmResponse = llm.chat(input.messages, tools)
  if llmResponse.toolCalls:
    for call in toolCalls:
      result = toolExecutor.execute(call.ref, call.input)
    return execute(..., withResults)
  return llmResponse

// RestrictedToolExecutor
execute(ref, input):
  if ref not in allowedTools:
    throw ToolNotAllowedException
  return toolRuntime.execute(ref, input)
```

---

## Ключевые решения

1. **IToolExecutor** - отдельный интерфейс для безопасного вызова Tools
2. **RestrictedToolExecutor** - проверяет разрешения перед вызовом
3. **RunContext остаётся чистым** - только capability contexts
4. **Agent = Subject** с `kind=llmAgent`
5. **Граф зависимостей работает** - Agent может использовать Tools, которые сами могут быть Subjects

---

## Проверка

- [ ] Agent регистрируется как Subject
- [ ] Session создаётся с toolExecutor
- [ ] Agent может вызывать только разрешённые tools
- [ ] Tool выполняется в своём Sandbox
- [ ] Результат возвращается Agent
- [ ] Agent формирует финальный ответ
