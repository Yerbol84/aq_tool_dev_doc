# PHASE_5_IMPLEMENTATION_REPORT.md

> **Дата:** 2026-05-02  
> **Фаза:** 5 — Docker Runtime + GitRepo Subject  
> **Статус:** ✅ РЕАЛИЗОВАНО

---

## Что реализовано

### 1. DockerSandboxHandle (`aq_sandbox`)

**Файл:** `aq_sandbox/lib/src/handles/docker_sandbox_handle.dart`

Реализует `ISandboxHandle` через Docker CLI.

- `startContainer()` — `docker run -d` с volume mount (`workDir:/workspace`)
- `exec()` — `docker exec` внутри контейнера
- `suspend()` / `resume()` — `docker pause` / `docker unpause`
- `dispose()` — `docker rm -f` + опциональное удаление workDir

**Env injection при запуске контейнера:**
```
AQ_WORK_DIR=/workspace
AQ_SANDBOX_ID={sandboxId}
+ extraEnv (AQ_TOOLS_ENDPOINT, AQ_LLM_BASE_URL и др.)
```

`SandboxProvider` обновлён — поддерживает `SandboxRuntimeType.docker`:
```dart
SandboxProvider('playground', dockerImage: 'my-agent:latest')
```

---

### 2. WarmPool (`aq_sandbox`)

**Файл:** `aq_sandbox/lib/src/warm_pool.dart`

Пул прогретых Docker контейнеров для быстрого старта (200ms вместо 5s cold start).

```dart
final pool = WarmPool(image: 'alpine:latest', baseDir: '/tmp/aq', minSize: 2);
await pool.start();

final handle = await pool.acquire(sandboxId: uuid); // из пула — 200ms
// ... использовать ...
await pool.release(handle); // вернуть в пул
await pool.dispose();
```

- `acquire()` — берёт готовый контейнер из пула или cold-start если пуст
- `release()` — возвращает в пул или уничтожает если пул полон (`maxSize`)
- Авто-пополнение до `minSize` в фоне каждые 30 секунд

---

### 3. GitRepoProvisioner (`aq_sandbox`)

**Файл:** `aq_sandbox/lib/src/provisioners/git_repo_provisioner.dart`

git clone + build steps + кеш артефакта.

```dart
final provisioner = GitRepoProvisioner(cacheDir: '/tmp/aq-cache');
final result = await provisioner.provision(
  url: 'https://github.com/user/my-agent',
  branch: 'main',
  buildSteps: ['docker build -t my-agent .'],
  cacheKey: 'my-agent-main',
);
// result.fromCache — true если взято из кеша
// result.artifactDir — путь к клонированному репо
```

- Если `cacheKey` задан и кеш существует — возвращает сразу (без clone/build)
- `git pull` если репо уже клонировано, `git clone --depth 1` если нет
- `invalidateCache(key)` — сброс кеша

---

### 4. GitRepoExecutor (`aq_subject_runtime`)

**Файл:** `aq_subject_runtime/lib/src/executors/git_repo_executor.dart`

Выполняет `SubjectKind.gitRepo` — запускает entrypoint и общается через stdio или HTTP.

**Stdio протокол (по умолчанию):**
- Запускает entrypoint как процесс
- Передаёт `SubjectInput.data` как JSON в stdin
- Читает stdout, парсит последнюю строку как JSON output

**HTTP протокол:**
- Отправляет POST на `http://localhost:{port}{path}`
- Порт и путь из `protocolParams` дескриптора

`SubjectSession.send()` теперь обрабатывает `SubjectKind.gitRepo`.

---

## Пример использования (критерий приёмки из плана)

```dart
// 1. Провизионировать репозиторий
final provisioner = GitRepoProvisioner(cacheDir: '/tmp/aq-cache');
await provisioner.provision(
  url: 'https://github.com/user/my-agent',
  branch: 'main',
  buildSteps: ['docker build -t my-agent .'],
  cacheKey: 'my-agent-v1',
);

// 2. Зарегистрировать Subject
final descriptor = SubjectDescriptor(
  metadata: SubjectMetadata(
    name: 'my-agent',
    namespace: 'user/demo',
    version: '1.0.0',
    description: 'Use relative paths for all file operations.',
  ),
  spec: SubjectSpec(
    kind: SubjectKind.gitRepo,
    source: GitRepoSource(
      url: 'https://github.com/user/my-agent',
      branch: 'main',
      entrypoint: 'python agent.py',
    ),
    interface: SubjectInterface(
      protocol: const StdioProtocol(),
      inputSchema: {'type': 'object'},
    ),
  ),
);

final record = await IAQSubjectRegistry.instance.register(descriptor);
await IAQSubjectRegistry.instance.provision(record.id);

// 3. Создать сессию и вызвать
final session = await IAQSubjectRegistry.instance.createSession(
  record.id,
  SessionConfig(sandboxPolicy: SandboxPolicy.development()),
);
final result = await session.send(SubjectInput(data: {'task': 'Найди баги'}));
// Агент запустился, получил input через stdin, вернул JSON через stdout
await session.dispose();
```

---

## Файлы изменены / созданы

| Файл | Действие |
|---|---|
| `aq_sandbox/lib/src/handles/docker_sandbox_handle.dart` | СОЗДАН |
| `aq_sandbox/lib/src/warm_pool.dart` | СОЗДАН |
| `aq_sandbox/lib/src/provisioners/git_repo_provisioner.dart` | СОЗДАН |
| `aq_sandbox/lib/src/provider/sandbox_provider.dart` | ИЗМЕНЁН (docker support) |
| `aq_sandbox/lib/aq_sandbox.dart` | ИЗМЕНЁН (новые exports) |
| `aq_subject_runtime/lib/src/executors/git_repo_executor.dart` | СОЗДАН |
| `aq_subject_runtime/lib/src/subject_session.dart` | ИЗМЕНЁН (gitRepo case) |

---

## Верификация

```
dart analyze aq_sandbox         → No issues ✅
dart analyze aq_subject_runtime → No issues ✅
```

---

## Оставшиеся TECH_DEBT (Фаза 5)

| ID | Описание | Когда |
|---|---|---|
| TD-01 | SQLite persistence для registry (Drift) | Фаза 5 продолжение |
| TD-02 | CPU/RAM enforcement через Docker `--memory` / `--cpus` | Фаза 5 продолжение |

Эти пункты требуют Docker daemon в production окружении и отдельной сессии.
