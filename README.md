<div align="center">

# 👁️ WatchFlow

**An asynchronous, rule-driven file watcher and automation engine for Linux, written in modern C++20.**

Watch a directory with `inotify`, match events against declarative rules, and run actions
(move, copy, compress, execute, notify) on a thread pool, without ever blocking the event listener.

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Linux-FCC624?logo=linux&logoColor=black)
![Sanitizers](https://img.shields.io/badge/TSan%20%7C%20ASan%20%7C%20UBSan-clean-success)
![License](https://img.shields.io/badge/license-MIT-green)

[Quick Start](#-quick-start) · [Architecture](#-architecture) · [Configuration](#-configuration) · [Benchmarks](#-performance) · [Testing](#-testing)

</div>

---

## 📖 Table of Contents

- [Why WatchFlow?](#-why-watchflow)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Architecture](#-architecture)
- [Concurrency Design](#-concurrency-design)
- [Configuration](#-configuration)
- [Rules Reference](#-rules-reference)
- [Testing](#-testing)
- [Performance](#-performance)
- [Project Structure](#-project-structure)
- [Security Notes](#-security-notes)
- [Limitations & Roadmap](#-limitations--roadmap)
- [License](#-license)

---

## 💡 Why WatchFlow?

Most small file-automation scripts do their work **inside** the event callback. While a large
copy or `gzip` runs, the watcher stops reading events, and under bursts the kernel queue
overflows and events are dropped.

WatchFlow splits the job in two:

| Responsibility | Thread | Does |
|---|---|---|
| **Listen** | inotify thread | Receives events, deduplicates, matches rules, enqueues tasks. **Never performs file I/O.** |
| **Work** | N worker threads | Pops tasks and performs the actual copy / move / compress / execute / notify. |

The result is a listener that stays responsive under load, with backpressure, retries, and a
graceful shutdown that drains pending work.

---

## ✨ Features

**Event handling**
- Event-driven, no polling or sleep loops: `eventfd` + `poll()` wakes instantly on stop
- `IN_CLOSE_WRITE` handling to avoid processing partially written files
- Duplicate-event deduplication via a configurable debounce window
- `IN_Q_OVERFLOW` recovery by rescanning the directory

**Execution engine**
- Configurable **thread pool** (`workers`)
- **Bounded, thread-safe task queue** with backpressure (`queue_capacity`)
- **Per-file locking** so conflicting operations on the same file never run concurrently
- **Retry logic** for transient failures (`maxRetries`)
- Task lifecycle tracking: `Pending → Running → (Retrying →) Completed / Failed`
- Per-task logging with queue wait time and execution duration
- **Graceful shutdown**: drains the queue, then joins workers
- Execution summary on exit (executed / succeeded / failed / retried / average latency)

**Rules and actions**
- Matchers: `extension`, `regex`, `size_gt`, `size_lt`, `size_eq`
- Actions: `move`, `copy`, `compress`, `execute`, `notify`
- Duplicate handling for move/copy: `overwrite`, `rename`, or `skip`
- Optional `wait_until_complete` stability check before move/copy (great for in-progress downloads)

**Configuration**
- YAML-style config (`.yml` / `.yaml`)
- Legacy pipe-delimited `.conf` format still supported

**Engineering**
- Thread-safe `ConsoleLogger` and `FileLogger`
- Strategy + Factory patterns for actions and matchers (easy to extend)
- Test suite plus ThreadSanitizer, AddressSanitizer and UBSan workflows

---

## 🚀 Quick Start

### Requirements

- Linux (inotify is a Linux kernel interface)
- GCC or Clang with C++20 support
- CMake 3.20+
- `gzip` for the `compress` action
- `notify-send` (`libnotify-bin`) for the `notify` action

```bash
sudo apt update
sudo apt install build-essential cmake gzip libnotify-bin
```

### Build

```bash
git clone https://github.com/NamanBharsakale/WatchFlow.git
cd WatchFlow

cmake -S . -B build
cmake --build build
```

### Run the demo

```bash
mkdir -p sandbox output/pdfs
./build/watchflow examples/watchflow.conf
```

In a second terminal:

```bash
touch sandbox/report.pdf
```

The demo rule copies it to `output/pdfs/report.pdf`. Stop WatchFlow with `Ctrl+C`; it drains
the task queue before exiting and prints an execution summary.

### Usage

```bash
./build/watchflow <config-file>

./build/watchflow examples/watchflow.conf   # legacy .conf
./build/watchflow downloads-sort.yml        # YAML config
```

---

## 🏗️ Architecture

### Pipeline

```mermaid
flowchart LR
    A[Linux inotify] --> B[InotifyFileWatcher]
    B -->|FileEvent| C[RuleEngine.match]
    C -->|matched rules| D[Task creation]
    D --> E[(TaskQueue<br/>bounded, thread-safe)]
    E --> F[ThreadPool<br/>N workers]
    F --> G[TaskExecutor]
    G --> H[Copy / Move / Compress /<br/>Execute / Notify]
    H --> I[ConsoleLogger / FileLogger]
```

### Before vs. after

**Before (synchronous):** the callback blocked on file I/O, so the watcher stopped listening.

```text
inotify thread
    └─ callback(FileEvent)
          ├─ logger.log(event)
          ├─ engine.onEvent(event)       ← BLOCKS here
          │     └─ rule.execute(event)   ← file I/O inside callback
          └─ fileLogger.logResult()
```

**After (asynchronous):** the listener only matches and enqueues; workers do the I/O.

```text
inotify thread                   Worker threads (N)
    └─ callback(FileEvent)             │
          ├─ logger.log(event)         │
          ├─ engine.match(event)       │
          └─ for each matched rule:    │
                createTask()           │
                taskQueue.push()  ──→  taskQueue.pop()
                                       └─ taskExecutor.execute(task)
                                             └─ action->execute(event)
                                                   (file I/O happens here)
```

### Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running: worker pops task
    Running --> Completed: success
    Running --> Retrying: transient failure
    Retrying --> Running: retry (≤ maxRetries)
    Retrying --> Failed: retries exhausted
    Running --> Failed: permanent failure
    Completed --> [*]
    Failed --> [*]
```

### Components

| Component | Responsibility |
|---|---|
| `InotifyFileWatcher` | Receives inotify events, deduplicates, invokes the callback. Never performs file I/O. |
| `RuleEngine::match()` | Returns matched rules **without** executing their actions. |
| `Task` | Carries all metadata for one automation operation. |
| `TaskQueue` | Thread-safe bounded producer/consumer queue. |
| `ThreadPool` | Fixed pool of worker threads consuming from the `TaskQueue`. |
| `TaskExecutor` | Runs tasks through `IAction` implementations; handles retries, per-file locking, and logging. |
| `CommandFactory` | Builds a `shared_ptr<IAction>` from config strings. |
| `IAction` / `ICommand` | Strategy interface implemented by Copy, Move, Compress, Execute and Notification actions. |
| `ConsoleLogger` / `FileLogger` | Thread-safe loggers. |

---

## 🔒 Concurrency Design

### `TaskQueue`
- A single `std::mutex` protects all queue state.
- `cvNotEmpty_`: consumers wait here when the queue is empty.
- `cvNotFull_`: producers wait here when the queue is at capacity (**backpressure**).
- `shutdown()` sets a flag and calls `notify_all()` on both condition variables, waking every waiter.
- No busy-waiting anywhere.

### `TaskExecutor` per-file locking
- A `std::unordered_map<std::string, std::shared_ptr<std::mutex>>` maps file paths to locks.
- Before executing, a worker acquires that file's mutex, so two workers can't run conflicting
  operations (e.g. copy + compress) on the same file at once.
- The map's own mutex (`fileLocksMutex_`) is held **only** for lookup/insert, never during file I/O.

### `InotifyFileWatcher`
- Uses `eventfd` + `poll()` instead of a sleep loop.
- `stop()` writes to the eventfd, immediately waking `poll()`; the watcher thread joins cleanly.

---

## ⚙️ Configuration

WatchFlow accepts a YAML-style config (recommended) or the legacy `.conf` format.

### YAML example

```yaml
watch: /home/naman/Downloads
log_file: /home/naman/Music/WatchFlow/logs/downloads.log
duplicates: rename
workers: 4            # optional, default: hardware_concurrency
queue_capacity: 500   # optional, default: 1000

wait_until_complete:
  enabled: true
  stable_for_ms: 1500
  timeout_ms: 60000

rules:
  - name: Images
    events: [created, moved]
    matcher: extension
    extensions: [jpg, jpeg, png, gif, webp, bmp, svg]
    action: move
    destination: /home/naman/Pictures

  - name: PDFs
    events: [created, moved]
    matcher: extension
    extensions: [pdf]
    action: move
    destination: /home/naman/Documents/PDF
```

### Top-level options

| Field | Type | Default | Description |
|---|---|---|---|
| `watch` | path | none (required) | Directory to watch (one per process, non-recursive). |
| `log_file` | path | none | File that receives log output. |
| `duplicates` | `overwrite` \| `rename` \| `skip` | none | What to do when a move/copy destination already exists. |
| `workers` | int | `hardware_concurrency` (min 2) | Number of worker threads. |
| `queue_capacity` | int | `1000` | Max pending tasks; producers block when full. |
| `wait_until_complete.enabled` | bool | none | Wait for a file to stop changing before move/copy. |
| `wait_until_complete.stable_for_ms` | int | none | File must be unchanged for this long to count as stable. |
| `wait_until_complete.timeout_ms` | int | none | Give up waiting after this long. |

### Legacy `.conf` format

```text
WATCH|./sandbox
LOG|./logs/watchflow.log
DUPLICATES|rename
WORKERS|4
QUEUE_CAPACITY|500
WAIT_UNTIL_COMPLETE|true|1500|60000

RULE|Copy PDFs|CREATED|REGEX|.*\.pdf|COPY|./output/pdfs
RULE|Move PDFs|MOVED|EXT|pdf|MOVE|./output/pdfs
RULE|Compress large files|MODIFIED|SIZE_GT|1048576|COMPRESS|.gz
RULE|Notify PDFs|CREATED|REGEX|.*\.pdf|NOTIFY|New PDF: {file}
```

Rule line shape: `RULE|<name>|<EVENT>|<MATCHER>|<matcher-arg>|<ACTION>|<action-arg>`

---

## 📜 Rules Reference

### Matchers

| Matcher | Matches when… | Example |
|---|---|---|
| `extension` | file extension is in the list | `extensions: [pdf, png]` |
| `regex` | file name matches the regular expression | `.*\.pdf` |
| `size_gt` | file size (bytes) is greater than N | `1048576` |
| `size_lt` | file size (bytes) is less than N | `1024` |
| `size_eq` | file size (bytes) equals N | `0` |

### Actions

| Action | What it does | Argument |
|---|---|---|
| `move` | Moves the file to a destination directory | destination path |
| `copy` | Copies the file to a destination directory | destination path |
| `compress` | Compresses the file with `gzip` | suffix, e.g. `.gz` |
| `execute` | Runs a shell command (`{file}` is substituted) | command string |
| `notify` | Sends a desktop notification via `notify-send` | message, `{file}` supported |

### Events

`created`, `moved`, and `modified` (legacy: `CREATED`, `MOVED`, `MODIFIED`).

---

## 🧪 Testing

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

Run suites individually:

```bash
./build/tests/test_task_queue       # push/pop, concurrent producers/consumers, backpressure, shutdown
./build/tests/test_thread_pool      # worker distribution, exception isolation
./build/tests/test_task_executor    # command integration, per-file sync, retry logic
./build/tests/test_watcher          # debounce deduplication, rescan recovery
./build/tests/test_async_execution  # end-to-end: delay speedup, full pipeline
```

### What's covered

| Test | Verifies |
|---|---|
| `test_task_queue` | Basic push/pop, 4-producer × 4-consumer concurrent correctness, bounded backpressure, timed push, graceful shutdown waking all waiters |
| `test_thread_pool` | 40 tasks distributed across 4 workers, per-worker counts, an exception in one task does not kill other workers |
| `test_task_executor` | `CopyCommand` integration via `CommandFactory`, per-file mutex prevents concurrent conflicts on the same file, transient retry succeeds, permanent failure marks task `Failed` |
| `test_watcher` | 5 rapid writes debounced to ≤ 2 events; `rescanDirectory()` finds all 3 pre-existing files |
| `test_async_execution` | 8 tasks with a 50 ms delay finish in ~100 ms on 4 workers (vs ~400 ms sequential); full pipeline: inotify → match → queue → workers → copy |

### Sanitizers

**ThreadSanitizer** (data races):

```bash
cmake -S . -B build-tsan -DCMAKE_CXX_FLAGS="-fsanitize=thread -g"
cmake --build build-tsan
./build-tsan/tests/test_task_queue
./build-tsan/tests/test_thread_pool
./build-tsan/tests/test_task_executor
```

**AddressSanitizer + UBSan** (memory errors, undefined behavior):

```bash
cmake -S . -B build-asan -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -g"
cmake --build build-asan
ctest --test-dir build-asan --output-on-failure
```

---

## 📈 Performance

```bash
./build/tests/benchmark_sync_vs_async [file_count] [worker_count]
# default: 100 files, 4 workers
./build/tests/benchmark_sync_vs_async 200 8
```

### Results: 100 files × 2 rules (Copy + Compress), 4 workers

| Metric | Synchronous | Asynchronous |
|---|---|---|
| Files processed | 100 | 100 |
| Automation tasks | 200 | 200 |
| Failed tasks | 0 | 0 |
| Total execution time | 444 ms | **136 ms** |
| Throughput | 450 tasks/s | **1,471 tasks/s** |
| Avg queue wait time | N/A | 67.72 ms |
| **Speedup** | 1.00× (baseline) | **3.26×** |

**Worker utilization** (balanced):

| Worker | Tasks | Share |
|---|---|---|
| #0 | 54 | 27.0% |
| #1 | 46 | 23.0% |
| #2 | 48 | 24.0% |
| #3 | 52 | 26.0% |

> Measured on the author's machine with real file copy + `gzip` operations and **no artificial
> delays**. Your numbers will vary with CPU, disk, and file sizes.

---

## 🗂️ Project Structure

```text
WatchFlow/
├── CMakeLists.txt
├── README.md
├── downloads-sort.yml
├── downloads-sort.conf
├── docs/
│   └── INSTRUCTIONS.md
├── examples/
│   └── watchflow.conf
├── include/watchflow/
│   ├── Watcher.hpp / RuleEngine.hpp / Task.hpp
│   ├── TaskQueue.hpp / ThreadPool.hpp / TaskExecutor.hpp   (convenience re-exports)
│   ├── action/
│   │   ├── IAction.hpp
│   │   ├── CommandFactory.hpp
│   │   ├── CopyAction.hpp
│   │   ├── MoveAction.hpp
│   │   ├── CompressAction.hpp
│   │   ├── ExecuteAction.hpp
│   │   ├── NotificationAction.hpp
│   │   └── FileActionUtils.hpp
│   ├── async/
│   │   ├── Task.hpp
│   │   ├── TaskQueue.hpp
│   │   ├── TaskExecutor.hpp
│   │   └── ThreadPool.hpp
│   ├── config/
│   │   └── ConfigManager.hpp
│   ├── core/
│   │   └── FileEvent.hpp
│   ├── logging/
│   │   ├── ConsoleLogger.hpp
│   │   └── FileLogger.hpp
│   ├── matcher/
│   │   ├── IMatcher.hpp
│   │   ├── ExtensionMatcher.hpp
│   │   ├── RegexMatcher.hpp
│   │   └── FileSizeMatcher.hpp
│   ├── rule/
│   │   ├── Rule.hpp
│   │   └── RuleEngine.hpp
│   └── watcher/
│       ├── IFileWatcher.hpp
│       └── InotifyFileWatcher.hpp
├── src/
│   ├── main.cpp
│   ├── action/  async/  config/  core/
│   ├── logging/  matcher/  rule/  watcher/
└── tests/
    ├── CMakeLists.txt
    ├── test_task_queue.cpp
    ├── test_thread_pool.cpp
    ├── test_task_executor.cpp
    ├── test_watcher.cpp
    ├── test_async_execution.cpp
    └── benchmark.cpp
```

### Extending WatchFlow

- **New action:** implement `IAction`, then register it in `CommandFactory`.
- **New matcher:** implement `IMatcher` and wire it into the config parser.

---

## 🛡️ Security Notes

`execute` uses `std::system`, so it can run **any command** available to the user running WatchFlow.

- Only run trusted config files.
- Quote `{file}` in shell commands when paths may contain spaces.
- Don't use WatchFlow as a hardened multi-user automation service.
- Prefer the native `move` and `copy` actions over shell commands for file sorting.

---

## 🧭 Limitations & Roadmap

**Current limitations**
- One watched directory per process; no recursive watching yet
- Linux only (inotify)
- YAML subset: not a full YAML parser, only the documented shape is supported
- `waitUntilFileStable()` blocks a worker thread while polling; very long downloads may warrant a dedicated stability-check thread
- No persistent job store: queued tasks are lost on crash or kill
- No systemd installer or GUI

**Roadmap**
- [ ] Priority-ordered queue (the `Task` priority field exists; swap to `std::priority_queue`)
- [ ] Periodic pruning of the per-file lock map (it currently grows indefinitely)
- [ ] Recursive directory watching
- [ ] Persistent task journal for crash recovery
- [ ] systemd unit and daemon mode
- [ ] Config hot-reload

---

## 📄 License

Released under the [MIT License](LICENSE).