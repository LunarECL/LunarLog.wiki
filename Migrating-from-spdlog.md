# Migrating from spdlog

This guide maps common spdlog usage patterns to LunarLog.

> **Note:** Examples below target spdlog v1.x (C++11). spdlog v2.x raised the minimum to C++17 and restructured some internals (e.g. `async_logger` → `async_sink`) — the core API patterns remain similar but some headers differ.

> Scope: API examples here use only LunarLog interfaces defined in:
> - `include/lunar_log/log_source.hpp`
> - `include/lunar_log/logger_configuration.hpp`
> - `include/lunar_log/global.hpp`

## 1) Basic logging call

### spdlog

```cpp
spdlog::info("User {} logged in", user);
```

### LunarLog

```cpp
minta::LunarLog logger;
logger.info("User {name} logged in", "name", user);
```

LunarLog uses message-template style placeholders and key/value argument pairs.

## 2) Global minimum level

### spdlog

```cpp
spdlog::set_level(spdlog::level::warn);
```

### LunarLog (constructor)

```cpp
minta::LunarLog logger(minta::LogLevel::WARN);
```

### LunarLog (fluent builder)

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::WARN)
    .writeTo<minta::ConsoleSink>()
    .build();
```

You can also change it imperatively later with `logger.setMinLevel(...)`.

## 3) Rotating file logger

### spdlog

```cpp
auto logger = spdlog::rotating_logger_mt("main", "app.log", max_size, max_files);
```

### LunarLog

```cpp
auto policy = minta::RollingPolicy::size("app.log", 10 * 1024 * 1024)
    .maxFiles(5);

minta::LunarLog logger;
logger.addSink<minta::RollingFileSink>(policy);
```

`RollingFileSink` uses `RollingPolicy` (`size`, `daily`, `hourly`) plus retention options.

## 4) Async logger

### spdlog

```cpp
// spdlog::async_logger ...
```

### LunarLog

```cpp
minta::LunarLog logger;
logger.addSink<minta::AsyncSink<minta::FileSink>>("app.log");
```

With explicit async options:

```cpp
minta::AsyncOptions opts;
opts.queueSize = 4096;
opts.overflowPolicy = minta::OverflowPolicy::Block;

minta::LunarLog logger;
logger.addSink<minta::AsyncSink<minta::FileSink>>(opts, "app.log");
```

## 5) Sink ecosystem mapping

Typical spdlog sink usage maps to LunarLog sinks/decorators:

- Console sink → `ConsoleSink` / `ColorConsoleSink`
- File sink → `FileSink`
- Rotating sink → `RollingFileSink` + `RollingPolicy`
- Async sink → `AsyncSink<YourSink>`
- Batch-oriented delivery → `BatchedSink`-based sinks
- Network/sys sinks → `HttpSink`, `SyslogSink`
- Callback sink → `CallbackSink`

## 6) Flush behavior

### spdlog

```cpp
spdlog::flush_on(spdlog::level::err);
```

### LunarLog

```cpp
logger.flush();
```

LunarLog provides explicit `flush()` on both `LunarLog` and global `minta::Log` facade.

## 7) Global static facade (optional)

If you used spdlog global helpers, LunarLog has `minta::Log`:

```cpp
minta::Log::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::ConsoleSink>()
    .build();

minta::Log::info("Hello {name}", "name", "world");
minta::Log::flush();
minta::Log::shutdown();
```

## 8) Sub-logger / channel routing

### spdlog

spdlog does not have a built-in sub-logger concept. The usual pattern is to create multiple loggers manually and route to each one:

```cpp
auto error_logger = spdlog::basic_logger_mt("error-log", "errors.log");
auto audit_logger = spdlog::basic_logger_mt("audit-log", "audit.log");

error_logger->error("DB connection failed");
audit_logger->info("User login");
```

### LunarLog

LunarLog has `subLogger()` in the fluent builder — a sub-pipeline with independent filters, enrichers, and sinks attached to a single parent logger:

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::DEBUG)
    .writeTo<minta::ConsoleSink>("console")
    .subLogger("errors", [](minta::SubLoggerConfiguration& sub) {
        sub.filter("ERROR+")
           .enrich(minta::Enrichers::property("pipeline", "error-alerts"))
           .writeTo<minta::FileSink>("error-log", "errors.log");
    })
    .subLogger("audit", [](minta::SubLoggerConfiguration& sub) {
        sub.filter("INFO+")
           .writeTo<minta::FileSink, minta::JsonFormatter>("audit-log", "audit.json");
    })
    .build();

// All entries go through a single logger — sub-loggers receive entries
// that pass the parent's global filter, then apply their own filters.
logger.error("DB connection failed");   // → console + errors sub-logger
logger.info("User login");              // → console + audit sub-logger
```

Sub-logger enrichers operate on a cloned copy of the log entry and do not affect the parent pipeline.

## 9) Runtime level change

### spdlog

```cpp
spdlog::set_level(spdlog::level::debug);  // change global level at runtime
```

### LunarLog

```cpp
auto levelSwitch = std::make_shared<minta::LevelSwitch>(minta::LogLevel::INFO);
auto logger = minta::LunarLog::configure()
    .minLevel(levelSwitch)
    .writeTo<minta::ConsoleSink>()
    .build();

// Later, from any thread:
levelSwitch->set(minta::LogLevel::DEBUG);  // takes effect immediately
```

`LevelSwitch` uses lock-free atomics. Multiple loggers can share a single `LevelSwitch`. For file-driven changes, use `watchConfig()`:

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(levelSwitch)
    .writeTo<minta::ConsoleSink>("console")
    .watchConfig("logging.json", std::chrono::seconds(5))
    .build();
```

The watcher polls the JSON file and applies `"minLevel"`, per-sink `"sinks"` levels, and `"filters"` automatically.

## 10) Features in spdlog that are not direct LunarLog equivalents

- spdlog backtrace buffer (`enable_backtrace`, `dump_backtrace`) → **no direct LunarLog equivalent**
- spdlog stopwatch helper → **no direct LunarLog equivalent**

If you rely on those features, keep a small utility layer during migration.

## Migration checklist

- [ ] Replace `{}` positional formatting with LunarLog message templates and key/value pairs.
- [ ] Decide logger setup style: imperative (`LunarLog`) or fluent (`LunarLog::configure()`).
- [ ] Port sink setup to LunarLog sinks (`File`, `RollingFile`, `Async`, etc.).
- [ ] Port multi-logger routing to `subLogger()` sub-pipelines.
- [ ] Port runtime `set_level()` calls to `LevelSwitch` (or `watchConfig()` for file-driven changes).
- [ ] Verify level/filter behavior after migration.
- [ ] Re-check flush policy and shutdown path.
