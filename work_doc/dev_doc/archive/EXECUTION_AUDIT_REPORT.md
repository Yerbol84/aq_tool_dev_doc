# EXECUTION AUDIT REPORT — AQ Platform
> Дата: 2026-05-02  
> Роль: Staff Engineer, Final Delivery Audit  
> База: POST_AUDIT_RESOLUTION_PLAN.md vs фактические изменения кода

---

## 1. План vs Реализация (mapping)

| ID | Задача плана | Статус | Отклонение |
|---|---|---|---|
| P-01 | AQPlatformContext zone-local DI | ✅ Частично | Только 8 из ~15 синглтонов делегируют к context |
| P-02 | Persistence через vault | ⚠️ Частично | Порты созданы, vault НЕ подключён — in-memory |
| P-03 | Session orphaned cleanup | ⚠️ Частично | `cleanupOrphanedSessions()` есть, но `dispose()` НЕ удаляет сессию из репо |
| P-04 | sendStream реализация | ⚠️ Частично | Не настоящий streaming — LLM ждёт полного ответа |
| P-05 | RunContext / SandboxResources | ⚠️ Частично | `RunContext` по-прежнему содержит живые ресурсы; `dispose()` пустой |
| P-06 | SubjectSessionPool | ✅ Реализован | Пул работает, но lifecycle не привязан к родительской сессии |
| P-07 | Tool output size contract | ✅ Реализован | Ключ `preview` вместо `_preview` из плана — minor |
| P-08 | GitRepoProvisioner lock | ✅ Реализован | `Future` вместо `Completer` — эквивалентно, лучше |
| P-09 | Docker HTTP API | ⚠️ Частично | `containerExec` не обрабатывает Docker multiplexed stream |
| P-10 | SubjectKind extensible | ⚠️ Частично | `SubjectKind` остался enum; registry добавлен поверх |
| P-11 | Integration тесты | ✅ Реализован | 4 теста, но `provision` не покрыт |
| P-12 | LocalFS sandbox escape | ❌ Не сделано | Не в scope реализации |
| P-13 | LLM response adapter | ❌ Не сделано | Не в scope реализации |
| P-14 | Health checks | ❌ Не сделано | Не в scope реализации |
| P-15 | Quota service | ❌ Не сделано | Не в scope реализации |

---

## 2. Статус задач

### ✅ Полностью реализовано (соответствует плану)
- **P-07** — `maxOutputBytes` в `ToolContract`, truncation в `ToolRuntime`. Работает.
- **P-08** — Per-key lock через `Map<String, Future>`. Механизм корректен.
- **P-11** — Integration тесты с `AQPlatformContext.run()` для изоляции.

### ⚠️ Реализовано с существенными отклонениями
- **P-01, P-02, P-03, P-04, P-05, P-06, P-09, P-10** — см. раздел 3.

### ❌ Не реализовано
- **P-12, P-13, P-14, P-15** — план относил их к Этапу 3-4. Не начаты.

---

## 3. Отклонения (Drift Analysis)

### P-01 — CRITICAL DRIFT
**План:** `Interface.instance` делегирует к `AQPlatformContext.current` для **всех** синглтонов. Старый `initialize()` остаётся для точки сборки.

**Факт:** Обновлены только 8 интерфейсов. `IToolExecutorFactory`, `IToolHandlerRegistry`, `ISubjectExecutorRegistry` — **не делегируют** к `AQPlatformContext`. Это означает что тесты с `AQPlatformContext.run()` не изолируют эти зависимости — они по-прежнему глобальные.

**Доказательство:** В integration тесте `IToolHandlerRegistry.initialize(toolRuntime)` и `IToolExecutorFactory.initialize(...)` вызываются **вне** `AQPlatformContext.run()` — глобальное состояние.

**Severity:** HIGH — цель P-01 (изоляция тестов, multi-tenant) не достигнута полностью.

---

### P-02 — ROOT CAUSE НЕ УСТРАНЁН
**План:** "Реализовать через vault в `aq_subject_registry`". Явно: `VaultSubjectRepository implements ISubjectRepository`.

**Факт:** Созданы `InMemorySubjectRepository` и `InMemoryToolRepository`. Vault не подключён. Перезапуск = потеря данных. Root cause (нет persistence) **не устранён**.

**Оправдание в коде:** `// TECH_DEBT(TD-01)` — зафиксировано, но план требовал vault, не in-memory.

**Severity:** CRITICAL — это была задача #1 по приоритету ("без этого нет продукта").

---

### P-03 — НЕПОЛНАЯ РЕАЛИЗАЦИЯ
**План:** "`SubjectSession.dispose()` должен удалять запись из репозитория."

**Факт:** `SubjectSession.dispose()` **не вызывает** `ISubjectSessionRepository.instance.delete(sessionId)`. Запись остаётся в репозитории навсегда после нормального завершения сессии. Orphaned cleanup при старте будет считать все завершённые сессии orphaned.

**Severity:** HIGH — логика orphaned cleanup сломана при нормальном flow.

---

### P-04 — INTENT DRIFT
**План:** "Реализовать streaming снизу вверх: `OpenAiCompatibleLlmHandler` → `executeStream()` через `http.Client.send()` + `StreamedResponse`."

**Факт:** `executeStream()` запускает обычный `execute()` (блокирующий LLM вызов), накапливает события в `StreamController`, затем эмитит их все разом. Это **не streaming** — это batch с имитацией stream API.

**Drift:** Цель была устранить UX проблему "пользователь ждёт 30 секунд без обратной связи". Реализация её **не устраняет** — пользователь по-прежнему ждёт полного ответа.

**Severity:** HIGH — симптом (UnimplementedError) убран, root cause (нет real-time chunks) остался.

---

### P-05 — STRUCTURAL DRIFT
**План:** "Разделить RunContext на два объекта. `RunContext` — только метаданные (без живых ресурсов). `SandboxResources` — живые ресурсы с `dispose()`."

**Факт 1:** `RunContext` **по-прежнему содержит** `fsRead`, `fsWrite`, `net`, `proc` — живые объекты. Value object не очищен.

**Факт 2:** `SandboxResources.dispose()` — **пустой метод**. Только устанавливает `_disposed = true`. Никакие ресурсы не закрываются.

**Drift:** Добавлен новый объект `SandboxResources` рядом с `RunContext`, но `RunContext` не изменён. Это не разделение — это дублирование. Проблема ownership не решена: ресурсы теперь хранятся в **двух местах** одновременно.

**Severity:** HIGH — архитектурная цель не достигнута. Добавлена сложность без пользы.

---

### P-06 — LIFECYCLE GAP
**План:** "`SubjectSessionPool` уничтожается при dispose родительской сессии."

**Факт:** `SubjectToolExecutor.disposeAll()` и `disposePool()` существуют, но **нигде не вызываются** при dispose родительской сессии. `SubjectSession.dispose()` не вызывает `SubjectToolExecutor.disposePool()`. Пулы живут вечно в статической карте `_pools`.

**Severity:** MEDIUM — memory leak при долгой работе сервиса.

---

### P-09 — CRITICAL BUG
**План:** "Создать `DockerClient` — тонкий HTTP клиент к Docker API."

**Факт:** `containerExec` использует Docker Attach API (`/exec/{id}/start`). Docker возвращает **multiplexed stream** (8-байтный header + payload для stdout/stderr). Реализация читает raw bytes как UTF-8 строку — **stdout и stderr смешаны с бинарными заголовками**. Вывод будет содержать мусор.

**Доказательство:** Docker API docs: "Stream format: When using the attach endpoint without TTY=true, Docker uses a multiplexed stream format." Код не демультиплексирует.

**Severity:** HIGH — `containerExec` возвращает некорректный вывод в production.

---

### P-10 — PARTIAL DRIFT
**План:** "Заменить enum на value object `SubjectKind { final String value; }` + `SubjectKinds` с константами."

**Факт:** `SubjectKind` остался enum. `ISubjectExecutorRegistry` добавлен поверх. Switch заменён на registry lookup. Это решает проблему расширяемости (новый kind = зарегистрировать executor), но **не устраняет** необходимость менять enum в `aq_schema` для добавления нового kind.

**Drift:** Половина решения. Marketplace по-прежнему требует изменения `aq_schema` для нового kind.

**Severity:** LOW — функциональность улучшена, но цель "не нужно менять aq_schema" не достигнута.

---

## 4. Качество реализации

### Хорошо
- P-07, P-08 — чистые, минимальные, правильные
- `AQPlatformContext` — правильный паттерн, хорошая документация
- `SubjectSessionPool` — корректная реализация acquire/release
- `DockerClient` — правильная архитектура (инжектируемый, тестируемый)
- Integration тесты — используют zone isolation правильно

### Проблемы
- **P-04 `executeStream`** — использует `StreamController` + `sub.onData(events.add)` + накопление в List, затем эмит. Это антипаттерн: зачем `StreamController` если всё равно ждём `await future`? Можно было просто `yield* Stream.fromIterable(events)` после `await`.
- **P-05 `SandboxResources`** — пустой `dispose()` с комментарием "TECH_DEBT" — это не реализация, это заглушка.
- **P-09 `containerExec`** — фундаментальная ошибка в обработке Docker API response.
- **P-06 `_pools` статическая карта** — глобальное состояние, не изолируется через `AQPlatformContext`.

---

## 5. Архитектурные последствия

### Новые нарушения DIP
- `ISubjectExecutorRegistry` не добавлен в `AQPlatformContext` — новый синглтон вне DI контейнера.
- `SubjectToolExecutor._pools` — статическая карта, не управляется через context.

### Деградация модульности
- `RunContext` теперь дублирует данные с `SandboxResources` — одни и те же `fsRead/fsWrite/net/proc` хранятся в двух объектах одновременно.

### Новые зависимости
- `aq_tools_example_app` теперь зависит от `SandboxResources` напрямую в примерах — `resources: SandboxResources()` как заглушка.

---

## 6. Root Cause Coverage

| P-ID | Root Cause из плана | Устранён? |
|---|---|---|
| P-01 | Синглтоны без scope → нет multi-tenant, тесты конфликтуют | ⚠️ Частично — 8/15 синглтонов |
| P-02 | Нет persistence → перезапуск = потеря данных | ❌ НЕ устранён — in-memory |
| P-03 | Сессия ephemeral → orphaned containers | ⚠️ Частично — cleanup есть, но dispose не удаляет |
| P-04 | HTTP клиент читает response целиком | ❌ НЕ устранён — по-прежнему блокирующий вызов |
| P-05 | RunContext = value object + живые ресурсы | ❌ НЕ устранён — RunContext не изменён |
| P-06 | Новая сессия на каждый tool call | ✅ Устранён — пул работает |
| P-07 | Нет output size contract | ✅ Устранён |
| P-08 | Нет lock при параллельном clone | ✅ Устранён |
| P-09 | docker CLI → нет structured errors | ⚠️ Частично — API используется, но exec сломан |
| P-10 | enum закрывает расширение | ⚠️ Частично — registry добавлен, enum остался |

---

## 7. Technical Debt

### Новый tech debt, появившийся при реализации

| ID | Описание | Оправдан? | Помечен? |
|---|---|---|---|
| NEW-01 | `SandboxResources.dispose()` — пустой метод | Нет | Да (TECH_DEBT) |
| NEW-02 | `IToolExecutorFactory`, `IToolHandlerRegistry`, `ISubjectExecutorRegistry` не в `AQPlatformContext` | Нет | Нет |
| NEW-03 | `SubjectToolExecutor._pools` — статическая карта, не очищается | Нет | Нет |
| NEW-04 | `SubjectSession.dispose()` не удаляет сессию из `ISubjectSessionRepository` | Нет | Нет |
| NEW-05 | `containerExec` — некорректная обработка Docker multiplexed stream | Нет | Нет |
| NEW-06 | `executeStream` — fake streaming (batch под stream API) | Да | Нет |

### Унаследованный tech debt из плана (TD-01..TD-08)
- TD-01, TD-02 — in-memory persistence — **не помечены в коде** как `// TECH_DEBT(TD-01)` везде где нужно
- TD-03 — закрыт (P-09)
- TD-05 — формально закрыт, но root cause остался (NEW-06)
- TD-06 — частично закрыт

---

## 8. Риски

### Критические (блокируют production)

**RISK-01: `containerExec` возвращает мусор**  
Docker multiplexed stream не демультиплексируется. Любой код использующий `handle.exec()` получает бинарные заголовки в stdout. `sandbox_05_warm_pool_parallel.dart` сломан в production.

**RISK-02: Orphaned sessions накапливаются**  
`SubjectSession.dispose()` не удаляет запись из `ISubjectSessionRepository`. При каждом нормальном завершении сессии запись остаётся. `cleanupOrphanedSessions()` при следующем старте попытается освободить уже освобождённые sandbox — ошибки при каждом рестарте.

**RISK-03: Persistence отсутствует**  
Перезапуск сервиса = потеря всех субъектов, инструментов, сессий. Это был CRITICAL приоритет в плане. Не реализован.

### Серьёзные

**RISK-04: `SubjectToolExecutor._pools` — memory leak**  
Пулы сессий никогда не освобождаются. При долгой работе сервиса с многими субъектами-как-tools — накопление сессий и sandbox.

**RISK-05: Тесты не полностью изолированы**  
`IToolHandlerRegistry` и `IToolExecutorFactory` инициализируются глобально вне `AQPlatformContext.run()`. Параллельные тесты будут конфликтовать.

**RISK-06: `SandboxResources` — ложное чувство безопасности**  
`dispose()` пустой. Разработчик видит `await resources.dispose()` и думает что ресурсы закрыты. Это не так.

---

## 9. Production Readiness

**Вердикт: НЕ ГОТОВО К PRODUCTION**

| Критерий | Статус |
|---|---|
| Persistence данных | ❌ Нет |
| Корректная работа Docker exec | ❌ Сломано |
| Session lifecycle корректен | ❌ Orphaned записи |
| Real-time streaming | ❌ Fake |
| Изоляция тестов | ⚠️ Частичная |
| Memory leaks | ⚠️ SubjectSessionPool |
| Все unit/integration тесты PASS | ✅ Да |
| Analyze чистый | ✅ Да |

Тесты проходят потому что они не тестируют Docker exec, не тестируют persistence через vault, не тестируют параллельные сессии.

---

## 10. Итоговый вердикт

### Что реально сделано хорошо
P-07, P-08 — точно по плану, без отклонений. P-11 — тесты написаны правильно с zone isolation. Архитектура `AQPlatformContext` и `DockerClient` — правильные решения.

### Главные проблемы

**1. P-02 — самая критичная задача плана не выполнена по существу.**  
Vault не подключён. "Создать порты" — это не "реализовать persistence". Порты были нужны как шаг к vault, не как конечная цель.

**2. P-04 — симптом убран, проблема осталась.**  
`UnimplementedError` заменён на fake streaming. Пользователь по-прежнему ждёт 30 секунд.

**3. P-05 — добавлена сложность без решения проблемы.**  
`RunContext` не изменён. `SandboxResources.dispose()` пустой. Ownership проблема не решена — теперь ресурсы дублируются в двух объектах.

**4. P-09 — критический баг в новом коде.**  
Docker multiplexed stream не обрабатывается. `containerExec` сломан.

**5. P-03 — неполная реализация создаёт новый баг.**  
Dispose не удаляет сессию → orphaned cleanup ломается при каждом рестарте.

### Оценка по критериям плана

| Критерий | Оценка |
|---|---|
| Задачи выполнены по плану | 3/10 полностью, 5/10 частично |
| Root causes устранены | 3/10 |
| Новый tech debt | Добавлен (6 новых позиций) |
| Архитектурная целостность | Нарушена (P-05 дублирование, P-01 неполный) |
| Production readiness | НЕ ГОТОВО |

**Требуется:** Исправить RISK-01 (Docker exec), RISK-02 (session dispose), RISK-04 (pool lifecycle) перед любым использованием в production. P-02 (vault) и P-04 (real streaming) — отдельные задачи с правильной оценкой сложности.
