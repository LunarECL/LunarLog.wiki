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
        entries.push_back(entry);
    }

    std::vector<minta::LogEntry> entries;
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
