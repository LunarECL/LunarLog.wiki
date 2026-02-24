# LunarLog Documentation

Header-only C++ logging library with structured logging, pluggable formatters, and flexible filtering. C++11/14/17.

## Getting Started

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first log, build setup |
| [API Reference](API-Reference) | Every public method with signatures, parameters, and examples |
| [Cookbook](Cookbook) | Real-world recipes and patterns |

## Core Concepts

| Page | Description |
|------|-------------|
| [Message Templates](Message-Templates) | Named & indexed placeholders, alignment, escaping, operators |
| [Format Specifiers](Format-Specifiers) | Numbers, hex, currency, percentage, padding |
| [Pipe Transforms](Pipe-Transforms) | Post-format transforms: upper, comma, bytes, duration, chaining |
| [Human-Readable Output Templates](Human-Readable-Output-Templates) | Custom formatting for human-readable sinks |
| [Culture-Specific Formatting](Culture-Specific-Formatting) | Locale-aware numbers, dates, times |

## Sinks

| Page | Description |
|------|-------------|
| [Named Sinks & Tag Routing](Named-Sinks-and-Tag-Routing) | Named sink management, tag-based message routing |
| [Rolling File Sink](Rolling-File-Sink) | Size/time/hybrid log rotation with cleanup policies |
| [Async Sink](Async-Sink) | Non-blocking async decorator with bounded queue and overflow policies |
| [Batched Sink](Batched-Sink) | Batched delivery base class with timer, retry, and flush hooks |
| [Syslog Sink](Syslog-Sink) | POSIX syslog integration with facility and level mapping |
| [HTTP Sink](HTTP-Sink) | Batched HTTP/HTTPS log delivery with JSONL payloads |
| [Color Console Sink](Color-Console-Sink) | ANSI-colored console output with per-level colors and TTY auto-detection |
| [Callback Sink](Callback-Sink) | Deliver log entries to user callbacks |
| [Sub-Logger](Sub-Logger) | Nested pipelines with independent filters, enrichers, and sinks |
| [Dynamic Configuration](Dynamic-Configuration) | Change log levels, per-sink levels, and filters at runtime |
| [Building Your Own Sink](Building-Your-Own-Sink) | Implement custom sinks: ISink → BaseSink → BatchedSink → AsyncSink |

## Filtering & Context

| Page | Description |
|------|-------------|
| [Filtering](Filtering) | Per-sink levels, predicates, DSL rules |
| [Compact Filter](Compact-Filter) | Grep-inspired shorthand: `WARN+`, `~keyword`, `ctx:key=val` |
| [Context Capture](Context-Capture) | Global context, scoped context |
| [Scoped Context (LogScope)](Scoped-Context) | RAII thread-wide scoped context with nesting, shadowing, move semantics |
| [Enrichers](Enrichers) | Auto-attach metadata (thread ID, PID, hostname, custom) to every entry |
| [Exception Attachment](Exception-Attachment) | Attach exceptions with nested unwinding and type demangling |

## Structured Output

| Page | Description |
|------|-------------|
| [Structured Output](Structured-Output) | JSON/XML formatters, template hashing, caching |
| [Compact JSON Formatter](Compact-JSON-Formatter) | JSONL output for log pipelines (ELK, Datadog, Loki) |

## Configuration & API

| Page | Description |
|------|-------------|
| [Fluent Builder](Fluent-Builder) | Declarative logger configuration via `LunarLog::configure()` |
| [Global Logger](Global-Logger) | Process-wide static logger facade (`minta::Log`) and `LUNAR_G*` macros |
| [Source Location Macros](Source-Location-Macros) | `LUNAR_INFO` etc. — capture file/line/function automatically |
| [Rate Limiting](Rate-Limiting) | Built-in flood protection |
| [Thread Safety](Thread-Safety) | Concurrency contract, do's and don'ts |
| [Custom Sinks & Formatters](Custom-Sinks-and-Formatters) | Extending LunarLog |

## Performance & Comparison

| Page | Description |
|------|-------------|
| [Benchmark Suite](Benchmark-Suite) | Build, run, and interpret performance benchmarks |
| [Performance Tuning](Performance-Tuning) | CI benchmark data and practical tuning guidance |
| [Comparison](Comparison) | Honest comparison with spdlog, Boost.Log, and glog |
| [Migrating from spdlog](Migrating-from-spdlog) | Step-by-step API mapping and migration checklist |

## Internals & Contributing

| Page | Description |
|------|-------------|
| [Copy-on-Write Optimization](Copy-on-Write-Optimization) | v1.22.0 internal CoW optimization design and performance impact |
| [Migration Guide](Migration-Guide) | Breaking changes by version |
| [Contributing](Contributing) | How to contribute to LunarLog |

## Latest Releases

- **v1.29.0**: Sync-first core architecture, ASan/TSan/UBSan CI, Conan recipe, spdlog benchmark comparison
- **v1.28.0**: Dynamic log level (`LevelSwitch`), config file watcher (`watchConfig`), minimal JSON parser
- **v1.27.0**: Sub-Logger / Nested Pipeline (`SubLoggerSink`, `SubLoggerConfiguration`, `subLogger()` builder)
- **v1.26.3**: Lazy thread start for async/batched sinks
- **v1.26.2**: Sparse indexed KV guard
- **v1.26.1**: Key-value argument support
- **v1.26.0**: `CallbackSink`, `ConsoleStream` (`stdout`/`stderr` selection), `minta::Log` global logger + `LUNAR_G*` macros
- **v1.25.0**: `AsyncSink`, `BatchedSink`, `SyslogSink`, `HttpSink`
- **v1.24.0**: `ColorConsoleSink` with ANSI colors, TTY auto-detection, `NO_COLOR` support

## Quick Links

- [GitHub Repository](https://github.com/LunarECL/LunarLog)
- [Releases](https://github.com/LunarECL/LunarLog/releases)
- [Examples](https://github.com/LunarECL/LunarLog/tree/master/examples)
- [Single Header](https://github.com/LunarECL/LunarLog/blob/master/single_include/lunar_log.hpp)
