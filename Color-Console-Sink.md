# ColorConsoleSink

`ColorConsoleSink` is a drop-in alternative to `ConsoleSink` that colorizes the `[LEVEL]` bracket in log output using ANSI escape codes. The message body is left uncolored for readability.

## Basic Usage

```cpp
#include "lunar_log.hpp"

// Fluent builder
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::TRACE)
    .writeTo<minta::ColorConsoleSink>("color-console")
    .build();

logger.trace("Connecting to {host}", "host", "db-01");   // dim
logger.debug("Cache hit for key {k}", "k", "user:42");   // cyan
logger.info("Server started on port {port}", "port", 8080); // green
logger.warn("Disk usage at {pct}%", "pct", 87);          // yellow
logger.error("Connection refused: {host}", "host", "db-01"); // red
logger.fatal("Unrecoverable error: {msg}", "msg", "OOM");  // bold red

// Imperative API
minta::LunarLog logger2(minta::LogLevel::TRACE, false);
logger2.addSink<minta::ColorConsoleSink>();
logger2.info("Hello, color!");
```

## Color Scheme

| Level | ANSI Code | Appearance |
|-------|-----------|------------|
| TRACE | `\033[2m`    | dim |
| DEBUG | `\033[36m`   | cyan |
| INFO  | `\033[32m`   | green |
| WARN  | `\033[33m`   | yellow |
| ERROR | `\033[31m`   | red |
| FATAL | `\033[1;31m` | bold red |

Only the `[LEVEL]` bracket is colorized. The timestamp, message body, and structured fields remain uncolored.

## Color Auto-Detection

Color is automatically disabled when:

| Condition | Why |
|-----------|-----|
| stdout is not a TTY (piped / redirected) | `isatty(fileno(stdout)) == 0` on Unix; no console handle on Windows |
| `NO_COLOR` env var is set (any value) | [NO_COLOR standard](https://no-color.org/) |
| `LUNAR_LOG_NO_COLOR` env var is non-empty | Project-specific override |

```bash
# Disable color via NO_COLOR (any value works)
NO_COLOR=1 ./my_app

# Disable via LUNAR_LOG_NO_COLOR (non-empty)
LUNAR_LOG_NO_COLOR=1 ./my_app

# Pipe output — color auto-disabled
./my_app | grep ERROR
```

## Runtime Toggle

Override auto-detection at any time:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ColorConsoleSink>("color-console");

// Force color on (e.g. when writing to a file that will be displayed in a terminal)
logger.getSink("color-console")->setColor(true);

// Force color off
logger.getSink("color-console")->setColor(false);

// Query current state
bool enabled = logger.getSink("color-console")->isColorEnabled();
```

## Static Utilities

`colorize()` and `getColorCode()` are public static methods for testability:

```cpp
// Colorize a pre-formatted string
std::string line = "2026-02-19 12:00:00.000 [INFO] Hello world";
std::string colored = minta::ColorConsoleSink::colorize(line, minta::LogLevel::INFO);
// → "2026-02-19 12:00:00.000 \033[32m[INFO]\033[0m Hello world"

// Get the ANSI code for a level
const char* code = minta::ColorConsoleSink::getColorCode(minta::LogLevel::ERROR);
// → "\033[31m"
```

## Windows Support

On Windows 10+, `ColorConsoleSink` automatically enables `ENABLE_VIRTUAL_TERMINAL_PROCESSING` so ANSI escape codes render correctly in `cmd.exe` and PowerShell. On older Windows or when the console handle is unavailable, color is disabled gracefully.

## Design Notes

- **Bracket-only colorization** — only `[LEVEL]` is wrapped with ANSI codes. If a custom formatter omits the bracket, `colorize()` silently passes through the text unchanged.
- **Thread-safe toggle** — `m_colorEnabled` is `std::atomic<bool>`; reads/writes are lock-free.
- **`write()` override** — `BaseSink` has no post-format hook, so `ColorConsoleSink` overrides `write()` to inject colorization between `format()` and `transport()`. Filter and tag checks happen upstream in `LogManager` before `write()` is called.
- **C++11 compatible** — no C++14/17 features used.

## See Also

- [Getting Started](Getting-Started) — installation and quick start
- [API Reference — Built-in Sinks](API-Reference#built-in-sinks)
- [Custom Sinks and Formatters](Custom-Sinks-and-Formatters)
