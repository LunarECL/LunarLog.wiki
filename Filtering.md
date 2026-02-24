# Filtering

LunarLog supports multi-layer filtering to control which log entries reach which sinks.

## Filter Pipeline

Filters are evaluated in order. An entry must pass **all** layers to reach a sink:

```
Global Min Level → Global Predicate → Global DSL Rules
    → Per-Sink Min Level → Per-Sink Predicate → Per-Sink DSL Rules
        → Sink receives entry
```

If any layer rejects the entry, it's dropped for that sink.

## Per-Sink Log Levels

Each sink has its own minimum level. The effective level is the **stricter** of the global and per-sink levels.

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE);
logger.addSink<minta::FileSink>("errors.log");
logger.addSink<minta::FileSink>("all.log");

// Sink 0 (console): default — receives TRACE+
logger.setSinkLevel(1, minta::LogLevel::ERROR);  // sink 1: ERROR+ only
// Sink 2: default — receives TRACE+
```

### Example: Separate Error and Debug Logs

```cpp
minta::LunarLog logger(minta::LogLevel::DEBUG, false); // no default console sink

logger.addSink<minta::FileSink>("debug.log");
logger.addSink<minta::FileSink>("error.log");
logger.addSink<minta::FileSink, minta::JsonFormatter>("all.json");

logger.setSinkLevel(1, minta::LogLevel::ERROR); // error.log: errors only

logger.debug("Cache miss for key {k}", "k", "user:42");  // → debug.log, all.json
logger.error("DB connection failed: {err}", "err", "timeout"); // → all three files
```

## Predicate Filters

Lambda-based filters for custom logic. Return `true` to keep, `false` to drop.

### Global Predicate

Applies to all sinks:

```cpp
// Only log entries with WARN+ or entries marked as important
logger.setFilter([](const minta::LogEntry& entry) {
    return entry.level >= minta::LogLevel::WARN ||
           entry.customContext.count("important") > 0;
});
```

### Per-Sink Predicate

Applies to a specific sink:

```cpp
// Sink 0: suppress entries containing sensitive data
logger.setSinkFilter(0, [](const minta::LogEntry& entry) {
    return entry.message.find("password") == std::string::npos &&
           entry.message.find("token") == std::string::npos;
});
```

### Fail-Open Behavior

If a **global** predicate throws an exception, the entry is **let through** (fail-open). This prevents a buggy filter from silently dropping all logs — exactly the logs you'd need to diagnose the filter bug.

Per-sink predicate exceptions are isolated — they only affect that sink.

### Removing Predicates

```cpp
logger.clearFilter();       // remove global predicate
logger.clearSinkFilter(0);  // remove sink 0 predicate
```

## DSL Filter Rules

Declarative filter rules parsed from strings. More readable than lambdas for common conditions.

### Adding Rules

Multiple rules on the same target are **AND-combined** — all must pass:

```cpp
logger.addFilterRule("level >= WARN");
logger.addFilterRule("not message contains 'heartbeat'");
// Entry must be WARN+ AND not contain "heartbeat"
```

Per-sink rules:

```cpp
logger.addSinkFilterRule(0, "context env == 'production'");
logger.addSinkFilterRule(0, "not message contains 'debug'");
```

### Available Conditions

#### Level Conditions

```
level >= WARN
level > INFO
level <= ERROR
level < FATAL
level == ERROR
level != TRACE
```

Level names: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL` (case-sensitive).

#### Message Conditions

```
message contains 'error'
message startswith 'ALERT'
message == 'exact match'
```

String values must be single-quoted.

#### Template Conditions

Match against the raw message template (before placeholder resolution):

```
template == 'User {username} logged in'
template contains 'logged in'
```

#### Context Conditions

```
context has 'request_id'        # key exists
context env == 'production'     # key equals value
```

> **Note:** Context keys with spaces are not supported in DSL rules (space-delimited parsing).

#### Negation

Prefix any condition with `not`:

```
not level == TRACE
not message contains 'noisy'
not context has 'internal'
not template contains 'health'
```

### Removing DSL Rules

```cpp
logger.clearFilterRules();       // remove all global DSL rules
logger.clearSinkFilterRules(0);  // remove all DSL rules from sink 0
```

## Clearing Everything

### Global

```cpp
logger.clearFilter();         // predicate only
logger.clearFilterRules();    // DSL rules only
logger.clearAllFilters();     // both predicate + DSL rules
```

### Per-Sink

```cpp
logger.clearSinkFilter(0);       // predicate only
logger.clearSinkFilterRules(0);  // DSL rules only
logger.clearAllSinkFilters(0);   // both predicate + DSL rules
```

## Real-World Patterns

### Production vs Development

```cpp
#ifdef NDEBUG
    logger.setMinLevel(minta::LogLevel::INFO);
    logger.addFilterRule("not message contains 'debug'");
#else
    logger.setMinLevel(minta::LogLevel::TRACE);
#endif
```

### Sensitive Data Filtering

```cpp
logger.setSinkFilter(0, [](const minta::LogEntry& entry) {
    // Don't log entries containing PII to the general log
    return entry.customContext.count("pii") == 0;
});

// Separate sink for audit trail (gets everything)
logger.addSink<minta::FileSink, minta::JsonFormatter>("audit.json");
```

### Per-Environment Routing

```cpp
// Production sink: only WARN+
logger.addSink<minta::FileSink>("prod.log");
logger.setSinkLevel(1, minta::LogLevel::WARN);
logger.addSinkFilterRule(1, "context env == 'production'");

// Debug sink: everything
logger.addSink<minta::FileSink>("debug.log");
logger.addSinkFilterRule(2, "context env == 'development'");
```

### Health Check Suppression

```cpp
// Don't log health check pings to the main log
logger.addFilterRule("not template contains 'health'");
logger.addFilterRule("not template contains 'ping'");
```

### Dynamic Filter Changes

Filters can be changed at runtime (thread-safe):

```cpp
// Start with verbose logging
logger.setMinLevel(minta::LogLevel::TRACE);

// Later, reduce noise
logger.setMinLevel(minta::LogLevel::WARN);
logger.addFilterRule("not message contains 'routine'");

// Reset everything
logger.clearAllFilters();
```

## Thread Safety

All filter methods are thread-safe:
- Predicate and DSL rules are stored under internal mutexes
- Per-sink filters copy state under lock, then evaluate outside the lock
- Slow predicates don't block other threads
- Adding/removing filters while logging is happening is safe

## Tag-Based Routing

v1.8.0 adds tag-based routing as an additional filtering layer. Tags are parsed from `[bracketed]` prefixes in message templates and used for per-sink routing via `only()` and `except()`.

Tag routing runs **after** global filters but **before** per-sink level and DSL filters in the pipeline:

```
Global Min Level → Global Predicate → Global DSL Rules
    → Per-Sink Tag Routing          ← NEW in v1.8.0
        → Per-Sink Min Level → Per-Sink Predicate → Per-Sink DSL Rules
```

```cpp
logger.addSink<minta::FileSink>(minta::named("auth-log"), "auth.log");
logger.sink("auth-log").only("auth").level(minta::LogLevel::WARN);

logger.info("[auth] Normal login");   // tag matches, but INFO < WARN → filtered
logger.warn("[auth] Failed login");   // tag matches AND WARN ≥ WARN → kept
logger.warn("[db] Slow query");       // tag doesn't match → filtered by tag routing
```

- **only("tag")**: sink receives ONLY messages with at least one matching tag (untagged messages are excluded)
- **except("tag")**: sink rejects messages with any matching tag (untagged messages pass through)
- Tags and DSL/predicate filters are independent — both must pass for the entry to reach the sink

For full details, see [Named Sinks & Tag Routing](Named-Sinks-and-Tag-Routing).

## Compact Filter Syntax

For common filter patterns, use the compact shorthand instead of verbose DSL:

```cpp
// Compact (one line)
logger.filter("WARN+ ~error !~heartbeat ctx:env=prod");

// Equivalent verbose DSL (four lines)
logger.addFilterRule("level >= WARN");
logger.addFilterRule("message contains 'error'");
logger.addFilterRule("not message contains 'heartbeat'");
logger.addFilterRule("context env == 'prod'");
```

See **[Compact Filter](Compact-Filter)** for the full syntax reference.

## Filter Hot-Reload via watchConfig

v1.28.0 adds `watchConfig()` which can replace global filter rules at runtime from a JSON config file. When the watcher detects a file change, it parses the `"filters"` array and atomically replaces the global filter rules using a copy-on-write (COW) pattern.

### How It Works

1. The `ConfigWatcher` polling thread detects a file mtime change
2. The file is parsed by the built-in `JsonParser`
3. If the JSON contains a `"filters"` array, each string entry is parsed via `detail::parseCompactFilter()`
4. The new rules are written into a `std::shared_ptr<const std::vector<FilterRule>>` and atomically swapped into the logger via `replaceFilterRules()`
5. The consumer thread (and any concurrent log calls) pick up the new rules on the next filter evaluation — no lock contention on the hot path

### Config File Format

```json
{
    "minLevel": "WARN",
    "sinks": {
        "console": { "level": "INFO" },
        "json-out": { "level": "ERROR" }
    },
    "filters": ["ERROR+", "!~heartbeat", "ctx:env=prod"]
}
```

- `"filters"` entries use [compact filter syntax](Compact-Filter)
- If all filter entries fail to parse, existing filters are preserved (fail-safe)
- If the file is malformed JSON, current settings are kept and a warning is logged
- An empty `"filters": []` array clears all global filter rules

### Setup

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::ConsoleSink>("console")
    .watchConfig("logging.json", std::chrono::seconds(5))
    .build();
```

The watcher starts lazily on the first log call and performs an initial config load. See [Dynamic Configuration](Dynamic-Configuration) for the full guide.

## Performance Notes

- **No filters configured:** Zero overhead — atomic bool check, no mutex
- **Global min level only:** Single atomic comparison (very fast)
- **Per-sink level only:** One additional atomic comparison per sink
- **Predicates/DSL:** Mutex lock to copy, then evaluate outside lock
- **Fast-path optimization:** If no filters are set on a sink, `passesFilter()` returns `true` immediately
- **Filter hot-reload:** COW swap via `shared_ptr` — the consumer thread reads the new rules without mutex contention on the hot path
