# Batched Sink

Abstract base class for sinks that buffer log entries and deliver them in batches.

## Quick Start

```cpp
#include "lunar_log.hpp"
#include <lunar_log/sink/batched_sink.hpp>

class MyNetworkSink : public minta::BatchedSink {
public:
    MyNetworkSink()
        : minta::BatchedSink(minta::BatchOptions().setBatchSize(50).setFlushIntervalMs(3000))
    {}

protected:
    void writeBatch(const std::vector<const minta::LogEntry*>& batch) override {
        // Send batch over the network
    }
};
```

## How It Works

`BatchedSink` extends `ISink` and buffers incoming log entries. A flush is triggered when:

1. The buffer reaches `batchSize_` entries, or
2. The periodic timer fires (every `flushIntervalMs_` milliseconds), or
3. `flush()` is called explicitly, or
4. The destructor runs.

Subclasses implement `writeBatch()` to process a batch of entry pointers. The base class handles buffering, timing, and retry logic.

## BatchOptions

All setters return `*this` for fluent chaining:

```cpp
minta::BatchOptions opts;
opts.setBatchSize(200)
    .setFlushIntervalMs(5000)
    .setMaxQueueSize(50000)
    .setMaxRetries(5)
    .setRetryDelayMs(2000);
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `batchSize_` | `size_t` | 100 | Flush when buffer reaches this size |
| `flushIntervalMs_` | `size_t` | 5000 | Periodic flush interval (0 = disabled) |
| `maxQueueSize_` | `size_t` | 10000 | Maximum buffered entries before dropping |
| `maxRetries_` | `size_t` | 3 | Retry count on `writeBatch` failure |
| `retryDelayMs_` | `size_t` | 100 | Delay between retries |

## Implementing a Custom Batched Sink

Override `writeBatch()` and optionally `onFlush()` and `onBatchError()`:

```cpp
class DatabaseSink : public minta::BatchedSink {
public:
    DatabaseSink(const std::string& connStr)
        : minta::BatchedSink(minta::BatchOptions().setBatchSize(100))
        , m_connStr(connStr) {}

protected:
    void writeBatch(const std::vector<const minta::LogEntry*>& batch) override {
        // Insert batch into database
        for (size_t i = 0; i < batch.size(); ++i) {
            // batch[i]->message, batch[i]->level, etc.
        }
    }

    void onFlush() override {
        // Called after successful flush
    }

    void onBatchError(const std::exception& e, size_t retryCount) override {
        std::cerr << "DB error (retry " << retryCount << "): " << e.what() << std::endl;
    }

private:
    std::string m_connStr;
};
```

## Retry Behavior

When `writeBatch()` throws a `std::exception`:

1. `onBatchError(e, attempt)` is called.
2. The sink sleeps for `retryDelayMs_` milliseconds.
3. `writeBatch()` is retried up to `maxRetries_` times.
4. If all retries fail, the buffer is cleared (entries are dropped to avoid infinite loops).

Non-`std::exception` throws are not retried.

## Shutdown

The destructor stops the timer thread and flushes any remaining buffered entries. Entries buffered at destruction time are delivered via a final `writeBatch()` call.

## Thread Safety

- `write()` is thread-safe (protected by internal mutex).
- The timer thread acquires the buffer lock before flushing.
- `writeBatch()` is called under the buffer lock — keep it fast to avoid blocking producers.

## Platform Notes

- C++11 compatible.
- Works on GCC, Clang, and MSVC.

## API Reference

### BatchedSink (abstract)

| Method | Description |
|--------|-------------|
| `BatchedSink(BatchOptions)` | Construct with options |
| `write(entry)` | Buffer an entry (final, not overridable) |
| `flush()` | Force flush all buffered entries |
| `options()` | Access current BatchOptions |

### Protected Hooks

| Method | Description |
|--------|-------------|
| `writeBatch(batch)` | Virtual hook — process a batch of entry pointers (base default drops/discards batch) |
| `onFlush()` | Called after successful batch delivery |
| `onBatchError(e, retryCount)` | Called when writeBatch throws |

See also: [HTTP Sink](HTTP-Sink), [Async Sink](Async-Sink), [Custom Sinks & Formatters](Custom-Sinks-and-Formatters)
