# Dynamic Configuration (Runtime Reload)

Change log levels, per-sink levels, and filter rules at runtime without restarting your application. Essential for production debugging.

## Quick Start

### LevelSwitch

```cpp
#include <lunar_log.hpp>
using namespace minta;

auto levelSwitch = std::make_shared<LevelSwitch>(LogLevel::INFO);
auto logger = LunarLog::configure()
    .minLevel(levelSwitch)
    .writeTo<ConsoleSink>("console")
    .build();

logger.debug("Hidden");                // filtered by INFO
levelSwitch->set(LogLevel::DEBUG);     // immediate effect
logger.debug("Visible!");              // now passes
```

### Config File Watcher

```cpp
auto logger = LunarLog::configure()
    .minLevel(LogLevel::INFO)
    .writeTo<ConsoleSink>("console")
    .writeTo<FileSink>("file", "app.log")
    .watchConfig("lunarlog.json", std::chrono::seconds(5))
    .build();
```

Edit `lunarlog.json` while the app runs — changes apply within the poll interval:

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

## LevelSwitch

A `LevelSwitch` is a shared, atomic log level that can be changed from any thread at any time.

### Creating

```cpp
// Default: INFO
auto sw = std::make_shared<LevelSwitch>();

// Explicit level
auto sw = std::make_shared<LevelSwitch>(LogLevel::WARN);
```

### Using with Logger

```cpp
auto logger = LunarLog::configure()
    .minLevel(sw)
    .writeTo<ConsoleSink>("console")
    .build();
```

### Changing at Runtime

```cpp
sw->set(LogLevel::DEBUG);   // immediate, thread-safe
LogLevel current = sw->get();
```

### Sharing Between Loggers

```cpp
auto sw = std::make_shared<LevelSwitch>(LogLevel::INFO);

auto logger1 = LunarLog::configure()
    .minLevel(sw)
    .writeTo<ConsoleSink>("console1")
    .build();

auto logger2 = LunarLog::configure()
    .minLevel(sw)
    .writeTo<FileSink>("file", "app.log")
    .build();

// One call changes both loggers
sw->set(LogLevel::DEBUG);
```

### Using with Global Logger

```cpp
auto sw = std::make_shared<LevelSwitch>(LogLevel::INFO);
minta::Log::configure()
    .minLevel(sw)
    .writeTo<ConsoleSink>("console")
    .build();

sw->set(LogLevel::DEBUG);
LUNAR_GDEBUG("Now visible globally");
```

## Config File Watcher

The watcher polls a JSON config file at a configurable interval and applies changes atomically.

### Builder API

```cpp
.watchConfig(path, interval)
```

- `path` — path to JSON config file (relative or absolute)
- `interval` — `std::chrono::duration` poll interval (e.g., `std::chrono::seconds(5)`)

### Config File Format

```json
{
    "minLevel": "DEBUG",
    "sinks": {
        "sink-name": { "level": "WARN" }
    },
    "filters": ["ERROR+", "INFO+ ~audit"]
}
```

All fields are optional. Only specified fields are changed; omitted fields keep their current values.

| Field | Type | Description |
|-------|------|-------------|
| `minLevel` | string | Global minimum log level (case-insensitive) |
| `sinks` | object | Per-sink level overrides by sink name |
| `filters` | array of strings | Compact filter rules (replaces all current filters) |

### Level Names

Case-insensitive: `"debug"`, `"DEBUG"`, `"Debug"` all work.

Valid levels: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`, `OFF`

### Graceful Degradation

| Scenario | Behavior |
|----------|----------|
| File doesn't exist | No changes, no error |
| File is malformed JSON | Warning logged, current settings kept |
| Unknown sink name in config | Silently ignored |
| Invalid level string | Warning logged, that field skipped |
| File deleted after initial load | No changes on next poll |

### Combining with LevelSwitch

You can use both `LevelSwitch` and `watchConfig` together. The config file watcher updates the global level, and `LevelSwitch` provides programmatic control:

```cpp
auto sw = std::make_shared<LevelSwitch>(LogLevel::INFO);
auto logger = LunarLog::configure()
    .minLevel(sw)
    .writeTo<ConsoleSink>("console")
    .watchConfig("lunarlog.json", std::chrono::seconds(5))
    .build();
```

## Production Workflow

1. App starts with `INFO` level in production
2. Bug reported → operator edits config file to `DEBUG`
3. App picks up change within poll interval → verbose logging starts
4. Bug diagnosed → operator reverts config to `INFO`
5. No restart, no downtime

## Thread Safety

- `LevelSwitch` uses `std::atomic<LogLevel>` with relaxed ordering (consistent with existing `setMinLevel()` pattern)
- `ConfigWatcher` runs a background polling thread with proper lifecycle management (mutex-guarded start/stop)
- Config application uses atomic operations for levels and COW for filter rules
- Safe to call `LevelSwitch::set()` from any thread at any time

## Implementation Notes

- Polling-based: checks file mtime every N seconds, no platform-specific watchers
- JSON parser is minimal and header-only — handles the config format, not a general-purpose parser
- Filter hot-reload uses the existing COW mechanism from v1.22.0
- The watcher thread shuts down cleanly on logger destruction

## API Reference

### LevelSwitch

```cpp
class LevelSwitch {
public:
    explicit LevelSwitch(LogLevel level = LogLevel::INFO);
    LogLevel get() const noexcept;
    void set(LogLevel level) noexcept;
};
```

### LoggerConfiguration additions

```cpp
class LoggerConfiguration {
    // ...existing methods...
    LoggerConfiguration& minLevel(std::shared_ptr<LevelSwitch> levelSwitch);
    LoggerConfiguration& watchConfig(const std::string& path,
        std::chrono::milliseconds interval);
};
```
