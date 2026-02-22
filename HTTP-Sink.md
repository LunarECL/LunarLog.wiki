# HTTP Sink

Batched HTTP sink that sends log entries as JSONL (newline-delimited JSON) via HTTP POST.

## Quick Start

```cpp
#include "lunar_log.hpp"
#include <lunar_log/sink/http_sink.hpp>

minta::HttpSinkOptions opts("http://localhost:8080/api/logs");
opts.setHeader("Authorization", "Bearer my-token")
    .setBatchSize(50)
    .setFlushIntervalMs(5000);

minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::HttpSink>(opts);

logger.info("Application started");
logger.flush();
```

## How It Works

`HttpSink` extends `BatchedSink`. Log entries are buffered and flushed as batches. Each batch is formatted as JSONL using `CompactJsonFormatter` and sent via HTTP POST.

**Transport strategy:**
- `http://` on POSIX: raw TCP socket with HTTP/1.1
- `https://` on POSIX: curl subprocess fallback
- Windows: WinHTTP API

## HttpSinkOptions

```cpp
minta::HttpSinkOptions opts("https://logs.example.com/ingest");
opts.setHeader("Authorization", "Bearer token123")
    .setHeader("X-Service", "my-app")
    .setContentType("application/x-ndjson")
    .setTimeoutMs(15000)
    .setBatchSize(100)
    .setFlushIntervalMs(3000)
    .setMaxRetries(5)
    .setMaxQueueSize(50000)
    .setVerifySsl(true);
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | `string` | (required) | HTTP/HTTPS endpoint URL |
| `contentType` | `string` | `"application/json"` | Content-Type header value |
| `headers` | `map<string,string>` | empty | Custom HTTP headers |
| `timeoutMs` | `size_t` | 10000 | Connection and request timeout |
| `verifySsl` | `bool` | `true` | Verify SSL certificates (HTTPS) |
| `batchSize` | `size_t` | 50 | Entries per batch |
| `flushIntervalMs` | `size_t` | 5000 | Periodic flush interval |
| `maxRetries` | `size_t` | 3 | Retry count on HTTP failure |
| `retryDelayMs` | `size_t` | 1000 | Delay between retry attempts |
| `maxQueueSize` | `size_t` | 10000 | Maximum buffered entries |

## Payload Format

Each batch is sent as JSONL (one Compact JSON log entry per line):

```
{"@t":"2026-02-19T12:00:00.000Z","@mt":"User {name} logged in","name":"alice"}
{"@t":"2026-02-19T12:00:01.000Z","@l":"WRN","@mt":"Disk usage at {pct}%","pct":"85"}
```

## Service Integration Examples

### Datadog

```cpp
minta::HttpSinkOptions opts("https://http-intake.logs.datadoghq.com/api/v2/logs");
opts.setHeader("DD-API-KEY", "your-api-key")
    .setContentType("application/json")
    .setBatchSize(100)
    .setFlushIntervalMs(5000);
```

### Elasticsearch / OpenSearch

```cpp
minta::HttpSinkOptions opts("http://localhost:9200/logs/_bulk");
opts.setContentType("application/x-ndjson")
    .setBatchSize(200);
```

### Custom Endpoint

```cpp
minta::HttpSinkOptions opts("http://internal-log-collector:8080/v1/logs");
opts.setHeader("X-API-Key", "secret")
    .setHeader("X-Source", "my-service")
    .setMaxRetries(5)
    .setTimeoutMs(30000);
```

## Retry and Error Handling

HttpSink inherits retry behavior from `BatchedSink`:

1. On HTTP POST failure, `onBatchError()` logs to stderr.
2. The batch is retried up to `maxRetries` times with `retryDelayMs` between attempts.
3. After all retries fail, the batch is dropped.

## Fluent Builder

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::HttpSink>(
        minta::HttpSinkOptions("http://localhost:8080/logs")
            .setBatchSize(50)
            .setHeader("Authorization", "Bearer token"))
    .writeTo<minta::ConsoleSink>()
    .build();
```

## Thread Safety

- `write()` is thread-safe (inherited from BatchedSink).
- HTTP POST calls are serialized through the BatchedSink flush mechanism.

## Platform Notes

- C++11 compatible.
- POSIX: uses raw sockets for HTTP, curl for HTTPS.
- Windows: uses WinHTTP API.
- HTTPS on POSIX requires `curl` to be available in `PATH`.

## API Reference

### HttpSink

| Method | Description |
|--------|-------------|
| `HttpSink(HttpSinkOptions)` | Construct with options |
| `write(entry)` | Buffer an entry (inherited from BatchedSink) |
| `flush()` | Force flush (inherited from BatchedSink) |

See also: [Batched Sink](Batched-Sink), [Compact JSON Formatter](Compact-JSON-Formatter), [Getting Started](Getting-Started)
