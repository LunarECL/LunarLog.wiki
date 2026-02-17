# Rolling File Sink

Production-grade log file rotation with size-based, time-based, and hybrid policies.

## Quick Start

```cpp
#include "lunar_log.hpp"

minta::LunarLog logger(minta::LogLevel::INFO);

// Size-based: rotate at 10MB, keep 5 files
logger.addSink<minta::RollingFileSink>(
    minta::RollingPolicy::size("logs/app.log", 10 * 1024 * 1024).maxFiles(5));
```

## Rotation Policies

### Size-Based

Rotate when the current file exceeds a byte threshold:

```cpp
auto policy = minta::RollingPolicy::size("logs/app.log", 10 * 1024 * 1024);
// Files: app.log → app.001.log → app.002.log → ...
```

### Time-Based (Daily)

Rotate once per calendar day:

```cpp
auto policy = minta::RollingPolicy::daily("logs/app.log");
// Files: app.log → app.2025-02-17.log → app.2025-02-18.log → ...
```

### Time-Based (Hourly)

Rotate once per hour:

```cpp
auto policy = minta::RollingPolicy::hourly("logs/app.log");
// Files: app.log → app.2025-02-17.14.log → app.2025-02-17.15.log → ...
```

### Hybrid (Size + Time)

Rotate on size OR time, whichever comes first:

```cpp
auto policy = minta::RollingPolicy::daily("logs/app.log").maxSize(50 * 1024 * 1024);
// Files: app.log → app.2025-02-17.001.log → app.2025-02-17.002.log → ...
// New day resets sequence: app.2025-02-18.001.log
```

## Cleanup Policies

### maxFiles

Keep at most N rolled files. Oldest (by modification time) are deleted first:

```cpp
minta::RollingPolicy::size("app.log", 10 * 1024 * 1024).maxFiles(5);
// Keeps at most 5 rolled files + current active file
```

### maxTotalSize

Keep total rolled file size under a byte budget:

```cpp
minta::RollingPolicy::size("app.log", 1024 * 1024).maxTotalSize(100 * 1024 * 1024);
// Total rolled files stay under 100MB
```

Both can be combined:

```cpp
minta::RollingPolicy::daily("app.log")
    .maxFiles(30)
    .maxTotalSize(500 * 1024 * 1024);
```

## File Naming

| Mode | Active | Rolled |
|------|--------|--------|
| Size-only | `app.log` | `app.001.log`, `app.002.log` |
| Daily | `app.log` | `app.2025-02-17.log` |
| Hourly | `app.log` | `app.2025-02-17.14.log` |
| Hybrid (daily+size) | `app.log` | `app.2025-02-17.001.log` |
| No extension | `app` | `app.001`, `app.002` |

## Integration with Other Features

### Named Sinks

```cpp
logger.addSink<minta::RollingFileSink>(
    minta::named("app-log"),
    minta::RollingPolicy::daily("logs/app.log").maxFiles(30));

logger.addSink<minta::RollingFileSink>(
    minta::named("errors"),
    minta::RollingPolicy::size("logs/errors.log", 5 * 1024 * 1024).maxFiles(3));

// Apply filters per sink
logger.sink("errors").filter("ERROR+");
```

### Custom Formatters

```cpp
// JSON formatter via template
logger.addSink<minta::RollingFileSink, minta::JsonFormatter>(
    minta::RollingPolicy::size("logs/app.json", 10 * 1024 * 1024));

// Or via useFormatter on a custom sink
auto sink = minta::detail::make_unique<minta::RollingFileSink>(policy);
sink->useFormatter<minta::XmlFormatter>();
logger.addCustomSink(std::move(sink));
```

**Note:** `useFormatter()` must be called during initialization only, before any calls to `write()`.

## Behavior Details

### Lazy File Creation

The log file is not created until the first message is written. If your application starts but never logs, no file appears on disk.

### Directory Auto-Creation

Directories in the path are created automatically (recursive `mkdir`):

```cpp
// Creates logs/app/ directories if they don't exist
minta::RollingPolicy::daily("logs/app/server.log");
```

### Process Restart

On first write after restart, existing rolled files are discovered by scanning the directory. This ensures:
- `maxFiles` cleanup accounts for pre-existing rolled files
- Size-based sequence numbers continue from the last known index
- Files are ordered by modification time for correct cleanup

### Rename Failure

If renaming the active file fails during rotation (e.g., permission error), a warning is printed to stderr. The active file continues receiving writes. The failed rename does not corrupt the rolled file tracking.

## Thread Safety

- All writes and rotations are protected by a mutex
- Concurrent `write()` calls from multiple threads are safe
- `useFormatter()` is **not** thread-safe with concurrent `write()` — call during init only

## Platform Notes

- **Windows (MSVC):** Files are opened in binary mode to ensure consistent byte counting for size-based rotation
- **C++11 compatible:** No `<filesystem>` dependency — uses `stat()`/`mkdir()` on POSIX, `_stat()`/`_mkdir()` on MSVC
- **Directory scanning:** `opendir`/`readdir` on POSIX, `_findfirst`/`_findnext` on MSVC

## API Reference

### RollingPolicy

| Method | Description |
|--------|-------------|
| `RollingPolicy::size(path, maxBytes)` | Size-based rotation |
| `RollingPolicy::daily(path)` | Daily time-based rotation |
| `RollingPolicy::hourly(path)` | Hourly time-based rotation |
| `.maxFiles(n)` | Keep at most N rolled files |
| `.maxSize(bytes)` | Max file size (enables hybrid with time) |
| `.maxTotalSize(bytes)` | Max total size of all rolled files |

### RollingFileSink

| Method | Description |
|--------|-------------|
| `RollingFileSink(policy)` | Construct with a RollingPolicy |
| `useFormatter<T>()` | Set formatter type (init-time only) |
| `write(entry)` | Write a log entry (thread-safe) |

See also: [Named Sinks](Named-Sinks-and-Tag-Routing), [Compact Filter](Compact-Filter), [API Reference](API-Reference)
