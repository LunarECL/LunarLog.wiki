# Thread Safety

LunarLog is designed for concurrent use. This page documents the exact concurrency contract.

## The Rules

### 1. Add all sinks before logging

```cpp
minta::LunarLog logger(minta::LogLevel::INFO);
logger.addSink<minta::FileSink>("app.log");           // ✅ before first log
logger.addSink<minta::FileSink, minta::JsonFormatter>("app.json"); // ✅

logger.info("First log");

// logger.addSink<minta::FileSink>("late.log");  // ❌ throws std::logic_error
```

### 2. Logger must outlive all logging threads

```cpp
// ✅ CORRECT
{
    minta::LunarLog logger;
    std::thread t([&] { logger.info("from thread"); });
    t.join();  // thread done before logger destruction
}

// ❌ WRONG
{
    minta::LunarLog* logger = new minta::LunarLog();
    std::thread t([logger] { logger->info("from thread"); });
    delete logger;  // logger destroyed while thread might still be logging
    t.join();
}
```

### 3. ContextScope must not outlive the logger

```cpp
// ✅ CORRECT — scope inside logger lifetime
minta::LunarLog logger;
{
    minta::ContextScope scope(logger, "key", "val");
    logger.info("in scope");
}

// ❌ WRONG — logger destroyed before scope
// scope's destructor calls logger.clearContext() on a dead object
```

## What's Safe to Call Concurrently

These methods can be called from any thread at any time while logging is active:

| Method | Mechanism |
|--------|-----------|
| `trace()`, `debug()`, `info()`, `warn()`, `error()`, `fatal()`, `log()` | Core logging path |
| `setMinLevel()` / `getMinLevel()` | Atomic operation |
| `setCaptureSourceLocation()` / `getCaptureSourceLocation()` | Atomic operation |
| `setContext()` / `clearContext()` / `clearAllContext()` | Mutex-protected |
| `setFilter()` / `clearFilter()` | Mutex-protected |
| `addFilterRule()` / `clearFilterRules()` / `clearAllFilters()` | Mutex-protected |
| `setSinkLevel()` | Atomic per-sink |
| `setSinkFilter()` / `clearSinkFilter()` | Mutex-protected per-sink |
| `addSinkFilterRule()` / `clearSinkFilterRules()` / `clearAllSinkFilters()` | Mutex-protected per-sink |
| `setLocale()` / `getLocale()` | Mutex + atomic fast-path |
| `setSinkLocale()` | Mutex-protected in formatter |
| `setTemplateCacheSize()` | Mutex-protected |
| `flush()` | Safe to call anytime |

## What's NOT Safe After Logging Starts

| Method | Reason |
|--------|--------|
| `addSink<>()` | Throws `std::logic_error` |
| `addCustomSink()` | Throws `std::logic_error` |

## Internal Architecture

Understanding the threading model helps write correct code:

### Producer-Consumer Model

```
Thread 1 ──→ logger.info("...") ──→ [Entry created, formatted, written to sinks]
Thread 2 ──→ logger.warn("...") ──→ [Same path, concurrent]
Thread 3 ──→ logger.error("...") ──→ [Same path, concurrent]
```

Each log call:
1. Checks min level (atomic)
2. Creates `LogEntry` with timestamp, message, context snapshot
3. Acquires locale if set (mutex, skipped via atomic fast-path when no locale)
4. Passes entry through global filters
5. For each sink: checks per-sink filters, calls `sink->write(entry)`

### Filter Evaluation

Filters use a **copy-then-evaluate** pattern:

1. Acquire mutex, copy predicate + rules
2. Release mutex
3. Evaluate copies

This means slow predicates don't block filter changes from other threads.

### Context Snapshot

Context is copied at log time, not at write time:

```cpp
logger.setContext("key", "A");
logger.info("Log 1");         // context snapshot: {"key": "A"}
logger.setContext("key", "B");
logger.info("Log 2");         // context snapshot: {"key": "B"}
```

### Atomic Fast-Paths

Several features use `std::atomic<bool>` to skip mutex acquisition in the common case:

- **No context set** → skip context mutex
- **No locale set** → skip locale mutex
- **No global filters** → skip filter mutex
- **No per-sink filters** → skip per-sink filter mutex

This means the hot path for simple logging (no filters, no locale, no context) is essentially lock-free.

### Shared Locks (v1.29.2+)

On C++17, all hot-path mutexes use `std::shared_mutex` with `std::shared_lock` for read operations. This allows multiple threads to read concurrently (template cache lookups, context snapshots, filter evaluation) while config changes (setFilter, setLocale, etc.) take an exclusive lock. On C++11/14, these fall back to `std::mutex` transparently.

### LevelSwitch

`LevelSwitch` wraps `std::atomic<LogLevel>`. Both `get()` and `set()` use `memory_order_relaxed` — lock-free on all mainstream architectures. A `set()` on one thread becomes visible to `get()` on other threads without formal ordering guarantees but propagates within nanoseconds on x86 (TSO) and ARM (DMB on atomics). This is intentional: log-level changes are advisory, and occasional stale reads (a few extra or missed log entries at the boundary) are acceptable.

Multiple loggers can share a single `LevelSwitch` via `std::shared_ptr`. On every log call, `effectiveMinLevel()` reads from the switch if one is attached.

### ConfigWatcher

`ConfigWatcher` runs a background polling thread that checks file mtime at a configurable interval. Thread safety:

- `start()` and `stop()` are serialized via `m_lifecycleMutex` (a `std::mutex`). Calling `start()` multiple times is a safe no-op.
- `m_running` is `std::atomic<bool>` — `start()` uses `compare_exchange_strong` with `memory_order_acq_rel`, `stop()` uses `memory_order_release`, and the poll loop reads with `memory_order_acquire`/`memory_order_relaxed`.
- The watcher is started lazily on the first log call (via `ensureConfigWatcher()`), which uses double-checked locking with `m_watcherStarted` (atomic) and `m_watcherMutex`.
- Callbacks (`ApplyCallback`, `WarnCallback`) are invoked from the polling thread and must be thread-safe.

### SubLoggerSink

`SubLoggerSink` is thread-safe. All internal members (enrichers, filter rules, filter predicate, sub-sinks) are **immutable after construction** — set during the constructor and never modified. `write()` and `flush()` may be called concurrently from different threads. Each sub-sink is responsible for its own thread safety (all built-in sinks are thread-safe).

Enrichers operate on a cloned copy of the log entry, so they do not affect the parent pipeline or other concurrent sub-loggers.

## Patterns for Concurrent Logging

### Basic Multi-Threaded

```cpp
minta::LunarLog logger(minta::LogLevel::INFO);
logger.addSink<minta::FileSink>("app.log");

std::vector<std::thread> threads;
for (int i = 0; i < 10; i++) {
    threads.emplace_back([&logger, i] {
        for (int j = 0; j < 1000; j++) {
            logger.info("Thread {tid} iteration {iter}", "tid", i, "iter", j);
        }
    });
}

for (auto& t : threads) {
    t.join();
}
// Logger destroyed after all threads are done
```

### Per-Thread Context

```cpp
void workerThread(minta::LunarLog& logger, int threadId) {
    minta::ContextScope scope(logger, "thread_id", std::to_string(threadId));
    // All logs in this thread carry thread_id context
    logger.info("Worker started");
    // ... work ...
    logger.info("Worker done");
}
```

> **Note:** `setContext` is global — calling it from one thread affects all threads. Use `ContextScope` for per-thread context, but be aware that keys are shared globally. Use unique key names per thread if needed.

### Dynamic Level Adjustment

```cpp
// Signal handler or admin endpoint can safely change level
void onSignalUSR1(minta::LunarLog& logger) {
    if (logger.getMinLevel() == minta::LogLevel::INFO) {
        logger.setMinLevel(minta::LogLevel::DEBUG);
    } else {
        logger.setMinLevel(minta::LogLevel::INFO);
    }
}
```

## Common Mistakes

### ❌ Sharing Logger via Raw Pointer

```cpp
// Dangerous if ownership isn't clear
void startWorker(minta::LunarLog* logger) {
    std::thread([logger] {
        logger->info("working"); // who owns logger?
    }).detach(); // detach = can't guarantee logger lifetime
}
```

**Fix:** Use `std::shared_ptr` or ensure the logger outlives all threads.

### ❌ Adding Sinks After First Log

```cpp
logger.info("Started");
logger.addSink<minta::FileSink>("late.log"); // throws!
```

**Fix:** Add all sinks during initialization.

### ❌ Context Key Collision Across Threads

```cpp
// Thread 1
logger.setContext("user", "Alice");
// Thread 2
logger.setContext("user", "Bob");
// Now ALL logs say user=Bob!
```

**Fix:** Use thread-specific keys: `"user_thread1"`, `"user_thread2"`, or use `ContextScope` with caution.
