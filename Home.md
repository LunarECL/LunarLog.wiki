# LunarLog Documentation

Header-only C++ logging library with structured logging, pluggable formatters, and flexible filtering. C++11/14/17.

## Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first log, build setup |
| [API Reference](API-Reference) | Every public method with signatures, parameters, and examples |
| [Message Templates](Message-Templates) | Named & indexed placeholders, alignment, escaping, operators |
| [Human-Readable Output Templates](Human-Readable-Output-Templates) | Custom formatting for human-readable sinks |
| [Format Specifiers](Format-Specifiers) | Numbers, hex, currency, percentage, padding |
| [Pipe Transforms](Pipe-Transforms) | Post-format transforms: upper, comma, bytes, duration, chaining |
| [Culture-Specific Formatting](Culture-Specific-Formatting) | Locale-aware numbers, dates, times |
| [Named Sinks & Tag Routing](Named-Sinks-and-Tag-Routing) | Named sink management, tag-based message routing |
| [Rolling File Sink](Rolling-File-Sink) | Size/time/hybrid log rotation with cleanup policies |
| [Async Sink](Async-Sink) | Non-blocking async decorator with bounded queue and overflow policies |
| [Batched Sink](Batched-Sink) | Abstract batched delivery base class with timer, retry, and flush hooks |
| [Syslog Sink](Syslog-Sink) | POSIX syslog integration with facility and level mapping |
| [HTTP Sink](HTTP-Sink) | Batched HTTP/HTTPS log delivery with JSONL payloads |
| [Color Console Sink](Color-Console-Sink) | ANSI-colored console output with per-level colors and TTY auto-detection |
| [Callback Sink](Callback-Sink) | Deliver log entries to user callbacks (`EntryCallback`, `StringCallback`) |
| [Global Logger](Global-Logger) | Process-wide static logger facade (`minta::Log`) and `LUNAR_G*` macros |
| [Exception Attachment](Exception-Attachment) | Attach exceptions to log calls with nested unwinding and type demangling |
| [Enrichers](Enrichers) | Auto-attach metadata (thread ID, PID, hostname, environment, custom) to every entry |
| [Source Location Macros](Source-Location-Macros) | Convenience macros (`LUNAR_INFO`, etc.) that capture file/line/function automatically |
| [Fluent Builder](Fluent-Builder) | Declarative logger configuration via `LunarLog::configure()` with fluent chaining |
| [Compact Filter](Compact-Filter) | Grep-inspired shorthand: `WARN+`, `~keyword`, `ctx:key=val` |
| [Compact JSON Formatter](Compact-JSON-Formatter) | JSONL output for log pipelines (ELK, Datadog, Loki) |
| [Filtering](Filtering) | Per-sink levels, predicates, DSL rules |
| [Structured Output](Structured-Output) | JSON/XML formatters, template hashing, caching |
| [Context Capture](Context-Capture) | Global context, scoped context |
| [Scoped Context (LogScope)](Scoped-Context) | RAII thread-wide scoped context with nesting, shadowing, move semantics |
| [Custom Sinks & Formatters](Custom-Sinks-and-Formatters) | Extending LunarLog |
| [Thread Safety](Thread-Safety) | Concurrency contract, do's and don'ts |
| [Rate Limiting](Rate-Limiting) | Built-in flood protection |
| [Benchmark Suite](Benchmark-Suite) | Performance benchmarks: build, run, interpret results, CI integration |
| [Performance Tuning](Performance-Tuning) | CI benchmark data and practical tuning guidance |
| [Comparison](Comparison) | Honest comparison with spdlog, Boost.Log, and glog |
| [Migrating from spdlog](Migrating-from-spdlog) | Step-by-step API mapping and migration checklist |
| [Building Your Own Sink](Building-Your-Own-Sink) | Implement custom sinks with ISink, BaseSink, BatchedSink, AsyncSink |
| [Copy-on-Write Optimization](Copy-on-Write-Optimization) | v1.22.0 internal CoW optimization design and performance impact |
| [Cookbook](Cookbook) | Real-world recipes and patterns |
| [Contributing](Contributing) | How to contribute to LunarLog |
| [Migration Guide](Migration-Guide) | Breaking changes by version |


## Latest Release

- **v1.26.0**: `CallbackSink`, `ConsoleStream` (`stdout`/`stderr` selection), `minta::Log` global static logger + `LUNAR_G*` macros. See [Callback Sink](Callback-Sink), [Global Logger](Global-Logger), [API Reference](API-Reference).
- **v1.25.0**: `AsyncSink`, `BatchedSink`, `SyslogSink`, `HttpSink` — async decorator, batched delivery, POSIX syslog, HTTP/HTTPS log shipping. See [Async Sink](Async-Sink), [Batched Sink](Batched-Sink), [Syslog Sink](Syslog-Sink), [HTTP Sink](HTTP-Sink).
- **v1.24.0**: `ColorConsoleSink` — ANSI-colored console output with per-level colors, TTY auto-detection, `NO_COLOR` standard support. GitHub templates, Codecov integration. See [Color Console Sink](Color-Console-Sink).
- **v1.23.0**: LogEntry lightweight refactor — exception fields extracted into `unique_ptr<ExceptionInfo>` (breaking change for custom formatters). See [Migration Guide](Migration-Guide).
- **v1.22.0**: copy-on-write optimization for filter/template/tag snapshot paths (internal, no API changes). See [Copy-on-Write Optimization](Copy-on-Write-Optimization).

## Quick Links

- [GitHub Repository](https://github.com/LunarECL/LunarLog)
- [Releases](https://github.com/LunarECL/LunarLog/releases)
- [Examples](https://github.com/LunarECL/LunarLog/tree/master/examples)
- [Single Header](https://github.com/LunarECL/LunarLog/blob/master/single_include/lunar_log.hpp)
