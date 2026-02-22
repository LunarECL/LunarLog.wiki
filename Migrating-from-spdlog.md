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

## 8) Features in spdlog that are not direct LunarLog equivalents

- spdlog backtrace buffer (`enable_backtrace`, `dump_backtrace`) → **no direct LunarLog equivalent**
- spdlog stopwatch helper → **no direct LunarLog equivalent**

If you rely on those features, keep a small utility layer during migration.

## Migration checklist

- [ ] Replace `{}` positional formatting with LunarLog message templates and key/value pairs.
- [ ] Decide logger setup style: imperative (`LunarLog`) or fluent (`LunarLog::configure()`).
- [ ] Port sink setup to LunarLog sinks (`File`, `RollingFile`, `Async`, etc.).
- [ ] Verify level/filter behavior after migration.
- [ ] Re-check flush policy and shutdown path.
