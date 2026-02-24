# Async Sink

Non-blocking asynchronous decorator that wraps any sink with a dedicated queue and background thread. LunarLog's core is **synchronous by default** — use `AsyncSink` when you need non-blocking log delivery.

## Quick Start

```cpp
#include "lunar_log.hpp"
#include <lunar_log/sink/async_sink.hpp>

minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::AsyncSink<minta::FileSink>>("app.log");

logger.info("This is written asynchronously");
logger.flush();  // waits for the queue to drain
```

## How It Works

`AsyncSink<SinkType>` is a decorator that wraps any `ISink`-derived sink. When `write()` is called, the log entry is copied into a bounded queue. A background thread drains the queue and delivers entries to the inner sink.

This decouples slow sinks (file I/O, network) from the logging call site, preventing producers from blocking.

## Fluent Builder

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::TRACE)
    .writeTo<minta::AsyncSink<minta::FileSink>>("app.log")
    .writeTo<minta::ConsoleSink>()  // console remains synchronous
    .build();
```

## AsyncOptions

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `queueSize` | `size_t` | 8192 | Maximum entries in the bounded queue |
| `overflowPolicy` | `OverflowPolicy` | `DropNewest` | Behavior when the queue is full |
| `flushIntervalMs` | `size_t` | 0 (disabled) | Periodic flush interval in milliseconds |

```cpp
minta::AsyncOptions opts;
opts.queueSize = 4096;
opts.overflowPolicy = minta::OverflowPolicy::Block;
opts.flushIntervalMs = 1000;

logger.addSink<minta::AsyncSink<minta::FileSink>>(opts, std::string("app.log"));
```

## Overflow Policies

| Policy | Behavior |
|--------|----------|
| `OverflowPolicy::DropNewest` | Drop the new entry (default, no blocking) |
| `OverflowPolicy::DropOldest` | Remove the oldest entry from the queue to make room |
| `OverflowPolicy::Block` | Block the producer thread until space is available |

## Flush and Shutdown

- `logger.flush()` wakes the consumer and spin-waits until the queue is empty.
- The destructor stops the background thread, joins it, and drains any remaining entries synchronously. No entries are lost on clean shutdown.

## Order Guarantee

Entries from a single producer thread are delivered in FIFO order. Multiple producers have no cross-thread ordering guarantee beyond what the queue provides.

## Wrapping Any Sink

`AsyncSink` works with any sink type whose constructor arguments can be forwarded:

```cpp
// Async + FileSink
logger.addSink<minta::AsyncSink<minta::FileSink>>("app.log");

// Async + RollingFileSink
logger.addSink<minta::AsyncSink<minta::RollingFileSink>>(
    minta::RollingPolicy::size("app.log", 10 * 1024 * 1024).maxFiles(5));

// Async + ConsoleSink
logger.addSink<minta::AsyncSink<minta::ConsoleSink>>();
```

## Thread Safety

- `write()` is thread-safe (multiple producers can call concurrently).
- The background thread runs independently and processes entries serially.
- `flush()` is thread-safe but blocks the caller until the queue is drained.

## Platform Notes

- C++11 compatible (uses `std::thread`, `std::mutex`, `std::condition_variable`).
- Works on GCC, Clang, and MSVC.

## API Reference

### AsyncSink\<SinkType\>

| Method | Description |
|--------|-------------|
| `AsyncSink(Args&&...)` | Construct with default options; args forwarded to SinkType |
| `AsyncSink(AsyncOptions, Args&&...)` | Construct with custom options |
| `write(entry)` | Enqueue an entry for async delivery |
| `flush()` | Block until queue is empty |
| `innerSink()` | Access the wrapped sink (for testing) |

See also: [Batched Sink](Batched-Sink), [Getting Started](Getting-Started), [Thread Safety](Thread-Safety)
