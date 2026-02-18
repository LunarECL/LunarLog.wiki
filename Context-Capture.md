# Context Capture

Attach key-value metadata to every log entry without passing it through each log call.

## Global Context

Set context that persists across all subsequent log entries:

```cpp
logger.setContext("session_id", "abc123");
logger.setContext("user_id", "user_42");

logger.info("Request received");
// LogEntry::customContext = {"session_id": "abc123", "user_id": "user_42"}

logger.info("Processing order");
// Same context attached automatically
```

### Removing Context

```cpp
logger.clearContext("session_id"); // remove one key
logger.clearAllContext();          // remove everything
```

### Overwriting

Setting the same key again overwrites:

```cpp
logger.setContext("phase", "init");
logger.info("Phase: init");

logger.setContext("phase", "running");
logger.info("Phase: running");
```

## Scoped Context (ContextScope)

RAII helper that sets context on construction and removes it on destruction:

```cpp
void handleRequest(minta::LunarLog& logger, const std::string& reqId) {
    minta::ContextScope scope(logger, "request_id", reqId);

    logger.info("Start processing");
    // context: {"request_id": "req-456"}

    doWork(logger);
    // context still includes request_id

    logger.info("Done");
    // context still includes request_id
}
// ContextScope destructor removes "request_id" here
```

### Nested Scopes

Scopes can be nested. Each scope manages its own key:

```cpp
minta::ContextScope outer(logger, "transaction", "tx-001");

{
    minta::ContextScope inner(logger, "step", "validate");
    logger.info("Validating");
    // context: {"transaction": "tx-001", "step": "validate"}
}
// "step" removed here

logger.info("Continuing");
// context: {"transaction": "tx-001"}
```

### Warning: Scope Lifetime

`ContextScope` holds a **reference** to the logger. The logger must outlive the scope:

```cpp
// ❌ WRONG — logger destroyed before scope
minta::ContextScope* scope;
{
    minta::LunarLog logger;
    scope = new minta::ContextScope(logger, "key", "val");
}
// scope still alive but logger is dead → undefined behavior

// ✅ CORRECT — scope destroyed before logger
minta::LunarLog logger;
{
    minta::ContextScope scope(logger, "key", "val");
    logger.info("safe");
}
```

## RAII Scoped Context (LogScope)

`LogScope` is a more powerful alternative to `ContextScope` — supports multiple keys, nesting with shadowing, move semantics, and post-construction `add()`:

```cpp
{
    auto scope = logger.scope({{"requestId", "req-001"}, {"userId", "u-42"}});
    scope.add("role", "admin");
    logger.info("Processing");
    // context: {requestId=req-001, userId=u-42, role=admin}
}
// all three keys removed
```

**Key differences from ContextScope:**
- Multiple keys per scope (initializer list + `add()`)
- Thread-wide (not per-logger) — all loggers on the same thread see the same scopes
- Inner scopes shadow outer scopes for duplicate keys
- Move-only (supports returning from functions)

See **[Scoped Context (LogScope)](Scoped-Context)** for the full guide.

## Context in Structured Output

### JSON

```cpp
logger.setContext("service", "auth");
logger.setContext("version", "2.1.0");
logger.info("Login attempt for {user}", "user", "Alice");
```

```json
{
  "message": "Login attempt for Alice",
  "properties": {"user": "Alice"},
  "context": {
    "service": "auth",
    "version": "2.1.0"
  }
}
```

### XML

```xml
<log level="INFO" timestamp="...">
  <message>Login attempt for Alice</message>
  <context>
    <entry key="service">auth</entry>
    <entry key="version">2.1.0</entry>
  </context>
</log>
```

### Human-Readable

Context is included when present:

```
[2026-02-17 12:00:00.000] [INFO] Login attempt for Alice [service=auth, version=2.1.0]
```

## Context with Filtering

Context values can be used in DSL filter rules:

```cpp
logger.setContext("env", "production");
logger.addFilterRule("context env == 'production'");
logger.addFilterRule("context has 'request_id'");
```

And in predicate filters:

```cpp
logger.setFilter([](const minta::LogEntry& entry) {
    return entry.customContext.count("important") > 0;
});
```

## Thread Safety

`setContext()`, `clearContext()`, and `clearAllContext()` are all thread-safe. They can be called concurrently with logging from other threads.

Context is snapshotted at log time — changes after a log call don't affect entries already in flight.

## Common Patterns

### Request Tracing

```cpp
void handleHttp(minta::LunarLog& logger, const Request& req) {
    minta::ContextScope scope(logger, "request_id", req.id);
    logger.info("Received {method} {path}", "method", req.method, "path", req.path);

    auto result = processRequest(req);

    logger.info("Response: {status}", "status", result.status);
}
```

### Service Identification

```cpp
// Set once at startup
logger.setContext("service", "payment-api");
logger.setContext("host", hostname());
logger.setContext("version", "3.2.1");

// Every log entry now carries service metadata
logger.info("Processing payment {id}", "id", paymentId);
```

### Feature Flags

```cpp
if (featureEnabled("new_checkout")) {
    minta::ContextScope scope(logger, "feature", "new_checkout");
    newCheckoutFlow(logger);
}
```

## See Also

- **[Enrichers](Enrichers)** — auto-attach metadata (thread ID, PID, hostname, etc.) to every entry without manual `setContext` calls
- **[Scoped Context (LogScope)](Scoped-Context)** — RAII multi-key scoped context with nesting and shadowing

> **Precedence:** When enrichers, `setContext`, and scoped context set the same key, explicit context wins: enricher < `setContext` < scoped context. See [Enrichers — Precedence Rules](Enrichers#precedence-rules).
```
