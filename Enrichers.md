# Enrichers

Enrichers automatically attach metadata to every log entry. Register them once during logger configuration; they run on every entry in registration order, populating `LogEntry::customContext` before sinks see the entry.

Use enrichers for cross-cutting metadata that every log entry should carry — thread ID, process ID, hostname, service name, environment, build version — without passing it through every log call.

## Quick Start

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ConsoleSink>();
logger.addSink<minta::FileSink, minta::JsonFormatter>("app.json.log");

// Register enrichers before logging starts
logger.enrich(minta::Enrichers::threadId());
logger.enrich(minta::Enrichers::processId());
logger.enrich(minta::Enrichers::machineName());
logger.enrich(minta::Enrichers::property("service", "order-api"));
logger.enrich(minta::Enrichers::property("version", "2.1.0"));

logger.info("Application started");
// Every entry now carries threadId, processId, machine, service, version
```

## API Reference

### `void enrich(EnricherFn fn)`

Registers an enricher function. Enrichers are called in registration order on every log entry.

| Parameter | Type | Description |
|-----------|------|-------------|
| `fn` | `EnricherFn` (`std::function<void(LogEntry&)>`) | Function that modifies `LogEntry::customContext` |

**Throws:** `std::logic_error` if called after the first log entry has been emitted. All enrichers must be registered during logger configuration.

```cpp
logger.enrich(minta::Enrichers::threadId());
logger.enrich([](minta::LogEntry& entry) {
    entry.customContext["myKey"] = "myValue";
});
```

### `EnricherFn`

```cpp
using EnricherFn = std::function<void(LogEntry&)>;
```

The function receives a mutable reference to the `LogEntry` being constructed. Enrichers typically write to `entry.customContext` but may read any field (e.g., `entry.function` for the `caller()` enricher).

### `IEnricher` Interface

For users who prefer class-based (polymorphic) enrichers:

```cpp
class IEnricher {
public:
    virtual ~IEnricher() = default;
    virtual void enrich(LogEntry& entry) const = 0;
};
```

Wrap an `IEnricher` instance in an `EnricherFn` via a `shared_ptr` capture:

```cpp
class CorrelationEnricher : public minta::IEnricher {
public:
    void enrich(minta::LogEntry& entry) const override {
        entry.customContext["correlationId"] = generateId();
    }
};

auto enricher = std::make_shared<CorrelationEnricher>();
logger.enrich([enricher](minta::LogEntry& entry) {
    enricher->enrich(entry);
});
```

This pattern lets you share state across enricher invocations, swap implementations at registration time, or manage enricher lifetime via `shared_ptr`.

## Built-in Enrichers

All built-in enrichers live in the `minta::Enrichers` namespace. Each returns an `EnricherFn`.

### `Enrichers::threadId()`

Attaches the logging thread's ID as a string under the `"threadId"` key. Evaluates per entry — different threads produce different values.

```cpp
logger.enrich(minta::Enrichers::threadId());
// entry.customContext["threadId"] = "140735201286912"
```

The value is the `std::hash<std::thread::id>` of the calling thread's ID, converted to a decimal string.

### `Enrichers::processId()`

Attaches the current process ID under the `"processId"` key. **Cached at registration** — the PID is read once and reused (PID is constant for the process lifetime).

```cpp
logger.enrich(minta::Enrichers::processId());
// entry.customContext["processId"] = "12345"
```

Uses `getpid()` on POSIX, `GetCurrentProcessId()` on Windows.

### `Enrichers::machineName()`

Attaches the hostname under the `"machine"` key. **Cached at registration** — `gethostname()` is called once.

```cpp
logger.enrich(minta::Enrichers::machineName());
// entry.customContext["machine"] = "web-server-01"
```

Uses `gethostname()` on POSIX (buffer size 256), `GetComputerNameA()` on Windows. Falls back to empty string if the call fails.

### `Enrichers::environment()`

Attaches the deployment environment under the `"environment"` key. **Cached at registration.** Reads `$APP_ENV` first; if not set, falls back to `$ENVIRONMENT`. If neither is set, the value is an empty string.

```cpp
// export APP_ENV=production
logger.enrich(minta::Enrichers::environment());
// entry.customContext["environment"] = "production"
```

### `Enrichers::property(key, val)`

Attaches a static key-value pair. **Cached at registration** — the value is captured by copy and never re-evaluated.

```cpp
logger.enrich(minta::Enrichers::property("service", "auth-api"));
logger.enrich(minta::Enrichers::property("version", "2.1.0"));
// entry.customContext["service"] = "auth-api"
// entry.customContext["version"] = "2.1.0"
```

Use this for constants known at startup — service name, build version, region, etc.

### `Enrichers::fromEnv(envVar, key)`

Reads an environment variable at registration time and attaches it under the given key. **Cached at registration.** If the environment variable is not set, the value is an empty string.

```cpp
logger.enrich(minta::Enrichers::fromEnv("AWS_REGION", "region"));
// entry.customContext["region"] = "us-east-1"

logger.enrich(minta::Enrichers::fromEnv("HOME", "homeDir"));
// entry.customContext["homeDir"] = "/home/deploy"
```

### `Enrichers::caller()`

Attaches the source function name under the `"caller"` key. **Evaluates per entry.** Only sets the key if source location capture is enabled (`setCaptureSourceLocation(true)`) and the function name is non-empty.

```cpp
logger.setCaptureSourceLocation(true);
logger.enrich(minta::Enrichers::caller());

void handleRequest() {
    logger.info("Processing");
    // entry.customContext["caller"] = "handleRequest"
}
```

If source location capture is disabled, this enricher is a no-op (it does not set the key at all, rather than setting it to an empty string).

## Custom Enrichers

### Lambda Enricher

The simplest way to add custom metadata:

```cpp
logger.enrich([](minta::LogEntry& entry) {
    entry.customContext["correlationId"] = "corr-" + generateUUID();
});
```

### Stateful Lambda

Capture state for enrichers that need external data:

```cpp
auto config = loadConfig();
logger.enrich([config](minta::LogEntry& entry) {
    entry.customContext["datacenter"] = config.datacenter;
    entry.customContext["cluster"] = config.cluster;
});
```

### IEnricher Class

For complex enrichers with shared state or polymorphism:

```cpp
class RequestCountEnricher : public minta::IEnricher {
    std::atomic<uint64_t> count_{0};
public:
    void enrich(minta::LogEntry& entry) const override {
        entry.customContext["requestSeq"] = std::to_string(
            count_.fetch_add(1, std::memory_order_relaxed));
    }
};

auto counter = std::make_shared<RequestCountEnricher>();
logger.enrich([counter](minta::LogEntry& entry) {
    counter->enrich(entry);
});
```

## Execution Order

Enrichers run in **registration order**. If multiple enrichers write the same key, the last one wins:

```cpp
logger.enrich(minta::Enrichers::property("env", "default"));
logger.enrich(minta::Enrichers::environment());  // overwrites "env" if $APP_ENV is set
```

## Precedence Rules

When enrichers, global context (`setContext`), and scoped context (`LogScope`) set the same key, **explicit context always wins**:

```
enricher  <  setContext  <  scoped context (LogScope)
```

Enrichers run first and populate `entry.customContext`. Then, values from `setContext` and scoped context are merged in, overwriting any colliding keys:

```cpp
logger.enrich(minta::Enrichers::property("env", "from-enricher"));
logger.setContext("env", "from-setContext");

logger.info("Which env?");
// entry.customContext["env"] = "from-setContext"  ← setContext wins
```

```cpp
logger.enrich(minta::Enrichers::property("env", "from-enricher"));
{
    auto scope = logger.scope({{"env", "from-scope"}});
    logger.info("Which env?");
    // entry.customContext["env"] = "from-scope"  ← scope wins
}
logger.info("No scope");
// entry.customContext["env"] = "from-enricher"  ← enricher value restored
```

This design ensures enrichers provide sensible defaults that can be overridden per-request or per-operation.

## Performance

### Fast Path

When **no enrichers are registered**, LunarLog uses an O(1) move to transfer the context map into the log entry. There is zero overhead from the enricher system if you don't use it.

### Caching

Static enrichers (`property`, `fromEnv`, `machineName`, `environment`, `processId`) evaluate once at registration and store a captured value. Per-entry cost is a single `map::operator[]` assignment — no system calls, no allocations.

### Dynamic Enrichers

`threadId()` computes `std::hash<std::thread::id>` and `std::to_string` on each entry. `caller()` copies a string from the entry's source location. Both are lightweight.

### Enricher Execution Location

Enrichers run on the **producer thread** (the thread that calls the log method), not on the async consumer thread. This means:
- Thread-local data (`threadId()`) reflects the calling thread
- Enricher cost is paid by the logging thread, not the sink-writing thread

## Thread Safety

- `enrich()` must be called **before logging starts** (same constraint as `addSink()`). It is not thread-safe for concurrent registration.
- Enricher functions themselves are invoked from whichever thread calls the log method. Built-in enrichers are safe for concurrent use. Custom enrichers must be thread-safe if shared state is accessed.
- The enricher vector is immutable after configuration — no locking is needed during execution.

## Error Handling

### Throwing Enrichers

If an enricher throws an exception, the exception is **silently swallowed**. Logging never crashes the application due to an enricher failure. The entry continues processing with whatever context was set before the throw:

```cpp
logger.enrich([](minta::LogEntry& entry) {
    entry.customContext["safe"] = "ok";
});
logger.enrich([](minta::LogEntry& entry) {
    throw std::runtime_error("enricher bug");
});
logger.enrich([](minta::LogEntry& entry) {
    entry.customContext["after"] = "still runs";
});

logger.info("Test");
// entry has "safe"="ok" and "after"="still runs"
// The throwing enricher is skipped; remaining enrichers still execute
```

### Registration After Logging Started

Calling `enrich()` after the first log entry has been emitted throws `std::logic_error`:

```cpp
logger.info("First message");
logger.enrich(minta::Enrichers::threadId());  // throws std::logic_error
```

This matches the `addSink()` constraint — all configuration must happen before logging begins.

## Examples

### Service Metadata

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ConsoleSink>();
logger.addSink<minta::FileSink, minta::JsonFormatter>("service.json.log");

logger.enrich(minta::Enrichers::property("service", "payment-api"));
logger.enrich(minta::Enrichers::property("version", "3.2.0"));
logger.enrich(minta::Enrichers::machineName());
logger.enrich(minta::Enrichers::processId());
logger.enrich(minta::Enrichers::environment());

logger.info("Service ready on port {port}", "port", 8080);
```

JSON output:
```json
{
  "message": "Service ready on port 8080",
  "context": {
    "service": "payment-api",
    "version": "3.2.0",
    "machine": "web-server-01",
    "processId": "12345",
    "environment": "production"
  }
}
```

### Distributed Tracing Setup

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ConsoleSink>();
logger.addSink<minta::FileSink, minta::CompactJsonFormatter>("logs/app.jsonl");

// Static metadata
logger.enrich(minta::Enrichers::property("service", "order-api"));
logger.enrich(minta::Enrichers::property("version", "1.4.2"));
logger.enrich(minta::Enrichers::machineName());
logger.enrich(minta::Enrichers::environment());

// Per-request correlation via scoped context (overrides enrichers if needed)
void handleOrder(const OrderRequest& req) {
    auto scope = logger.scope({
        {"correlationId", req.correlationId},
        {"orderId", req.orderId}
    });
    logger.info("Processing order for {customer}", "customer", req.customer);
    // context: service, version, machine, environment (from enrichers)
    //        + correlationId, orderId (from scope — would override enrichers if keys collided)
}
```

### Combining All Built-in Enrichers

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE, false);
logger.addSink<minta::ConsoleSink>();
logger.addSink<minta::FileSink, minta::JsonFormatter>("full.json.log");

logger.enrich(minta::Enrichers::threadId());
logger.enrich(minta::Enrichers::processId());
logger.enrich(minta::Enrichers::machineName());
logger.enrich(minta::Enrichers::environment());
logger.enrich(minta::Enrichers::property("service", "auth-api"));
logger.enrich(minta::Enrichers::property("version", "2.1.0"));
logger.enrich(minta::Enrichers::caller());
logger.enrich(minta::Enrichers::fromEnv("AWS_REGION", "region"));

logger.setCaptureSourceLocation(true);

logger.info("User {name} logged in", "alice");
```

## FAQ

### When should I use enrichers vs `setContext`?

Use **enrichers** for metadata that is known at startup and applies to every log entry globally — service name, version, PID, hostname. Use **`setContext`** for metadata that changes at runtime — session ID, authenticated user, feature flags.

### When should I use enrichers vs `LogScope`?

Use **enrichers** for process-wide constants. Use **`LogScope`** for request-scoped or operation-scoped metadata that should be automatically cleaned up — request ID, transaction ID, correlation ID.

### Can I remove or replace an enricher after registration?

No. Once registered, enrichers are immutable. If you need dynamic metadata, use a lambda enricher that reads from a shared data source, or use `setContext` / `LogScope` instead.

### Do enrichers affect performance if I register many of them?

Each enricher adds one function call and one `map::operator[]` per log entry. Static enrichers (cached values) are extremely cheap. For most applications, even 10+ enrichers add negligible overhead. The fast path (zero enrichers) has zero cost.

### Why does `enrich()` throw after logging starts?

This matches the `addSink()` contract. The enricher vector is iterated without locking during log entry construction for maximum performance. Allowing mutation after logging starts would require synchronization on every log call.

---

See also: [API Reference — Enrichers](API-Reference#enrichers), [Context Capture](Context-Capture), [Scoped Context (LogScope)](Scoped-Context), [Cookbook](Cookbook)
