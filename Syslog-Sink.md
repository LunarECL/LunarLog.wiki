# Syslog Sink

POSIX syslog integration for forwarding log entries to the system log daemon.

## Quick Start

```cpp
#include "lunar_log.hpp"
#include <lunar_log/sink/syslog_sink.hpp>

minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::SyslogSink>("my-app");

logger.info("Application started");
logger.error("Connection refused to {host}", "host", "db-primary");
```

## Platform Availability

| Platform | Status |
|----------|--------|
| Linux | Supported |
| macOS / BSD | Supported |
| Windows | Not available — definitions are silently excluded (`#ifndef _WIN32`), no compile-time `#error` |

On Windows, `syslog_sink.hpp` emits no SyslogSink definitions (guarded by `#ifndef _WIN32`). Use `FileSink` or a custom EventLog sink on Windows.

## SyslogOptions

```cpp
minta::SyslogOptions opts;
opts.setFacility(LOG_LOCAL0)    // default: LOG_USER
    .setLogopt(LOG_PID | LOG_NDELAY)  // default: LOG_PID | LOG_NDELAY
    .setIncludeLevel(true);     // prefix messages with "[LEVEL] "

logger.addSink<minta::SyslogSink>("my-daemon", opts);
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `facility_` | `int` | `LOG_USER` | Syslog facility code |
| `logopt_` | `int` | `LOG_PID \| LOG_NDELAY` | Options passed to `openlog()` |
| `includeLevel_` | `bool` | `false` | Prefix messages with `[LEVEL] ` |

## Level Mapping

| LunarLog Level | Syslog Priority |
|---------------|-----------------|
| `TRACE` | `LOG_DEBUG` |
| `DEBUG` | `LOG_DEBUG` |
| `INFO` | `LOG_INFO` |
| `WARN` | `LOG_WARNING` |
| `ERROR` | `LOG_ERR` |
| `FATAL` | `LOG_CRIT` |

## Fluent Builder

```cpp
auto logger = minta::LunarLog::configure()
    .minLevel(minta::LogLevel::INFO)
    .writeTo<minta::SyslogSink>("my-app")
    .writeTo<minta::ConsoleSink>()
    .build();
```

## Viewing Syslog Output

**Linux:**
```bash
tail -f /var/log/syslog
journalctl -f -t my-app
```

**macOS:**
```bash
log stream --predicate 'process == "my-app"' --level debug
```

## Lifecycle

- `openlog()` is called in the constructor.
- `closelog()` is called when the last SyslogSink instance is destroyed.
- The identity is stored in a process-global static buffer (`globalIdent()`, `static char buf[256]`) protected by `identMutex()`, not a per-instance `std::string` member.

## Thread Safety

- `syslog()` is thread-safe on POSIX systems (per POSIX.1-2001).
- `SyslogSink::write()` also uses `std::lock_guard<std::mutex> lock(identMutex())` to serialize access around process-global ident/openlog state.

## API Reference

### SyslogSink

| Method | Description |
|--------|-------------|
| `SyslogSink(ident)` | Construct with identity string and default options |
| `SyslogSink(ident, opts)` | Construct with identity string and custom options |
| `write(entry)` | Send entry to syslog |
| `toSyslogPriority(level)` | Static: convert LogLevel to syslog priority |

See also: [Getting Started](Getting-Started), [Named Sinks & Tag Routing](Named-Sinks-and-Tag-Routing)
