# Named Sinks & Tag Routing

v1.8.0 introduces two complementary features: **named sinks** for human-readable sink management, and **tag routing** for message-level categorization and per-sink filtering.

## Named Sinks

### Registration with `named()`

Use the `named()` factory to give sinks explicit names instead of tracking indices:

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE, false);

// named() returns a SinkName tag type
logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::FileSink>(minta::named("app-log"), "app.log");
logger.addSink<minta::FileSink, minta::JsonFormatter>(minta::named("json-out"), "app.json.log");

// Plain string also works:
logger.addSink<minta::FileSink>("errors", "errors.log");
```

`SinkName` is an explicit-only tag type that prevents SFINAE ambiguity when `SinkType` is constructible from `std::string` (e.g., `FileSink`).

### Auto-Naming

Sinks added without a name are automatically named `"sink_0"`, `"sink_1"`, etc. Auto-names skip over any names already taken by user-named sinks:

```cpp
logger.addSink<minta::ConsoleSink>(minta::named("sink_1")); // user takes "sink_1"
logger.addSink<minta::FileSink>("a.log");  // auto-named "sink_0"
logger.addSink<minta::FileSink>("b.log");  // auto-named "sink_2" (skips "sink_1")
```

### SinkProxy Fluent API

`logger.sink("name")` returns a `SinkProxy` for fluent configuration:

```cpp
logger.sink("json-out")
    .level(minta::LogLevel::INFO)
    .filterRule("not message contains 'heartbeat'")
    .locale("de_DE")
    .outputTemplate("[{timestamp:yyyy-MM-dd HH:mm:ss}] [{level:u3}] {message}")
    .only("important");
```

#### SinkProxy Methods

| Method | Description |
|--------|-------------|
| `level(LogLevel lvl)` | Set the sink's minimum log level |
| `filterRule(const std::string& dsl)` | Add a DSL filter rule |
| `filter(FilterPredicate pred)` | Set a predicate filter |
| `locale(const std::string& loc)` | Set a per-sink locale |
| `outputTemplate(const std::string& templateStr)` | Set custom human-readable format (**only applies to HumanReadableFormatter**) |
| `formatter(std::unique_ptr<IFormatter> f)` | Set formatter (**before logging starts only**) |
| `only(const std::string& tag)` | Add an only-tag (see Tag Routing below) |
| `except(const std::string& tag)` | Add an except-tag (see Tag Routing below) |
| `clearFilter()` | Remove the predicate filter |
| `clearFilterRules()` | Remove all DSL filter rules |
| `clearFilters()` | Remove predicate + DSL rules (not tag filters) |
| `clearTagFilters()` | Remove all only/except tags |

All methods return `SinkProxy&` for chaining, except `formatter()` which throws `std::logic_error` if logging has already started.

### Sink Lookup by Name

```cpp
// Look up and reconfigure at any time
logger.sink("console").level(minta::LogLevel::WARN);
logger.sink("json-out").clearFilters();
```

Throws `std::invalid_argument` if the name is not found.

### Duplicate Name Detection

Adding a sink with a name that's already registered throws `std::invalid_argument`:

```cpp
logger.addSink<minta::ConsoleSink>(minta::named("console"));
logger.addSink<minta::ConsoleSink>(minta::named("console")); // throws!
```

---

## Tag Routing

### Tag Syntax

Prefix messages with `[tag]` to categorize them. Tags are parsed from the start of the message template and stripped from the rendered message:

```cpp
logger.info("[auth] User {name} logged in", "alice");
// LogEntry::tags = {"auth"}
// LogEntry::message = "User alice logged in"
```

**Tag rules:**
- Tags must be at the start of the message template
- Tags contain only alphanumeric characters, hyphens (`-`), and underscores (`_`)
- Brackets must be immediately adjacent for multi-tag: `[a][b] msg` → two tags
- A space breaks the scan: `[a] [b] msg` → only one tag (`a`)
- Invalid characters stop the parse: `[invalid tag]` → no tags (space is invalid)
- Leading whitespace after tags is stripped

### Multi-Tag Messages

```cpp
logger.warn("[auth][security] Suspicious login from {ip}", "10.0.0.99");
// tags = {"auth", "security"}
```

### only() — Allowlist Filtering

A sink with `only()` tags **only receives** messages that have at least one matching tag:

```cpp
logger.sink("auth-log").only("auth");

logger.info("[auth] Login event");     // ✓ matches "auth"
logger.info("[db] Query executed");    // ✗ no matching tag
logger.info("General message");        // ✗ untagged → excluded
```

Multiple `only()` calls use OR logic — any matching tag is accepted:

```cpp
logger.sink("db-log").only("db").only("cache");

logger.info("[db] Query");     // ✓ matches "db"
logger.info("[cache] Hit");    // ✓ matches "cache"
logger.info("[auth] Login");   // ✗ neither tag matches
```

### except() — Blocklist Filtering

A sink with `except()` tags **rejects** messages that have any matching tag:

```cpp
logger.sink("main-log").except("health");

logger.info("[health] Heartbeat OK");  // ✗ matches "health" → rejected
logger.info("[auth] Login event");     // ✓ no matching except tag
logger.info("General message");        // ✓ untagged → allowed
```

### only() vs except() Precedence

If a sink has `only()` tags set, `only()` takes precedence — `except()` tags are ignored. Clear `only()` tags first if you want to switch to `except()` mode:

```cpp
logger.sink("my-sink").only("auth").except("noisy");
// only() is active → except() is ignored
// Only messages tagged [auth] are accepted

logger.sink("my-sink").clearTagFilters();
logger.sink("my-sink").except("noisy");
// Now except() is active
```

### Untagged Messages

- Sinks with **no tag filters** receive all messages (tagged and untagged)
- Sinks with **only()** filters do NOT receive untagged messages
- Sinks with **except()** filters DO receive untagged messages

### Tags in JSON Output

The `JsonFormatter` includes a `"tags"` array:

```json
{
  "level": "INFO",
  "timestamp": "2026-02-17T12:00:00.000Z",
  "message": "User alice logged in",
  "tags": ["auth"],
  "messageTemplate": "User {name} logged in",
  "properties": { "name": "alice" }
}
```

### Tags in XML Output

The `XmlFormatter` includes a `<tags>` element:

```xml
<log_entry>
  <level>INFO</level>
  <message>User alice logged in</message>
  <tags>
    <tag>auth</tag>
  </tags>
</log_entry>
```

### Tags in the Filter Pipeline

Tag routing runs **after** global filters but **before** per-sink level and DSL filters:

```
Global Min Level → Global Predicate → Global DSL Rules
    → Per-Sink Tag Routing
        → Per-Sink Min Level → Per-Sink Predicate → Per-Sink DSL Rules
            → Sink receives entry
```

This means global filters can drop tagged messages before tag routing even runs, and per-sink level/DSL filters can further narrow what a tag-filtered sink receives.

---

## Thread Safety

- `sink()` lookup and `SinkProxy` configuration methods are safe to call concurrently with logging
- Tag filter modifications (`addOnlyTag`, `addExceptTag`, `clearTagFilters`) are protected by per-sink mutexes
- Tag evaluation during logging copies filter state under lock, then evaluates outside the lock
- `addSink()` must still be called before logging starts (throws `std::logic_error` otherwise)

---

## Complete Example

```cpp
#include "lunar_log.hpp"

int main() {
    minta::LunarLog logger(minta::LogLevel::TRACE, false);

    // Named sinks with different purposes
    logger.addSink<minta::ConsoleSink>(minta::named("console"));
    logger.addSink<minta::FileSink>(minta::named("auth-log"), "auth.log");
    logger.addSink<minta::FileSink>(minta::named("perf-log"), "perf.log");
    logger.addSink<minta::FileSink, minta::JsonFormatter>(minta::named("json-all"), "all.json.log");

    // Tag routing
    logger.sink("auth-log").only("auth").only("security");
    logger.sink("perf-log").only("perf");
    logger.sink("json-all").except("health");

    // Additional filters on named sinks
    logger.sink("auth-log").level(minta::LogLevel::WARN);
    logger.sink("console").filterRule("not message contains 'heartbeat'");

    // Tagged messages route to appropriate sinks
    logger.info("[auth] User alice logged in");
    logger.warn("[auth][security] Brute force detected from 10.0.0.99");
    logger.info("[perf] Query took 150ms");
    logger.debug("[health] All systems operational");
    logger.info("General application message");

    // Runtime reconfiguration
    logger.sink("console").level(minta::LogLevel::WARN);
    logger.sink("perf-log").clearTagFilters(); // now receives everything

    logger.flush();
    return 0;
}
```
