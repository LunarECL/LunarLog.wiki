# Getting Started

## Installation

LunarLog is header-only. No compilation of the library itself is needed.

### Option 1: Single Header (simplest)

Download [`single_include/lunar_log.hpp`](https://github.com/LunarECL/LunarLog/blob/master/single_include/lunar_log.hpp) and drop it into your project:

```bash
wget https://raw.githubusercontent.com/LunarECL/LunarLog/master/single_include/lunar_log.hpp
```

```cpp
#include "lunar_log.hpp"
```

Compile with C++11 or later:
```bash
g++ -std=c++11 -I . main.cpp -o main
```

### Option 2: CMake FetchContent (recommended for CMake projects)

```cmake
include(FetchContent)
FetchContent_Declare(
    LunarLog
    GIT_REPOSITORY https://github.com/LunarECL/LunarLog.git
    GIT_TAG v1.24.0
)
FetchContent_MakeAvailable(LunarLog)

target_link_libraries(YourTarget PRIVATE LunarLog)
```

### Option 3: CMake Subdirectory

```bash
git clone https://github.com/LunarECL/LunarLog.git
```

In your `CMakeLists.txt`:
```cmake
add_subdirectory(LunarLog)
target_link_libraries(YourTarget PRIVATE LunarLog)
```

### Option 4: vcpkg

> **Note:** The vcpkg port is pending acceptance into the official registry. In the meantime, you can use LunarLog's bundled port as a [custom overlay](https://learn.microsoft.com/en-us/vcpkg/concepts/overlay-ports):

```bash
# From your project directory (assuming LunarLog is cloned alongside)
vcpkg install lunarlog --overlay-ports=../LunarLog/ports
```

Once available in the vcpkg registry:
```bash
vcpkg install lunarlog
```

Then in your `CMakeLists.txt`:
```cmake
find_package(LunarLog CONFIG REQUIRED)
target_link_libraries(YourTarget PRIVATE LunarLog::LunarLog)
```

### Option 5: Conan

> **Note:** The Conan recipe is pending acceptance into [conan-center-index](https://github.com/conan-io/conan-center-index). In the meantime, you can export the bundled recipe locally:

```bash
cd LunarLog/packaging/conan
conan create . --version 1.24.0
```

Once available in Conan Center, add to your `conanfile.txt`:
```ini
[requires]
lunarlog/1.24.0
```

Or `conanfile.py`:
```python
def requirements(self):
    self.requires("lunarlog/1.24.0")
```

Then in your `CMakeLists.txt`:
```cmake
find_package(LunarLog CONFIG REQUIRED)
target_link_libraries(YourTarget PRIVATE LunarLog::LunarLog)
```

### Option 6: Include Directory

Copy the `include/` folder into your project and add it to your include path:
```bash
g++ -std=c++11 -I LunarLog/include main.cpp -o main
```

## First Log

```cpp
#include "lunar_log.hpp"

int main() {
    // Creates a logger at INFO level with a default console sink
    minta::LunarLog logger(minta::LogLevel::INFO);

    logger.info("Hello, {name}!", "name", "world");
    // Output: [2026-02-17 02:00:00.000] [INFO] Hello, world!

    return 0;
}
```

### What just happened?

1. `LunarLog(LogLevel::INFO)` creates a logger that logs INFO and above (INFO, WARN, ERROR, FATAL)
2. A console sink with human-readable formatting is added automatically
3. `logger.info(...)` creates a log entry using [Message Templates](Message-Templates) syntax

## Constructor Options

```cpp
// Default: INFO level, console sink added
minta::LunarLog logger;

// Custom level, console sink added
minta::LunarLog logger(minta::LogLevel::TRACE);

// Custom level, NO default console sink (add your own)
minta::LunarLog logger(minta::LogLevel::DEBUG, false);
```

The second parameter `addDefaultConsoleSink` defaults to `true`. Set it to `false` when you want full control over sinks.

## Adding Sinks

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE);

// File sink with human-readable format (default)
logger.addSink<minta::FileSink>("app.log");

// File sink with JSON format
logger.addSink<minta::FileSink, minta::JsonFormatter>("app.json.log");

// File sink with XML format
logger.addSink<minta::FileSink, minta::XmlFormatter>("app.xml.log");

// Async wrapper (non-blocking file writes)
#include <lunar_log/sink/async_sink.hpp>
logger.addSink<minta::AsyncSink<minta::FileSink>>("app-async.log");

// Syslog (Linux/macOS only)
#include <lunar_log/sink/syslog_sink.hpp>
logger.addSink<minta::SyslogSink>("my-app");

// HTTP sink (batched JSONL over HTTP)
#include <lunar_log/sink/http_sink.hpp>
logger.addSink<minta::HttpSink>(minta::HttpSinkOptions("http://localhost:8080/logs"));
```

> **Important:** Add all sinks before the first log call. Adding sinks after logging starts throws `std::logic_error`. See [Thread Safety](Thread-Safety).

## Human-Readable Output Template (Optional)

You can customize how logs appear for human output per sink using `outputTemplate()`:

```cpp
minta::LunarLog logger;
logger.sink("sink_0").outputTemplate("[{timestamp:yyyy-MM-dd HH:mm:ss}] [{level:u3}] {message}");
```

This only affects `HumanReadableFormatter` sinks. JSON/XML sinks ignore it.


## Source Location Macros (Optional)

Include `<lunar_log/macros.hpp>` for convenience macros that automatically capture file, line, and function — no need to call `setCaptureSourceLocation(true)`:

```cpp
#include "lunar_log.hpp"
#include <lunar_log/macros.hpp>

int main() {
    minta::LunarLog logger(minta::LogLevel::INFO);

    LUNAR_INFO(logger, "Hello, {name}!", "name", "world");
    LUNAR_WARN(logger, "Disk usage at {pct}%", "pct", 85);
    // Source location is captured automatically in each call

    return 0;
}
```

All six levels have macros: `LUNAR_TRACE`, `LUNAR_DEBUG`, `LUNAR_INFO`, `LUNAR_WARN`, `LUNAR_ERROR`, `LUNAR_FATAL`. Exception variants (`LUNAR_ERROR_EX`, etc.) are also available. See [Source Location Macros](Source-Location-Macros) for the full reference.

## Log Levels

From lowest to highest severity:

| Level | Method | Use for |
|-------|--------|---------|
| `TRACE` | `logger.trace(...)` | Fine-grained debugging, function entry/exit |
| `DEBUG` | `logger.debug(...)` | Diagnostic information for developers |
| `INFO` | `logger.info(...)` | General operational events |
| `WARN` | `logger.warn(...)` | Unexpected situations that aren't errors |
| `ERROR` | `logger.error(...)` | Errors that need attention |
| `FATAL` | `logger.fatal(...)` | Critical failures, app may not recover |

Messages below the logger's minimum level are dropped immediately (no formatting overhead).

```cpp
logger.setMinLevel(minta::LogLevel::WARN);
logger.info("This is dropped");   // below WARN — not logged
logger.warn("This gets through"); // logged
logger.error("This too");         // logged
```

## Building and Testing

```bash
cd LunarLog
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DLUNARLOG_CXX_STANDARD=17
cmake --build build
cd build && ctest --output-on-failure
```

### Compiler Support

| Compiler | Minimum Standard | Notes |
|----------|-----------------|-------|
| GCC | C++11 | Tested with C++11, 14, 17 |
| Clang / AppleClang | C++17 | |
| MSVC | C++17 | Tests require `<filesystem>` |

## Advanced Features

LunarLog provides additional capabilities for complex logging scenarios:

- **[Sub-Logger](Sub-Logger)** — nested pipelines with independent filters, enrichers, and sinks. Route error entries to a dedicated file while sending everything else to the console, all from a single logger. Configure via `subLogger()` in the [Fluent Builder](Fluent-Builder).
- **[Dynamic Configuration](Dynamic-Configuration)** — change log levels at runtime via `LevelSwitch` (lock-free atomic), or watch a JSON config file for automatic reloads via `watchConfig()`. Per-sink levels and filter rules can also be updated from the config file.

## Next Steps

- [Message Templates](Message-Templates) — learn the placeholder syntax
- [Format Specifiers](Format-Specifiers) — format numbers, dates, hex
- [Filtering](Filtering) — control which messages reach which sinks
- [Cookbook](Cookbook) — real-world usage patterns
