# Global Logger

`minta::Log` provides process-wide static logging.

Header: `<lunar_log/global.hpp>`

## Quick Start

```cpp
#include <lunar_log/global.hpp>
#include <lunar_log/sink/console_sink.hpp>

int main() {
    minta::Log::configure()
        .minLevel(minta::LogLevel::INFO)
        .writeTo<minta::ConsoleSink>()
        .build();

    minta::Log::info("Service started on {port}", "port", 8080);
    LUNAR_GWARN("High latency: {ms}", "ms", 245);

    minta::Log::shutdown();
}
```

## Lifecycle API

- `static GlobalLoggerConfiguration configure()`
- `static void init(LunarLog&& logger)`
- `static void shutdown()`
- `static bool isInitialized()`
- `static std::shared_ptr<LunarLog> instance()`
- `static void flush()`

## Logging API

- `trace`, `debug`, `info`, `warn`, `error`, `fatal`
- `log(LogLevel level, const std::string& msg, Args&&... args)`
- Exception overloads for all levels and dynamic `log`

## Global Macros

Enabled unless `LUNAR_LOG_NO_GLOBAL_MACROS` is defined.

- `LUNAR_GTRACE(...)`
- `LUNAR_GDEBUG(...)`
- `LUNAR_GINFO(...)`
- `LUNAR_GWARN(...)`
- `LUNAR_GERROR(...)`
- `LUNAR_GFATAL(...)`

## Using an Existing LunarLog Instance

```cpp
minta::LunarLog logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::DEBUG)
    .writeTo<minta::ConsoleSink>()
    .build();

minta::Log::init(std::move(logger));
minta::Log::debug("Boot complete");
```

## Notes

- `instance()` / log methods throw `std::logic_error` if not initialized.
- Call `shutdown()` explicitly before static destruction phase.
- `GlobalLoggerConfiguration` forwards `LoggerConfiguration` methods and sets the global instance on `build()`.
