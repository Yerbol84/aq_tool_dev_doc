# Tech Debt — Master Index

> Обновлено: 2026-05-03  
> Сверено с реальным кодом (не с документами)

---

## Открытые долги

| ID | Папка | Severity | Статус | Условие закрытия |
|---|---|---|---|---|
| TD-01/02 | td-01-02-persistence | CRITICAL | ⬜ Ждёт dart_vault | Подключить dart_vault к `ISubjectRepository` / `IToolRepository` / `ISubjectSessionRepository` |
| TD-04 | — | MEDIUM | ⬜ Не начат | LocalFS без OS isolation — ProcContext не ограничен chroot |
| TD-07 | — | LOW | ⬜ Не начат | Нет quota service (IQuotaService — NoopImpl) |
| TD-09 | — | MEDIUM | ⬜ Не начат | `sandbox_bootstrap.dart` не инициализирует ISubjectRepository, IToolRepository, ISubjectSessionRepository |
| TD-13 | — | MEDIUM | ⬜ Не начат | LlmAgentExecutor.execute() жёстко привязан к OpenAI формату (executeStream уже через ILlmResponseAdapter, execute — нет) |
| TD-14 | — | MEDIUM | ⬜ Не начат | Нет health check polling — SubjectHealthStatus.checkHealth() есть, но нет scheduler |

---

## Закрытые долги (в архиве)

| ID | Что было | Как закрыто |
|---|---|---|
| TD-05 | Fake streaming | `executeStream` переписан на настоящий SSE через `INetContext.postStream()` |
| TD-06 | SubjectKind enum | `ISubjectExecutorRegistry` добавлен, dispatch через registry |
| TD-08 | IToolExecutorFactory/IToolHandlerRegistry/ISubjectExecutorRegistry не в AQPlatformContext | Добавлены в AQPlatformContext |
| TD-10 | SubjectToolExecutor._pools — статическая карта, не очищается | `ISubjectToolPoolManager` порт + `releaseForSession()` в `SubjectSession.dispose()` |
| TD-11 | SandboxResources.dispose() — пустой метод | Полная реализация: LIFO dispose через `_tracked` список |
| TD-12 | RunContext содержал живые ресурсы напрямую | RunContext делегирует к SandboxResources; геттеры fs/net/proc — только делегаты |

---

## Известные баги (сверено с кодом 2026-05-03)

| ID | Статус | Где | Реальная проблема | Фикс |
|---|---|---|---|---|
| B-01 | ✅ Закрыт | `LlmAgentExecutor` | `result.data?.toString()` → LLM получал Map вместо текста | `ToolOutput.textContent` + `result.textContent ?? result.data?.toString()` |
| B-02 | ✅ Закрыт | `ToolRuntime._truncate` | `_truncate` реализован (май 3), дефолт 8192 байт | — |
| B-03 | ✅ Закрыт | `GitRepoExecutor._executeStdio` | `entrypoint.split(' ')` ломал `python3 -c "..."` | `GitRepoSource.entrypoint: List<String>`, убран `split(' ')` |
| B-04 | ✅ Закрыт | `WarmPool` / `sandbox_05` | `echo "$script"` → brace expansion | `WarmPool.acquire()` возвращает `(handle, context, resources)`, файлы через `context.fsWrite` |
