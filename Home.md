# LunarLog Documentation

Header-only C++ logging library with structured logging, pluggable formatters, and flexible filtering. C++11/14/17.

## Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first log, build setup |
| [API Reference](API-Reference) | Every public method with signatures, parameters, and examples |
| [Message Templates](Message-Templates) | Named placeholders, escaping, operators |
| [Human-Readable Output Templates](Human-Readable-Output-Templates) | Custom formatting for human-readable sinks |
| [Format Specifiers](Format-Specifiers) | Numbers, hex, currency, percentage, padding |
| [Pipe Transforms](Pipe-Transforms) | Post-format transforms: upper, comma, bytes, duration, chaining |
| [Culture-Specific Formatting](Culture-Specific-Formatting) | Locale-aware numbers, dates, times |
| [Named Sinks & Tag Routing](Named-Sinks-and-Tag-Routing) | Named sink management, tag-based message routing |
| [Rolling File Sink](Rolling-File-Sink) | Size/time/hybrid log rotation with cleanup policies |
| [Compact Filter](Compact-Filter) | Grep-inspired shorthand: `WARN+`, `~keyword`, `ctx:key=val` |
| [Filtering](Filtering) | Per-sink levels, predicates, DSL rules |
| [Structured Output](Structured-Output) | JSON/XML formatters, template hashing, caching |
| [Context Capture](Context-Capture) | Global context, scoped context |
| [Scoped Context (LogScope)](Scoped-Context) | RAII thread-wide scoped context with nesting, shadowing, move semantics |
| [Custom Sinks & Formatters](Custom-Sinks-and-Formatters) | Extending LunarLog |
| [Thread Safety](Thread-Safety) | Concurrency contract, do's and don'ts |
| [Rate Limiting](Rate-Limiting) | Built-in flood protection |
| [Cookbook](Cookbook) | Real-world recipes and patterns |
| [Contributing](Contributing) | How to contribute to LunarLog |
| [Migration Guide](Migration-Guide) | Breaking changes by version |


## Recent Release

### v1.14.0 — Indexed Placeholder Alignment Fix

- Fixes placeholder value alignment when localized rendering hits out-of-range indexed placeholders.
- Adds regression test coverage for mixed indexed/named placeholder mappings with per-sink locale overrides.
- Updates indexed placeholder docs in README and API/Message template wiki pages.
- Adds migration notes for the behavior change.


## Quick Links

- [GitHub Repository](https://github.com/LunarECL/LunarLog)
- [Releases](https://github.com/LunarECL/LunarLog/releases)
- [Examples](https://github.com/LunarECL/LunarLog/tree/master/examples)
- [Single Header](https://github.com/LunarECL/LunarLog/blob/master/single_include/lunar_log.hpp)
