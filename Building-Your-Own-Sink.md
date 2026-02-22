# Building Your Own Sink

This tutorial shows four implementation patterns based on actual sink interfaces in LunarLog:

- `ISink`, `BaseSink`: `include/lunar_log/sink/sink_interface.hpp`
- `BatchedSink`: `include/lunar_log/sink/batched_sink.hpp`
- `AsyncSink`: `include/lunar_log/sink/async_sink.hpp`

## Step 1) Minimal sink: implement `ISink::write()` directly

Use this when you want full control and very small abstraction overhead.

```cpp
#include <lunar_log/sink/sink_interface.hpp>
#include <cstdio>

class StderrSink : public minta::ISink {
public:
    void write(const minta::LogEntry& entry) override {
        std::fprintf(stderr, "[%s] %s\n",
                     minta::getLevelString(entry.level),
                     entry.message.c_str());
    }

    void flush() override {
        std::fflush(stderr);
    }
};
```

Usage:

```cpp
minta::LunarLog logger;
logger.addCustomSink(std::unique_ptr<minta::ISink>(new StderrSink()));
```

## Step 2) Reuse `BaseSink`: formatter + transport separation

`BaseSink::write()` already does:

1. `formatter()->format(entry)`
2. `transport()->write(formatted)`

So custom sinks can focus on construction/configuration.

```cpp
#include <lunar_log/sink/sink_interface.hpp>
#include <lunar_log/formatter/json_formatter.hpp>
#include <lunar_log/transport/file_transport.hpp>

class JsonFileBaseSink : public minta::BaseSink {
public:
    explicit JsonFileBaseSink(const std::string& path) {
        setFormatter(minta::detail::make_unique<minta::JsonFormatter>());
        setTransport(minta::detail::make_unique<minta::FileTransport>(path));
    }
};
```

If you prefer, you can also keep sink type generic and choose formatter via logger APIs (`addSink<Sink, Formatter>()`).

## Step 3) Extend `BatchedSink` for bulk/network delivery

`BatchedSink` buffers entries and calls `writeBatch(...)` with retry/timer support.

```cpp
#include <lunar_log/sink/batched_sink.hpp>

class MyBulkSink : public minta::BatchedSink {
public:
    explicit MyBulkSink(const minta::BatchOptions& opts)
        : minta::BatchedSink(opts) {}

    ~MyBulkSink() {
        // Required by BatchedSink contract
        stopAndFlush();
    }

protected:
    void writeBatch(const std::vector<const minta::LogEntry*>& batch) override {
        // Send as one payload to DB / HTTP / queue
        // (implementation-specific)
    }

    void onBatchError(const std::exception& e, size_t retryCount) override {
        (void)e;
        (void)retryCount;
        // optional metrics / diagnostics
    }
};
```

Key points from the actual interface:

- `writeBatch()` is the extension point.
- Retry behavior and interval come from `BatchOptions`.
- Subclass destructors should call `stopAndFlush()`.

## Step 4) Wrap any sink with `AsyncSink<YourSink>`

When producers must avoid blocking on sink I/O, decorate your sink with `AsyncSink`.

```cpp
#include <lunar_log/sink/async_sink.hpp>
#include <lunar_log/sink/file_sink.hpp>

minta::AsyncOptions opts;
opts.queueSize = 8192;
opts.overflowPolicy = minta::OverflowPolicy::DropNewest;
opts.flushIntervalMs = 0;

minta::LunarLog logger;
logger.addSink<minta::AsyncSink<minta::FileSink>>(opts, "app.log");
```

You can apply the same pattern to custom sink types:

```cpp
logger.addSink<minta::AsyncSink<MyBulkSink>>(opts, batchOpts);
```

## Design checklist

- Pick `ISink` when you need raw control.
- Pick `BaseSink` when formatter/transport composition is enough.
- Pick `BatchedSink` when destination prefers bulk writes.
- Wrap with `AsyncSink` when producer latency matters.

See also: [Custom Sinks & Formatters](Custom-Sinks-and-Formatters), [Batched Sink](Batched-Sink), [Async Sink](Async-Sink).
