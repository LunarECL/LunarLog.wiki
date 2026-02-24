# Migration Guide

Breaking changes by version. Only versions with actual breaking changes are listed. Non-breaking feature additions are listed for awareness.

---

## v1.28.0 — Dynamic Log Level (non-breaking)

No breaking changes. New additive features:

- **`LevelSwitch`** — shared observable log level (`std::atomic<LogLevel>` with `memory_order_relaxed`). Construct with `std::make_shared<LevelSwitch>(LogLevel)`, then pass to `minLevel()`.
- **`LoggerConfiguration::minLevel(std::shared_ptr<LevelSwitch>)`** — overload that reads level from the switch on every log call.
- **`LoggerConfiguration::watchConfig(const std::string& path, std::chrono::seconds interval)`** — polling-based JSON config file watcher. Applies `"minLevel"`, per-sink `"sinks"` levels, and `"filters"` from the file. Malformed files are ignored (current settings kept).
- **`detail::JsonValue` / `detail::JsonParser`** — minimal header-only JSON parser for config files. Supports null, bool, number, string, array, object. Max nesting depth 128.
- **`detail::ConfigWatcher`** — internal polling watcher with `start()`/`stop()` lifecycle. Background thread with mutex-guarded start/stop.
- **`LunarLog::getMinLevel()`** — now returns `LevelSwitch::get()` if a switch is attached.

**Config file format** (watched by `watchConfig`):

```json
{
    "minLevel": "WARN",
    "sinks": {
        "console": { "level": "INFO" },
        "json-out": { "level": "ERROR" }
    },
    "filters": ["ERROR+", "!~heartbeat"]
}
```

---

## v1.27.0 — Sub-Logger / Nested Pipeline (non-breaking)

No breaking changes. New additive features:

- **`SubLoggerConfiguration`** — fluent builder for a sub-pipeline. Methods: `enrich(EnricherFn)`, `filter(const std::string&)`, `filterRule(const std::string&)`, `filter(FilterPredicate)`, `minLevel(LogLevel)`, `writeTo<SinkType>(...)` (named and unnamed variants).
- **`SubLoggerSink`** — an `ISink` that owns a mini logging pipeline. Processes entries through its own filter → enricher → sink chain. Enrichers operate on a cloned entry (do not affect parent).
- **`LoggerConfiguration::subLogger(const std::string& name, ConfigFn&&)`** — add a named sub-logger.
- **`LoggerConfiguration::subLogger(ConfigFn&&)`** — add an unnamed sub-logger.
- **`GlobalLoggerConfiguration`** forwards both `subLogger` overloads.

```cpp
auto logger = minta::LunarLog::configure()
    .writeTo<minta::ConsoleSink>("console")
    .subLogger("errors", [](minta::SubLoggerConfiguration& sub) {
        sub.filter("ERROR+")
           .writeTo<minta::FileSink>("error-log", "errors.log");
    })
    .build();
```

---

## v1.23.0 — ExceptionInfo Extraction

### Breaking: `LogEntry` exception fields replaced with `unique_ptr<ExceptionInfo>`

The three individual exception string fields on `LogEntry` have been consolidated into an optional `std::unique_ptr<detail::ExceptionInfo>` to eliminate per-entry heap allocations when no exception is attached (the common case).

**Before (v1.22.x and earlier):**

```cpp
if (!entry.exceptionType.empty()) {
    std::cout << entry.exceptionType << ": " << entry.exceptionMessage;
    if (!entry.exceptionChain.empty()) {
        std::cout << "\n" << entry.exceptionChain;
    }
}
```

**After (v1.23.0):**

```cpp
if (entry.hasException()) {  // or: if (entry.exception)
    std::cout << entry.exception->type << ": " << entry.exception->message;
    if (!entry.exception->chain.empty()) {
        std::cout << "\n" << entry.exception->chain;
    }
}
```

**Field mapping:**

| Old field                | New field                  |
|--------------------------|----------------------------|
| `entry.exceptionType`    | `entry.exception->type`    |
| `entry.exceptionMessage` | `entry.exception->message` |
| `entry.exceptionChain`   | `entry.exception->chain`   |

**Guard:** Always check `entry.hasException()` or `entry.exception` before accessing. The pointer is `nullptr` when no exception is attached.

**Constructor:** The `LogEntry` constructor no longer accepts the three exception string parameters. If you were constructing `LogEntry` directly in custom sinks/formatters, remove the trailing `exceptionType`, `exceptionMessage`, `exceptionChain` arguments.

---

## v1.6.0 — Culture-Specific Formatting

### Breaking: `:d`, `:f`, `:t` format specs now produce date/time output

**Before (v1.5.0 and earlier):** These specs were no-ops — the value was returned unchanged.

```cpp
logger.info("{val:d}", "val", 42);
// Before: "42" (no-op, value as-is)
```

**After (v1.6.0):** These specs format the value as a date/time from a Unix timestamp.

```cpp
logger.info("{val:d}", "val", 42);
// After: "01/01/1970" (42 seconds after epoch)
```

**If you used `:d` for decimal integer formatting** (like C#), your output will change. Use `{val}` without a spec for plain integer output, or `{val:04}` for zero-padded integers.

---

## v1.4.0 — Template Handling

### Breaking: `LogEntry` constructor

`LogEntry` now has an explicit constructor instead of aggregate initialization. If you were constructing `LogEntry` directly (custom sinks), update to use the constructor:

```cpp
// Before (aggregate init — still works but fragile)
LogEntry entry{level, message, timestamp, ...};

// After (explicit constructor — preferred)
LogEntry entry(level, message, timestamp, templateStr, templateHash,
               arguments, file, line, function, customContext, properties,
               tags, locale, threadId);
```
