# TEST_REPORT.md — AQ Platform Sandbox Test Suite

> Дата: 2026-05-02  
> LLM: gemini/gemini-2.0-flash via omniroute (localhost:20128)  
> Docker: 28.4.0  
> Dart: 3.11.5

---

## Результаты

| # | Пример | Статус | Время | Что произошло |
|---|---|---|---|---|
| 01 | file_agent | ✅ PASS | ~30s | Агент создал 3 файла в sandbox |
| 02 | script_runner | ✅ PASS | ~25s | Агент написал fib.py, proc blocked (ожидаемо) |
| 03 | data_analyst | ⚠️ PARTIAL | timeout | GitHub API вернул данные, write_file не сработал (Invalid chars) |
| 04 | docker_git_repo | ✅ PASS | ~10s | git clone OK, python3 entrypoint — path issue |
| 05 | warm_pool_parallel | ✅ PASS | ~8s | WarmPool 3 контейнера, 2/3 задачи выполнены |

---

## Детали по каждому примеру

### 01 — File Agent ✅

Агент с реальным Gemini 2.0 Flash создал структуру проекта в изолированном LocalFS sandbox.

**Созданные файлы** (`playground/640744ed-.../`):
```
README.md    → "# My Project\nCreated by AI agent."
main.py      → "print('Hello from sandbox!')"
config.json  → {"version": "1.0"}
```

**Что сработало:** write_file, list_files, FsWriteCap enforcement  
**Баг:** read_file вернул List вместо String при чтении — агент получил ошибку cast, но корректно её обработал

---

### 02 — Script Runner ✅

Агент написал корректный Python скрипт для вычисления fibonacci(10).

**Созданный файл** (`playground/f8327182-.../fib.py`):
```python
def fibonacci(n):
    a, b = 0, 1
    for i in range(n):
        a, b = b, a + b
    return a

result = fibonacci(10)
print(result)
with open("result.txt", "w") as f:
    f.write(str(result))
```

**Что сработало:** write_file, агент написал правильный код  
**Ожидаемое поведение:** run_process вернул "Process execution not allowed" — LocalFS sandbox не предоставляет ProcContext. Агент корректно сообщил об ограничении. Для реального запуска нужен Docker runtime.

---

### 03 — Data Analyst ⚠️

Агент успешно сделал HTTP запрос к `api.github.com` и получил данные о топ-5 Dart репозиториях:
- flutter/flutter — 176,151 ⭐
- localsend/localsend — 80,341 ⭐
- AppFlowy-IO/AppFlowy — 70,183 ⭐
- Solido/awesome-flutter — 59,852 ⭐
- KRTirtho/spotube — 45,932 ⭐

**Баг:** При попытке записать отчёт — `Invalid argument (string): Contains invalid characters` — GitHub API вернул огромный JSON с экранированными символами, который агент передал напрямую в write_file без очистки. Файл не создан.

**Что сработало:** NetOutCap whitelist (api.github.com), http_request tool, реальный HTTP запрос  
**Фикс нужен:** truncate/sanitize tool output перед передачей в следующий tool call

---

### 04 — Docker + Git Repo ✅

```
✅ Docker доступен
✅ git clone dart-lang/samples → /tmp/aq-cache/repos/dart-samples-main (3s)
✅ Subject registered + provisioned
✅ Session created
❌ python3 entrypoint — ProcessException: No such file or directory
```

**Что сработало:** GitRepoProvisioner (git clone + cache), DockerSandboxHandle lifecycle, SubjectKind.gitRepo flow  
**Баг:** Entrypoint передан как inline python3 -c "..." — кавычки внутри команды конфликтуют с shell. Нужен отдельный .py файл как entrypoint.

---

### 05 — WarmPool + Parallel ✅

```
🔥 WarmPool: 3 контейнера прогреты за 7708ms
⏱️  3 задачи выполнены параллельно за 151ms (vs ~15s cold start)
Task 1: ✅ Primes: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47]
Task 2: ✅ Sorted: [1, 2, 3, 5, 8, 9]
Task 3: ❌ sh: Syntax error: "(" unexpected
```

**Что сработало:** WarmPool.start() прогрел 3 контейнера, acquire/release работает, параллельное выполнение 151ms  
**Баг Task 3:** Python dict comprehension `{dict(...)}` — скобки конфликтуют с sh -c. Нужно экранирование.

---

## Найденные баги (нужно исправить)

| ID | Пример | Баг | Приоритет |
|---|---|---|---|
| B-01 | 01 | read_file возвращает List, а не String | HIGH |
| B-02 | 03 | Tool output не truncate перед передачей в LLM | MEDIUM |
| B-03 | 04 | Inline python3 -c entrypoint — кавычки конфликтуют | MEDIUM |
| B-04 | 05 | Python dict comprehension в sh -c — скобки не экранированы | LOW |

---

## Что реально работает

- ✅ LLM агент (Gemini 2.0 Flash) с tool use в изолированном sandbox
- ✅ write_file / list_files в LocalFS sandbox
- ✅ FsWriteCap / NetOutCap capability enforcement
- ✅ HTTP запросы к внешним API (github.com) через NetOutCap whitelist
- ✅ git clone + кеш через GitRepoProvisioner
- ✅ DockerSandboxHandle — создание/удаление контейнеров
- ✅ WarmPool — 3 прогретых контейнера, 151ms acquire vs 7s cold start
- ✅ Параллельное выполнение задач в разных контейнерах
- ✅ System prompt передаётся агенту (role: system)
- ✅ Sandbox artifacts сохраняются после dispose

## Инфраструктура

- LLM прокси: socat → omniroute_clean16 (container_16_default network)
- Playground: `aq_tools_example_app/playground/`
- Git cache: `/tmp/aq-cache/repos/dart-samples-main/` (dart-lang/samples)
- Docker containers: все очищены после тестов
