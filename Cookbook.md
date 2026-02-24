# Cookbook

Real-world recipes for common logging scenarios.

## Web Server Logging

```cpp
#include "lunar_log.hpp"

minta::LunarLog logger(minta::LogLevel::INFO, false);

void setupLogging() {
    // Console: human-readable for development
    logger.addSink<minta::ConsoleSink>();

    // JSON file: for log aggregation (ELK, Splunk, etc.)
    logger.addSink<minta::FileSink, minta::JsonFormatter>("access.json");

    // Error file: errors only
    logger.addSink<minta::FileSink>("errors.log");
    logger.setSinkLevel(2, minta::LogLevel::ERROR);

    // Service metadata
    logger.setContext("service", "web-api");
    logger.setContext("version", APP_VERSION);
    logger.setCaptureSourceLocation(true);
}

void handleRequest(const Request& req, Response& res) {
    minta::ContextScope scope(logger, "request_id", req.id);

    logger.info("Received {method} {path}", "method", req.method, "path", req.path);

    try {
        auto result = processRequest(req);
        res.status = 200;
        logger.info("Response {status} in {ms}ms",
                     "status", 200, "ms", result.durationMs);
    } catch (const std::exception& e) {
        res.status = 500;
        logger.error("Request failed: {error}", "error", e.what());
    }
}
```

## Microservice with Multi-Format Output

```cpp
minta::LunarLog logger(minta::LogLevel::DEBUG, false);

// Console for local dev
logger.addSink<minta::ConsoleSink>();

// JSON for Elasticsearch
logger.addSink<minta::FileSink, minta::JsonFormatter>("service.json");
logger.setSinkLevel(1, minta::LogLevel::INFO); // JSON: INFO+ only

// XML for legacy compliance system
logger.addSink<minta::FileSink, minta::XmlFormatter>("audit.xml");
logger.setSinkLevel(2, minta::LogLevel::WARN); // XML: WARN+ only

// Debug log: everything
logger.addSink<minta::FileSink>("debug.log");

logger.setContext("service", "payment-processor");
logger.setContext("region", "us-east-1");
```

## Multi-Region Logging with Locale

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.setLocale("en_US");

// English reports
logger.addSink<minta::FileSink>("report_en.log");

// German reports
logger.addSink<minta::FileSink>("report_de.log");
logger.setSinkLocale(1, "de_DE");

// Japanese reports
logger.addSink<minta::FileSink>("report_ja.log");
logger.setSinkLocale(2, "ja_JP");

logger.info("Revenue: {amount:n}, Date: {date:D}",
            "amount", 1234567.89, "date", 1705312245);
// report_en.log: Revenue: 1,234,567.89, Date: Monday, January 15, 2024
// report_de.log: Revenue: 1.234.567,89, Date: Montag, Januar 15, 2024
// report_ja.log: Revenue: 1,234,567.89, Date: 月曜日, 1月 15, 2024
```

## Debug-Only Logging

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE);

#ifdef NDEBUG
    // Release build: INFO+ only, suppress noisy templates
    logger.setMinLevel(minta::LogLevel::INFO);
    logger.addFilterRule("not template contains 'cache'");
    logger.addFilterRule("not template contains 'heartbeat'");
#endif

logger.trace("Cache lookup: {key}", "key", "user:42");  // only in debug builds
logger.info("Server started on port {port}", "port", 8080);  // always
```

## Structured Logging for Log Aggregation

Optimized for Seq, Elasticsearch, Splunk, etc.:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::FileSink, minta::JsonFormatter>("structured.json");
logger.setCaptureSourceLocation(true);
logger.setTemplateCacheSize(512); // many unique templates

// Use @ operator for typed properties
logger.info("Order {@orderId} placed by {username} for {@amount}",
            "orderId", 12345, "username", "alice", "amount", 99.99);
```

JSON output:
```json
{
  "messageTemplate": "Order {@orderId} placed by {username} for {@amount}",
  "templateHash": "f1a2b3c4",
  "properties": {
    "orderId": 12345,
    "username": "alice",
    "amount": 99.99
  }
}
```

Group by `templateHash` → "How many orders were placed?" Count by `templateHash`.

## Sensitive Data Protection

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);

// General log: filter out sensitive entries
logger.addSink<minta::FileSink>("general.log");
logger.setSinkFilter(0, [](const minta::LogEntry& entry) {
    return entry.customContext.count("pii") == 0 &&
           entry.message.find("password") == std::string::npos;
});

// Audit log: encrypted/restricted access, gets everything
logger.addSink<minta::FileSink, minta::JsonFormatter>("audit.json");

// Mark sensitive operations
{
    minta::ContextScope pii(logger, "pii", "true");
    logger.info("User {email} updated password", "email", email);
    // → Only goes to audit.json, not general.log
}
```

## Health Check Suppression

```cpp
// Suppress noisy health check logs
logger.addFilterRule("not template contains 'health'");
logger.addFilterRule("not template contains '/ping'");
logger.addFilterRule("not template contains 'heartbeat'");

// These are now silently dropped
logger.info("Health check from {ip}", "ip", "10.0.0.1");

// Real traffic still logged
logger.info("User {name} logged in", "name", "Alice");
```

## Testing with Logging

```cpp
class TestSink : public minta::ISink {
public:
    TestSink() {
        setFormatter(minta::detail::make_unique<minta::HumanReadableFormatter>());
    }

    void write(const minta::LogEntry& entry) override {
        entries.push_back(entry.message);
    }

    std::vector<std::string> entries;
};

TEST(MyTest, LogsCorrectMessage) {
    minta::LunarLog logger(minta::LogLevel::TRACE, false);
    auto sinkPtr = new TestSink();
    auto sink = std::unique_ptr<TestSink>(sinkPtr);
    logger.addCustomSink(std::move(sink));

    logger.info("Hello {name}", "name", "test");

    ASSERT_EQ(sinkPtr->entries.size(), 1);
    EXPECT_EQ(sinkPtr->entries[0].message, "Hello test");
    EXPECT_EQ(sinkPtr->entries[0].templateStr, "Hello {name}");
}
```

## Conditional Logging Pattern

```cpp
// Expensive string building — only do it if level is active
if (logger.getMinLevel() <= minta::LogLevel::DEBUG) {
    std::string dump = buildExpensiveDebugDump();
    logger.debug("State dump: {dump}", "dump", dump);
}
```

## Startup/Shutdown Logging

```cpp
int main() {
    minta::LunarLog logger(minta::LogLevel::INFO);
    logger.addSink<minta::FileSink>("app.log");
    logger.setContext("pid", std::to_string(getpid()));

    logger.info("Application starting, version {ver}", "ver", "2.1.0");

    try {
        Application app(logger);
        app.run();
    } catch (const std::exception& e) {
        logger.fatal("Unhandled exception: {error}", "error", e.what());
    }

    logger.info("Application shutting down");
    // logger destructor calls flush()
    return 0;
}
```

## Logging Exceptions with Full Context

Attach exceptions to log calls for structured exception data across all formatters. Nested exceptions are unwound automatically:

```cpp
void riskyDatabaseQuery() {
    throw std::runtime_error("connection refused: host=db-01 port=5432");
}

void serviceLayer() {
    try {
        riskyDatabaseQuery();
    } catch (...) {
        std::throw_with_nested(std::logic_error("DB layer failed"));
    }
}

void handleRequest(minta::LunarLog& logger, const Request& req) {
    auto scope = logger.scope({{"requestId", req.id}});

    try {
        serviceLayer();
    } catch (const std::exception& ex) {
        // Exception + message template — structured formatters get both
        logger.error(ex, "Request failed for endpoint {path}", "path", req.path);
    }
}
```

Human-readable output:
```
[2026-02-18 12:00:00.000] [ERROR] Request failed for endpoint /api/users {requestId=req-001}
  std::logic_error: DB layer failed
  --- std::runtime_error: connection refused: host=db-01 port=5432
```

JSON output includes a structured `"exception"` object:
```json
{
  "message": "Request failed for endpoint /api/users",
  "exception": {
    "type": "std::logic_error",
    "message": "DB layer failed",
    "chain": "std::runtime_error: connection refused: host=db-01 port=5432"
  }
}
```

For quick error logging without a custom message, use the exception-only overload:

```cpp
try {
    riskyOperation();
} catch (const std::exception& ex) {
    logger.error(ex);  // message = ex.what()
}
```

See [Exception Attachment](Exception-Attachment) for full documentation.

## Named Sinks with Tag Routing

Route different message categories to dedicated log files using named sinks and tags:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);

// Named sinks for different concerns
logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::FileSink>(minta::named("auth"), "auth.log");
logger.addSink<minta::FileSink>(minta::named("perf"), "perf.log");
logger.addSink<minta::FileSink, minta::JsonFormatter>(minta::named("analytics"), "analytics.json");

// Route by tags
logger.sink("auth").only("auth").only("security");
logger.sink("perf").only("perf").only("db");
logger.sink("analytics").except("health").except("debug");

// Messages route automatically
logger.info("[auth] User {name} logged in", "alice");        // → console, auth, analytics
logger.info("[perf][db] Query took {ms}ms", 250);            // → console, perf, analytics
logger.info("[health] Heartbeat OK");                         // → console only
logger.warn("[auth][security] Brute force from {ip}", "x");  // → console, auth, analytics
```

## Separate Audit Trail with Named Sinks

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);

logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::FileSink, minta::JsonFormatter>(minta::named("audit"), "audit.json");
logger.addSink<minta::FileSink>(minta::named("app"), "app.log");

// Audit sink only gets audit-tagged messages
logger.sink("audit").only("audit");
// App sink gets everything except noisy health checks
logger.sink("app").except("health");

logger.info("[audit] User {user} deleted record {id}", "admin", "REC-789");
logger.info("[health] System OK");
logger.info("Normal application log");
```

## Request Tracing with LogScope

Use `LogScope` for automatic context injection and cleanup across request handling:

```cpp
void handleRequest(minta::LunarLog& logger, const Request& req) {
    auto scope = logger.scope({
        {"requestId", req.id},
        {"method", req.method},
        {"clientIp", req.ip}
    });

    logger.info("Request received for {path}", "path", req.path);

    try {
        auto result = process(req);
        scope.add("status", std::to_string(result.status));
        logger.info("Response sent in {ms}ms", "ms", result.durationMs);
    } catch (const std::exception& e) {
        scope.add("error", e.what());
        logger.error("Request failed: {reason}", "reason", e.what());
    }
    // All context removed automatically — even on exception
}
```

## Nested Transaction Scopes

Stack scopes for hierarchical context in complex workflows:

```cpp
void processOrder(minta::LunarLog& logger, const Order& order) {
    auto orderScope = logger.scope({{"orderId", order.id}, {"customer", order.customer}});

    for (const auto& item : order.items) {
        auto itemScope = logger.scope({{"itemId", item.id}});
        logger.info("Processing {name}", "name", item.name);
        // context: {orderId=..., customer=..., itemId=...}
    }
    // itemId removed each iteration

    logger.info("Order complete, {count} items", "count", order.items.size());
    // context: {orderId=..., customer=...}
}
```

## Clean User Display Name

Use pipe transforms to normalize user input for display:

```cpp
// Trim whitespace, truncate long names, title-case not needed — just upper first char
logger.info("Welcome, {name|trim|truncate:20}!", "  alice wonderland  ");
// Welcome, alice wonderland!

// Or uppercase for system logs
logger.info("AUTH: {user|trim|upper} logged in from {ip}", "  alice  ", "10.0.0.1");
// AUTH: ALICE logged in from 10.0.0.1
```

## Human-Readable File Sizes

The `bytes` transform converts raw byte counts to human-friendly units:

```cpp
logger.info("Upload: {size|bytes} ({size|comma} bytes)", 15728640);
// Upload: 15.0 MB (15,728,640 bytes)

logger.info("Disk: {used|bytes} / {total|bytes} ({ratio|pct})",
            1073741824, 5368709120, 0.2);
// Disk: 1.0 GB / 5.0 GB (20.0%)
```

## Audit Log Formatting

Combine operators with pipe transforms for structured audit logs:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::FileSink, minta::JsonFormatter>(minta::named("audit"), "audit.json");
logger.sink("audit").only("audit");

// Transforms affect the rendered message; @ preserves raw types in JSON
logger.info("[audit] User {user|upper} deleted {count|comma} records, total {@size:.2f|comma}",
            "admin", 15000, 1234567.89);
// Console: User ADMIN deleted 15,000 records, total 1,234,567.89
// JSON properties: {"user":"admin", "count":"15000", "size":1234567.89}
```

## Formatted Duration Logging

Log elapsed times in human-readable form:

```cpp
auto start = std::chrono::steady_clock::now();
// ... do work ...
auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
    std::chrono::steady_clock::now() - start).count();

logger.info("Query completed in {elapsed|duration}", elapsed);
// Query completed in 2m 34s

logger.info("Request {path|quote}: {status} in {ms|duration}",
            "/api/users", 200, 42);
// Request "/api/users": 200 in 42ms
```

## Aligned Table-Style Output

Use `pad`/`padl` and `upper` for readable columnar logs:

```cpp
logger.info("{svc|upper|pad:15} {status|pad:8} {latency|padl:6}ms  {msg}",
            "auth-service", "OK", 12, "Health check passed");
// AUTH-SERVICE     OK           12ms  Health check passed

logger.info("{svc|upper|pad:15} {status|pad:8} {latency|padl:6}ms  {msg}",
            "payment-api", "WARN", 1523, "Slow response");
// PAYMENT-API      WARN       1523ms  Slow response
```

## Debug Value Inspection

Use `type` and `json` to inspect values during debugging:

```cpp
logger.debug("Config {key|quote}: {val} (type: {val|type}, json: {val|json})",
             "timeout", 30);
// Config "timeout": 30 (type: int, json: 30)

logger.debug("Config {key|quote}: {val} (type: {val|type}, json: {val|json})",
             "name", "Alice");
// Config "name": Alice (type: string, json: "Alice")
```

## Financial Reports with Pipe Transforms

```cpp
logger.setLocale("en_US");

// Combine format spec with pipe transform
logger.info("Revenue: {amount:.2f|comma}", 9876543.21);
// Revenue: 9,876,543.21

// Or use the comma transform alone (preserves original decimal places)
logger.info("Users: {count|comma}, Revenue: {rev:.2f|comma}",
            1234567, 9876543.219);
// Users: 1,234,567, Revenue: 9,876,543.22
```

## Auto-Attaching Metadata with Enrichers

Use enrichers to automatically stamp every log entry with service identity, infrastructure metadata, and per-request correlation — without passing context through every log call:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);

// Console for development, Compact JSON for pipeline
logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::FileSink, minta::CompactJsonFormatter>(
    minta::named("pipeline"), "logs/service.jsonl");

// Service identity — constant for the process lifetime
logger.enrich(minta::Enrichers::property("service", "order-api"));
logger.enrich(minta::Enrichers::property("version", "1.4.2"));

// Infrastructure metadata — cached at startup
logger.enrich(minta::Enrichers::machineName());
logger.enrich(minta::Enrichers::processId());
logger.enrich(minta::Enrichers::environment());
logger.enrich(minta::Enrichers::fromEnv("AWS_REGION", "region"));

// Thread ID for concurrency debugging
logger.enrich(minta::Enrichers::threadId());

void handleOrder(const OrderRequest& req) {
    // Per-request context via LogScope — overrides enrichers on collision
    auto scope = logger.scope({
        {"correlationId", req.correlationId},
        {"orderId", req.orderId}
    });

    logger.info("Processing order for {customer}", "customer", req.customer);
    // Compact JSON output:
    // {"@t":"...","@mt":"Processing order for {customer}","customer":"alice",
    //  "service":"order-api","version":"1.4.2","machine":"web-01",
    //  "processId":"12345","environment":"production","region":"us-east-1",
    //  "threadId":"140735201286912","correlationId":"corr-abc","orderId":"ORD-789"}

    chargePayment(req);
    logger.info("Order complete, charged {amount:.2f}", "amount", req.total);
}
```

Every entry automatically carries service name, version, machine, PID, environment, region, and thread ID — without a single `setContext` call. Per-request fields (`correlationId`, `orderId`) are added via `LogScope` and cleaned up automatically.

See [Enrichers](Enrichers) for the full guide.

## Production Logger Setup with Builder

Use the fluent builder for a self-documenting production configuration. This example combines multiple sinks with independent formatters, enrichers for service identity, global noise filters, and per-sink customization — all in a single expression:

```cpp
#include "lunar_log.hpp"

minta::LunarLog createProductionLogger() {
    return minta::LunarLog::configure()
        .minLevel(minta::LogLevel::DEBUG)
        .captureSourceLocation(true)
        .templateCacheSize(512)
        .locale("en_US")

        // Service identity and infrastructure metadata
        .enrich(minta::Enrichers::threadId())
        .enrich(minta::Enrichers::processId())
        .enrich(minta::Enrichers::machineName())
        .enrich(minta::Enrichers::environment())
        .enrich(minta::Enrichers::property("service", "payment-api"))
        .enrich(minta::Enrichers::property("version", APP_VERSION))
        .enrich(minta::Enrichers::fromEnv("AWS_REGION", "region"))

        // Suppress common noise globally
        .filter("!~heartbeat !~health")

        // Console: compact human-readable, INFO+ for development/ops
        .writeTo<minta::ConsoleSink>("console",
            [](minta::SinkProxy& s) {
                s.level(minta::LogLevel::INFO)
                 .outputTemplate("[{timestamp:HH:mm:ss}] [{level:u3}] {message}");
            })

        // Compact JSON: pipeline output for ELK/Datadog/Loki
        .writeTo<minta::FileSink, minta::CompactJsonFormatter>("pipeline",
            [](minta::SinkProxy& s) {
                s.level(minta::LogLevel::INFO);
            }, "logs/service.jsonl")

        // Full JSON: audit trail, restricted to audit/security tags
        .writeTo<minta::FileSink, minta::JsonFormatter>("audit",
            [](minta::SinkProxy& s) {
                s.only("audit")
                 .only("security");
            }, "logs/audit.json")

        // Error file: errors only, German locale for EU compliance reports
        .writeTo<minta::FileSink>("errors",
            [](minta::SinkProxy& s) {
                s.level(minta::LogLevel::ERROR)
                 .locale("de_DE");
            }, "logs/errors.log")

        // Rolling debug log: daily rotation, 7-day retention, 50MB cap
        .writeTo<minta::RollingFileSink>(
            minta::RollingPolicy::daily("logs/debug.log")
                .maxSize(50 * 1024 * 1024)
                .maxFiles(7))

        .build();
}

int main() {
    auto logger = createProductionLogger();

    logger.info("Service started on port {port}", "port", 8080);

    // Per-request context via LogScope
    {
        auto scope = logger.scope({{"requestId", "req-001"}, {"userId", "u-42"}});

        logger.info("Processing order {orderId}", "orderId", "ORD-789");
        logger.info("[audit] Payment charged {amount:.2f}", "amount", 99.99);

        try {
            riskyOperation();
        } catch (const std::exception& ex) {
            logger.error(ex, "Operation failed for order {orderId}", "orderId", "ORD-789");
        }
    }
    // Scope context removed automatically

    return 0;
}
```

Every log entry carries service name, version, machine, PID, environment, region, and thread ID from enrichers. The audit sink only receives `[audit]` and `[security]` tagged messages. The error sink uses German locale for EU reports. The pipeline sink outputs compact JSON for log aggregators. The debug rolling file rotates daily with a 50 MB cap and 7-day retention.

See [Fluent Builder](Fluent-Builder) for the full guide and all `writeTo` variants.

## Quick Noise Suppression with Compact Filters

```cpp
// Suppress common noise patterns in one line
logger.filter("WARN+ !~heartbeat !~health !~ping");

// Per-sink: errors-only file
logger.sink("errors").filter("ERROR+");

// Per-sink: production audit with context
logger.sink("audit").filter("ctx:audit=true !~internal");
```

## Dynamic Filter Adjustment

```cpp
// Start verbose
logger.setMinLevel(minta::LogLevel::TRACE);

// After warmup, reduce noise
void onWarmupComplete() {
    logger.setMinLevel(minta::LogLevel::INFO);
    logger.addFilterRule("not message contains 'routine'");
    logger.info("Warmup complete, switching to production logging");
}

// Emergency: enable everything
void onDebugMode() {
    logger.setMinLevel(minta::LogLevel::TRACE);
    logger.clearAllFilters();
    logger.info("Debug mode enabled");
}
```

## Human-Readable Output Template Per Sink

Use `SinkProxy::outputTemplate()` to standardize console output format without affecting JSON/XML sinks:

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE, false);
logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::FileSink>(minta::named("json"), "events.json");

// Force compact one-line human output for console
logger.sink("console").outputTemplate("[{timestamp:HH:mm:ss}] [{level:u3}] [{threadId,6}] {message}");

logger.info("User {name} authenticated", "name", "alice");
```

`json` sink keeps JSON formatter behavior and is unaffected.

## Table-Like Log Output with Alignment

Use placeholder alignment (`,N`) to produce column-aligned log lines:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO);

// Header (plain text)
logger.info("{col1,-20} {col2,10} {col3,-30}",
    "col1", "SERVICE", "col2", "STATUS", "col3", "MESSAGE");

// Data rows
logger.info("{svc,-20} {code,10} {msg,-30}",
    "svc", "UserService", "code", "200", "msg", "Login successful");
logger.info("{svc,-20} {code,10} {msg,-30}",
    "svc", "PaymentGateway", "code", "503", "msg", "Connection timeout");
logger.info("{svc,-20} {code,10} {msg,-30}",
    "svc", "NotifyWorker", "code", "200", "msg", "Email sent");
```

Output:
```
SERVICE                  STATUS MESSAGE
UserService                 200 Login successful
PaymentGateway              503 Connection timeout
NotifyWorker                200 Email sent
```

Alignment works with format specifiers and pipe transforms:

```cpp
logger.info("{item,-25} {price,10:.2f|comma}", "item", "Widget Pro", "price", 1234.56);
// → "Widget Pro                 1,234.56"
```

## Async File Logging for Latency-Sensitive Paths

Wrap slow sinks in `AsyncSink` so request threads don’t block on I/O:

```cpp
minta::AsyncOptions async;
async.queueSize = 8192;
async.overflowPolicy = minta::OverflowPolicy::DropOldest;
async.flushIntervalMs = 1000;

auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::AsyncSink<minta::FileSink>>("fast-file", async, std::string("logs/app.log"))
    .writeTo<minta::ConsoleSink>("console")
    .build();

logger.info("Accepted request {id}", "id", "req-001");
```

Use `DropOldest` or `DropNewest` for backpressure-free operation. Use `Block` only when durability matters more than latency.

## Custom BatchedSink for Bulk Delivery

Use `BatchedSink` as a base when your destination prefers grouped writes:

```cpp
class BulkSink : public minta::BatchedSink {
public:
    BulkSink()
        : minta::BatchedSink(minta::BatchOptions()
              .setBatchSize(200)
              .setFlushIntervalMs(2000)
              .setMaxRetries(5)) {}

    ~BulkSink() noexcept override { stopAndFlush(); }

protected:
    void writeBatch(const std::vector<const minta::LogEntry*>& batch) override {
        // bulk insert / bulk API call
    }
};
```

Pattern: keep `writeBatch()` small and deterministic; let retries happen in the base class.

## Reliable HTTP Log Shipping with HttpSink

Send logs to a central collector with custom auth headers:

```cpp
minta::HttpSinkOptions http("https://logs.example.com/v1/ingest");
http.setHeader("Authorization", "Bearer ${TOKEN}")
    .setContentType("application/x-ndjson")
    .setBatchSize(100)
    .setFlushIntervalMs(3000)
    .setTimeoutMs(10000)
    .setMaxRetries(3)
    .setRetryDelayMs(1000);

auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::HttpSink>("remote", http)
    .writeTo<minta::FileSink>("fallback", "logs/fallback.log")
    .build();
```

If network jitter affects app latency, wrap the HTTP sink in `AsyncSink<HttpSink>`.

## Performance Tuning — Using Benchmarks to Profile Your Configuration

Use the benchmark suite to compare different configurations and measure their cost. This recipe shows how to isolate specific overheads and make informed tuning decisions.

### Comparing Sink Overhead

Run sink benchmarks to see how much each sink type costs:

```bash
./build/bench/lunar_log_bench --benchmark_filter="BM_Sink"
```

Example output:

```
BM_Sink_Null                 240 ns    238 ns   4.2M items/s
BM_Sink_File_HumanReadable   680 ns    450 ns   2.2M items/s
BM_Sink_File_Json            890 ns    620 ns   1.6M items/s
BM_Sink_File_CompactJson     750 ns    530 ns   1.9M items/s
BM_Sink_Rolling              710 ns    470 ns   2.1M items/s
```

The delta between `BM_Sink_Null` and each file sink tells you the combined formatter + I/O cost. If JSON overhead is too high for your throughput budget, consider CompactJson — it produces less output per entry and is typically faster.

### Measuring Filter Chain Cost

Compare the marginal cost of adding DSL filter rules:

```bash
./build/bench/lunar_log_bench --benchmark_filter="BM_Filter_DSL"
```

If `BM_Filter_DSL_10Rules` is significantly slower than `BM_Filter_DSL_1Rule`, consolidate rules or switch to compact filters (`logger.filter("WARN+ !~heartbeat")`) which are parsed once at configuration time.

### Enricher Budget

Measure how much your enricher chain costs per log entry:

```bash
./build/bench/lunar_log_bench --benchmark_filter="BM_Enricher"
```

Compare `BM_Enricher_None` (baseline) against `BM_Enricher_Three` (ThreadId + ProcessId + Property). Cached enrichers like `processId()` and `property()` have near-zero per-entry cost; dynamic enrichers like `threadId()` evaluate on every entry. If enricher overhead dominates, consider whether all enrichers need to be dynamic.

### Template Cache Effectiveness

Compare cache hit vs miss performance:

```bash
./build/bench/lunar_log_bench --benchmark_filter="BM_FormatCache"
```

If the gap between `BM_FormatCacheHit` and `BM_FormatCacheMiss` is large and your application uses many distinct templates, increase the cache:

```cpp
logger.setTemplateCacheSize(512);  // default is 128
```

### Full Pipeline Baseline

The E2E benchmark measures a realistic production configuration:

```bash
./build/bench/lunar_log_bench --benchmark_filter="BM_E2E"
```

This includes 3 sinks (NullSink + JSON file + Rolling error file), 2 enrichers, a WARN+ filter, and tag routing — with `flush()` per iteration. Use this as your baseline and compare against it after configuration changes.

See [Benchmark Suite](Benchmark-Suite) for the full guide.

## CallbackSink for Metrics Collection

Use `EntryCallback` when you want direct access to structured fields.

```cpp
struct Metrics {
    std::atomic<uint64_t> errorCount{0};
    std::atomic<uint64_t> totalCount{0};
} metrics;

auto logger = minta::LunarLog::configure()
    .writeTo<minta::CallbackSink>(
        minta::CallbackSink::EntryCallback(
            [&](const minta::LogEntry& entry) {
                metrics.totalCount.fetch_add(1, std::memory_order_relaxed);
                if (entry.level >= minta::LogLevel::ERROR) {
                    metrics.errorCount.fetch_add(1, std::memory_order_relaxed);
                }
            }))
    .writeTo<minta::FileSink>("app.log")
    .build();
```

Pattern: keep callback work O(1) and non-blocking.

## CallbackSink to Bridge External Systems

Use `StringCallback` when the receiver expects line-oriented payloads.

```cpp
auto logger = minta::LunarLog::configure()
    .writeTo<minta::CallbackSink>(
        minta::CallbackSink::StringCallback(
            [&](const std::string& line) {
                telemetryClient.enqueue(line);   // async sender queue
            }))
    .build();

logger.info("Payment approved for {orderId}", "orderId", "ORD-42");
```

If you need a specific payload shape, pass a custom formatter to `CallbackSink`.

## Global Logger Pattern (`minta::Log`)

Use static logging where dependency injection is impractical (legacy code, utility layer, startup path).

```cpp
#include <lunar_log/global.hpp>

void initLogging() {
    minta::Log::configure()
        .minLevel(minta::LogLevel::INFO)
        .writeTo<minta::ConsoleSink>()
        .writeTo<minta::FileSink>("app.log")
        .build();
}

void runWorker(const std::string& jobId) {
    LUNAR_GINFO("Worker started: {jobId}", "jobId", jobId);
    try {
        process(jobId);
        LUNAR_GINFO("Worker finished: {jobId}", "jobId", jobId);
    } catch (const std::exception& ex) {
        minta::Log::error(ex, "Worker failed: {jobId}", "jobId", jobId);
    }
}
```

For tests, replace global logger per test case with `Log::init(std::move(testLogger))` and call `Log::shutdown()` in teardown.

## Production Log Pipeline with Compact JSON

Use `CompactJsonFormatter` for high-volume production pipelines where every byte matters:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);

// Console for development
logger.addSink<minta::ConsoleSink>(minta::named("console"));

// Compact JSONL for pipeline (ELK, Datadog, Loki)
logger.addSink<minta::FileSink, minta::CompactJsonFormatter>(
    minta::named("pipeline"), "logs/app.jsonl");

// Full JSON for audit (keep all details)
logger.addSink<minta::FileSink, minta::JsonFormatter>(
    minta::named("audit"), "logs/audit.json");

logger.sink("audit").only("audit").level(minta::LogLevel::INFO);

logger.info("User {name} logged in from {ip}", "name", "alice", "ip", "10.0.0.1");
// console: human-readable
// pipeline: {"@t":"...","@mt":"User {name} logged in from {ip}","name":"alice","ip":"10.0.0.1"}
// audit: (not received — no [audit] tag)

logger.info("[audit] Sensitive action by {user}", "user", "admin");
// pipeline: {"@t":"...","@mt":"[audit] Sensitive action by {user}","@tags":["audit"],"user":"admin"}
// audit: full JSON with all fields
```

## Dynamic Log Level — Production Debug Toggle

Use `LevelSwitch` to change log verbosity at runtime without restarting:

```cpp
auto levelSwitch = std::make_shared<minta::LevelSwitch>(minta::LogLevel::INFO);

auto logger = minta::LunarLog::configure()
    .minLevel(levelSwitch)
    .writeTo<minta::ConsoleSink>("console")
    .writeTo<minta::FileSink>("file", "app.log")
    .build();

logger.info("Normal operation");       // visible
logger.debug("Debug details");         // filtered

// Bug reported → operator flips the switch
levelSwitch->set(minta::LogLevel::DEBUG);

logger.debug("Now visible!");          // passes through
// Bug diagnosed → revert
levelSwitch->set(minta::LogLevel::INFO);
```

## Config File Hot-Reload

Watch a JSON config file to adjust levels, per-sink levels, and filters at runtime:

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::ConsoleSink>("console")
    .writeTo<minta::FileSink>("file", "app.log")
    .watchConfig("lunarlog.json", std::chrono::seconds(5))
    .build();
```

Config file (`lunarlog.json`):
```json
{
    "minLevel": "DEBUG",
    "sinks": {
        "console": { "level": "WARN" },
        "file": { "level": "DEBUG" }
    },
    "filters": ["INFO+ !~heartbeat"]
}
```

Edit the file while the app runs — changes apply within 5 seconds. If the file is malformed, current settings are preserved.

## Sub-Logger Error Alerting Pipeline

Route errors to a separate alert system while keeping normal logs flowing:

```cpp
auto logger = minta::LunarLog::configure()
    .writeTo<minta::ConsoleSink>("console")
    .writeTo<minta::FileSink>("file", "app.log")
    .subLogger("error-alerts", [](minta::SubLoggerConfiguration& sub) {
        sub.filter("ERROR+")
           .enrich(minta::Enrichers::property("pipeline", "alerts"))
           .writeTo<minta::CallbackSink>("alert", [](const std::string& msg) {
               // Send to PagerDuty, Slack, etc.
               sendAlert(msg);
           });
    })
    .build();

logger.info("All good");         // → console + file only
logger.error("Disk full!");      // → console + file + alert callback
```
