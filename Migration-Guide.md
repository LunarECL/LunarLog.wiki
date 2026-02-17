# Migration Guide

Breaking changes and notable behavior changes by version.

## v1.14.0 — Indexed Parameters

No breaking changes. New indexed/positional placeholder system added alongside existing named placeholders.

### New Features

- **Indexed placeholders**: `{0}`, `{1}`, … reference arguments by position
- **Reuse**: same index can appear multiple times (`{0} bought {1} for {0}`)
- **Mixed mode**: named and indexed placeholders coexist with deterministic slot assignment
- **Out-of-range fallback**: renders empty without disrupting later named mappings
- **Structured output**: deduplicated properties in JSON; XML keys mapped to `_0`, `_1`, …
- **Locale-safe**: per-sink localized re-render preserves argument alignment with skipped indexed placeholders

### Usage

```cpp
logger.info("{0} bought {1} for {0}", "Alice", "coffee");
// → Alice bought coffee for Alice

logger.info("{0} is {role}", "Alice", "role", "admin");
// → Alice is admin
```

### Migration Notes

- Existing templates are unaffected — indexed placeholders are additive
- Format specifiers and pipe transforms work with indexed placeholders (`{0:.2f}`, `{0|upper}`)

---

## v1.12.0 — Rolling File Sink

No breaking changes. New `RollingFileSink` and `RollingPolicy` classes added.

### New APIs

- `RollingPolicy::size(path, maxBytes)` / `::daily(path)` / `::hourly(path)` — rotation policy factories
- `RollingPolicy::maxFiles(n)` / `.maxSize(bytes)` / `.maxTotalSize(bytes)` — cleanup configuration
- `RollingFileSink` — production-grade sink with size/time/hybrid rotation

### Usage

```cpp
logger.addSink<minta::RollingFileSink>(
    minta::RollingPolicy::daily("logs/app.log").maxFiles(30));
```

### Migration Notes

- No existing code needs changes — `RollingFileSink` is a new sink alongside `FileSink` and `ConsoleSink`
- Works with named sinks, tag routing, and compact filters
- Files opened in binary mode for cross-platform byte counting consistency

---

## v1.11.0 — Compact Filter Syntax

No breaking changes. New compact filter API added.

### New APIs

- `LunarLog::filter(const std::string& compactExpr)` — parse compact shorthand, add as global filter rules
- `SinkProxy::filter(const std::string& compactExpr)` — parse compact shorthand, add as per-sink filter rules (atomic batch)
- `ISink::addFilterRules(std::vector<FilterRule>)` — atomic batch rule addition

### Compact Syntax

```cpp
logger.filter("WARN+ ~timeout !~heartbeat ctx:env=prod");
```

| Pattern | Meaning |
|---------|---------|
| `WARN+` | `level >= WARN` |
| `~keyword` | `message contains 'keyword'` |
| `!~keyword` | `not message contains 'keyword'` |
| `ctx:key` | `context has 'key'` |
| `ctx:key=val` | `context key == 'val'` |
| `tpl:pattern` / `!tpl:pattern` | Template equals / not equals |

### Migration Notes

- No existing code needs changes — compact syntax is a new API alongside existing `addFilterRule()`
- `WARNING` accepted as alias for `WARN` in compact syntax
- Values containing single quotes are rejected (DSL limitation) — use `addFilterRule()` or predicate `setFilter()`

---

## v1.10.0 — Scoped Context (LogScope)

No breaking changes. New RAII scoped context API added.

### New APIs

- `LunarLog::scope({{"key", "value"}, ...})` — create RAII scoped context, returns `LogScope`
- `LogScope::add(key, value)` — append pairs after construction (chainable)
- `LogScope` move constructor / move assignment — transfer ownership

### Design Notes

- **Thread-wide scope** — `LogScope` uses a `thread_local` scope stack shared across all `LunarLog` instances on the same thread
- **Inner shadows outer** — duplicate keys in nested scopes: innermost value used, outer restored on exit
- **Merges with global context** — scoped context overlays `setContext()` pairs; scoped wins for duplicate keys

### LogScope vs ContextScope

`LogScope` is the recommended approach for new code:

| Feature | `LogScope` (new) | `ContextScope` (existing) |
|---------|-----------|----------------|
| Multiple keys | ✅ initializer list + `add()` | ❌ one key per scope |
| Mechanism | thread_local stack | `setContext` / `clearContext` |
| Scope | Thread-wide | Per-logger |
| Move semantics | ✅ move-only | ❌ non-movable |

### Migration Notes

- No existing code needs changes — `ContextScope` still works as before
- `LogScope` is a new class, not a replacement for `ContextScope`
- If you use multiple loggers on one thread, be aware that `LogScope` context is visible to all of them

---

## v1.9.0 — Pipe Transforms

No breaking changes. New pipe transform syntax added.

### Pipe Transforms

- `{name|transform}` syntax for post-format value transformations
- `{name|t1|t2}` chaining (left-to-right)
- `{name:spec|transform}` combining with format specifiers (spec applied first)
- `{@name|transform}` combining with operators
- 18 built-in transforms: `upper`, `lower`, `trim`, `truncate:N`, `pad:N`, `padl:N`, `quote`, `comma`, `hex`, `oct`, `bin`, `bytes`, `duration`, `pct`, `json`, `type`, `expand`, `str`
- `expand` and `str` transforms are operator aliases for `@` and `$`
- Unknown transforms pass through unchanged (fail-open)

### New Fields

- `PlaceholderProperty::transforms` — `std::vector<std::string>` recording transform names on each property
- `detail::Transform` struct — `{name, arg}` for parsed transform tokens
- `detail::parseTransforms()` / `detail::applyTransforms()` — pipeline functions

### Migration Notes

- No existing code needs changes — the `|` character was not previously valid in placeholder names
- `PlaceholderProperty` has a new `transforms` field (default empty vector)
- If you construct `PlaceholderProperty` directly, add the `transforms` field
- Templates containing `|` in placeholder names will now be parsed as transforms

---

## v1.8.0 — Named Sinks & Tag Routing

No breaking changes. New APIs added:

### Named Sinks

- `named(const std::string& name)` / `SinkName` — tag type for naming sinks at registration
- `addSink<SinkType>(named("name"), args...)` — register a named sink
- `addSink<SinkType>(const std::string& name, args...)` — string overload
- `addCustomSink(const std::string& name, std::unique_ptr<ISink> sink)` — named custom sink
- `sink(const std::string& name)` — returns `SinkProxy` for fluent configuration
- Unnamed sinks are auto-named `"sink_0"`, `"sink_1"`, etc.

### SinkProxy

Fluent API returned by `logger.sink("name")`:
- `level()`, `filterRule()`, `filter()`, `locale()`, `formatter()`
- `only()`, `except()` — tag routing (see below)
- `clearFilter()`, `clearFilterRules()`, `clearFilters()`, `clearTagFilters()`

### Tag Routing

- `[tag]` prefix syntax in message templates — tags are parsed and stripped from the rendered message
- `ISink::addOnlyTag()` / `addExceptTag()` — per-sink tag routing
- `ISink::clearOnlyTags()` / `clearExceptTags()` / `clearTagFilters()` — clear tag filters
- `ISink::shouldAcceptTags()` — tag evaluation (called internally by the filter pipeline)
- `LogEntry::tags` — new `std::vector<std::string>` field on log entries
- `JsonFormatter` includes `"tags"` array in output
- `XmlFormatter` includes `<tags>` element in output

### Migration Notes

- No existing code needs changes — all new features are opt-in
- `LogEntry` constructor has new optional parameters (`tags`, with default empty vector)
- If you construct `LogEntry` directly (custom sinks/formatters), the new parameters are defaulted

## v1.6.0 — Culture-Specific Formatting

### Breaking: `:d`, `:f`, `:t` format specs now produce date/time output

**Before (v1.5.0 and earlier):** These specs were no-ops — the value was returned unchanged.

```cpp
logger.info("{val:d}", "val", 42);
// Before: "42" (no-op, value as-is)
```

**After (v1.6.0):** These specs format the value as a date/time from a Unix timestamp.

```cpp
logger.info("{val:d}", "val", 42);
// After: "01/01/1970" (42 seconds after epoch)
```

**If you used `:d` for decimal integer formatting** (like C#), your output will change. Use `{val}` without a spec for plain integer output, or `{val:04}` for zero-padded integers.

### New: Locale API

New methods added (no breaking changes):
- `setLocale(const std::string&)`
- `getLocale()`
- `setSinkLocale(size_t, const std::string&)`

Default locale is `"C"` — existing code behaves identically.

## v1.5.0 — Filtering

No breaking changes. New filtering API added:
- `setFilter()`, `clearFilter()`, `addFilterRule()`, `clearFilterRules()`, `clearAllFilters()`
- Per-sink: `setSinkLevel()`, `setSinkFilter()`, `addSinkFilterRule()`, etc.

## v1.4.0 — Template Handling

### New: `LogEntry` constructor

`LogEntry` now has an explicit constructor instead of aggregate initialization. If you were constructing `LogEntry` directly (custom sinks), update to use the constructor:

```cpp
// Before (aggregate init — still works but fragile)
LogEntry entry{level, message, timestamp, ...};

// After (explicit constructor — preferred)
LogEntry entry(level, message, timestamp, templateStr, templateHash,
               arguments, file, line, function, customContext, properties, locale);
```

### New: JSON/XML fields

`messageTemplate` and `templateHash` are now included in JSON and XML output. This is additive — no existing fields changed.

## v1.3.0 — @ and $ Operators

No breaking changes. Operators are opt-in via `{@name}` / `{$name}` syntax. Existing templates without operators behave identically.

## v1.2.0 — Suffix Formatting

No breaking changes. New format specifiers added: `.Nf`, `X`/`x`, `C`, `P`, `E`/`e`, `0N`.

## v1.1.0 — Single Header

No breaking changes. Added `single_include/lunar_log.hpp` and generator script.

## v1.0.0 — Initial Release

First public release. Core features:
- Log levels (TRACE through FATAL)
- Message templates with named placeholders
- Human-readable, JSON, XML formatters
- Console and file sinks
- Thread-safe logging
- Context capture
- Rate limiting
- Escaped brackets
