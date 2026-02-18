# Compact JSON Formatter

JSONL output optimized for log collection pipelines (ELK, Datadog, Loki). Produces smaller payloads than the full JSON formatter by using short property names and flattening properties to top level.

## Quick Start

```cpp
logger.addSink<minta::FileSink, minta::CompactJsonFormatter>("logs/app.jsonl");
```

**Output:**
```json
{"@t":"2026-02-18T00:30:05.123Z","@l":"WRN","@mt":"Connection to {host} failed","@i":"a1b2c3d4","host":"db-01"}
```

## Key Mapping

| Key | Meaning | Notes |
|-----|---------|-------|
| `@t` | Timestamp | ISO 8601, UTC, millisecond precision |
| `@l` | Level | 3-char: `TRC`, `DBG`, `INF`, `WRN`, `ERR`, `FTL`. **Omitted for INFO** |
| `@mt` | Message template | Raw template string |
| `@m` | Rendered message | Optional, off by default |
| `@i` | Template hash | FNV-1a, 8-char hex |
| `@tags` | Tags | Array, only present when tags exist |

## Property Flattening

User properties appear at the top level alongside `@`-prefixed system keys, not nested under a `"properties"` object:

```json
{"@t":"...","@mt":"User {name} from {ip}","name":"alice","ip":"10.0.0.1"}
```

### `@` Prefix Collision

If a user property name starts with `@`, it is escaped to `@@` to avoid collision with system keys:

```cpp
logger.setContext("@source", "internal");
// Output key: "@@source"
```

### Key Collision Policy

When properties, context, and tags produce duplicate top-level keys, last-write-wins (context overwrites properties, tags overwrite context).

## Optional Rendered Message

By default, `@m` (rendered message) is omitted to save space — downstream systems can reconstruct it from `@mt` + properties. To include it:

```cpp
auto fmt = minta::detail::make_unique<minta::CompactJsonFormatter>();
fmt->includeRenderedMessage(true);
logger.addSink<minta::FileSink>("logs/app.jsonl");
logger.sink("sink_0").formatter(std::move(fmt));
```

Output with `@m`:
```json
{"@t":"...","@mt":"User {name} logged in","@m":"User alice logged in","name":"alice"}
```

## Level Abbreviation

| Level | Compact |
|-------|---------|
| TRACE | `TRC` |
| DEBUG | `DBG` |
| INFO | *(omitted)* |
| WARN | `WRN` |
| ERROR | `ERR` |
| FATAL | `FTL` |

INFO is the default level. When `@l` is absent, parsers should assume INFO.

## API

```cpp
// As formatter type parameter
logger.addSink<minta::FileSink, minta::CompactJsonFormatter>("logs/app.jsonl");

// Via SinkProxy
logger.sink("pipeline").formatter(minta::detail::make_unique<minta::CompactJsonFormatter>());

// Named sink
logger.addSink<minta::FileSink>(minta::named("pipeline"), "logs/app.jsonl");
logger.sink("pipeline").formatter(minta::detail::make_unique<minta::CompactJsonFormatter>());
```

## Operators (`@` and `$`)

Operators work the same as in the full JSON formatter:

- `{@val}` — destructure: numbers and booleans emit as native JSON types
- `{$val}` — stringify: always emit as JSON string

```cpp
logger.info("Count: {@count}", "count", 42);
// → "count":42

logger.info("ID: {$id}", "id", 42);
// → "id":"42"
```

## Interactions

- **Tags**: emitted as `"@tags":["audit","security"]`
- **Context / Scoped Context**: merged into top-level keys
- **Format specifiers**: applied to `@m` (if enabled) but properties store raw values with destructure
- **Pipe transforms**: applied to rendered output, not stored in properties
- **Alignment**: applied to rendered output, not stored in properties
- **Indexed placeholders**: work as expected, properties use index as key

## Comparison with Full JSON Formatter

| Aspect | `JsonFormatter` | `CompactJsonFormatter` |
|--------|----------------|----------------------|
| Property names | Verbose (`timestamp`, `level`) | Short (`@t`, `@l`, `@mt`) |
| Properties | Nested under `"properties"` | Flat (top-level) |
| Rendered message | Always included | Optional (off by default) |
| Whitespace | Pretty-printable | Single line |
| Template hash | `"templateHash"` | `"@i"` |
| Use case | Development, debugging | Production pipelines |

## See Also

- [Structured Output](Structured-Output) — full JSON/XML formatter details
- [Message Templates](Message-Templates) — placeholder syntax
- [API Reference](API-Reference) — `CompactJsonFormatter` class
