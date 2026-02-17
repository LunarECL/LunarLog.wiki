# Message Templates

LunarLog uses the [MessageTemplates](https://messagetemplates.org/) specification for structured log messages. Templates can use both named placeholders (`{user}`) and indexed placeholders (`{0}`, `{1}`, ...).

## Basic Syntax

Placeholders are wrapped in curly braces:

```cpp
logger.info("User {username} logged in from {ip}", "username", "Alice", "ip", "192.168.1.1");
// Output: User Alice logged in from 192.168.1.1
```

For named placeholders, arguments are passed as alternating **name, value** pairs. For indexed placeholders (`{0}`, `{1}`, ...), values are passed positionally.

In either case, values are resolved by position during rendering; names are used for structured output keys.

## Argument Matching

Placeholders are filled left-to-right by position:

```cpp
// First placeholder gets first value, second gets second
logger.info("{a} and {b}", "a", "hello", "b", "world");
// Output: hello and world
```


## Positional (Indexed) Placeholders

Indexed placeholders (`{0}`, `{1}`, ...) bind directly to positional argument indexes.
They can be mixed with named placeholders and preserve deterministic slot semantics.

```cpp
// Positional by index
logger.info("{0} sent {1} to {0}", "alice", 42);
// Output: alice sent 42 to alice

// Mixed named + indexed
logger.info("{1} then {name} then {0}", "A", "B");
// Output: B then A then A
```

Rules:
- `{N}` is interpreted as explicit index `N` (0-based).
- Named placeholders (`{name}`) follow positional assignment among named tokens.
- Indexed placeholders with large values may fall back to an empty string when out-of-range.
- Duplicate named placeholders keep per-slot behavior in message formatting and use first value for structured properties per key.
- Out-of-range indexed placeholders are skipped for rendering, but this does not shift later named-slot mapping (e.g. `"{5} {name}"` with one positional value still renders named value correctly).

If you have more placeholders than values, extra placeholders render as `{name}`:

```cpp
logger.info("{a} and {b} and {c}", "a", "hello", "b", "world");
// Output: hello and world and {c}
```

## Escaping Braces

Use double braces to output literal `{` and `}`:

```cpp
logger.info("Use {{braces}} like this: {val}", "val", 42);
// Output: Use {braces} like this: 42
```

## Supported Value Types

Any type that works with `std::to_string` or `operator<<`:

```cpp
logger.info("int={a} double={b} bool={c} str={d} char={e}",
            "a", 42,
            "b", 3.14159,
            "c", true,        // renders as "1" or "true" depending on conversion
            "d", "hello",
            "e", 'X');
```

## Operators

### `@` — Destructure

Hints structured formatters to preserve the value's native type:

```cpp
logger.info("Count: {@count}", "count", 42);
```

**JSON output:** `{"properties": {"count": 42}}` — native number, not string.

Without `@`: `{"properties": {"count": "42"}}` — always string.

Type detection for `@`:
- Integers → JSON number
- Floating point → JSON number
- `"true"` / `"false"` → JSON boolean
- Everything else → JSON string

### `$` — Stringify

Forces the value to be captured as a string, even in structured output:

```cpp
logger.info("ID: {$id}", "id", 42);
```

**JSON output:** `{"properties": {"id": "42"}}` — always string.

### Combining with Format Specs

Operators can be combined with format specifiers:

```cpp
logger.info("Price: {@amount:.2f}", "amount", 3.14159);
// Message: Price: 3.14
// JSON properties: {"amount": 3.14159}  (raw value, not formatted)
```

The message uses the formatted value, but structured properties keep the original.

### Invalid Operator Forms

These are treated as literal text (not placeholders):

| Input | Behavior |
|-------|----------|
| `{@}` | Literal text `{@}` |
| `{$}` | Literal text `{$}` |
| `{@@name}` | Literal text `{@@name}` |
| `{@$name}` | Literal text `{@$name}` |
| `{@ }` | Literal text `{@ }` |

Operator names must start with an alphanumeric character or underscore.

## No-Argument Templates

Templates without placeholders work fine:

```cpp
logger.info("Server started");
logger.warn("Shutting down");
```

## Placeholder Validation

LunarLog warns about common template mistakes (these generate WARNING-level entries):

| Mistake | Example | Warning |
|---------|---------|---------|
| Duplicate names | `{name} and {name}` | "Duplicate placeholder name" |
| Empty placeholder | `{}` | "Empty placeholder" |
| Whitespace-only | `{ }` | "Whitespace-only placeholder name" |

These warnings are exempt from rate limiting.

## Template in Structured Output

In JSON and XML formatters, the raw template string is preserved alongside the rendered message:

```cpp
logger.info("User {username} logged in", "username", "Alice");
```

**JSON:**
```json
{
  "messageTemplate": "User {username} logged in",
  "templateHash": "a1b2c3d4",
  "message": "User Alice logged in"
}
```

The `templateHash` (FNV-1a, 8-char hex) enables log aggregation tools to group entries by template. See [Structured Output](Structured-Output).

## Alignment & Padding

Placeholders support fixed-width alignment with the `,N` syntax. Positive N = right-align, negative N = left-align. Alignment is applied **after** format specifiers and pipe transforms.

### Syntax

```
{name,alignment:spec|transforms}
```

- **alignment**: integer width. Positive = right-align with spaces, negative = left-align with spaces.
- `{name,0}` and `{name,-0}` are no-ops.
- Width is clamped to a maximum of 1024 characters.
- Values longer than the width are **not** truncated. Use `|truncate:N` for truncation.

### Examples

```cpp
// Right-align in 20-char field
logger.info("Name: {name,20}", "name", "John");
// → "Name:                 John"

// Left-align in 20-char field
logger.info("Name: {name,-20}", "name", "John");
// → "Name: John                "

// With format specifier (spec applied first, then alignment)
logger.info("Price: {price,12:.2f}", "price", 1234.57);
// → "Price:      1234.57"

// With pipe transform (transform applied first, then alignment)
logger.info("{name,-20|upper}", "name", "John");
// → "JOHN                "

// Combined: spec + transform + alignment
logger.info("{price,15:.2f|comma}", "price", 1234567.89);
// → "  1,234,567.89"

// With indexed placeholders
logger.info("{0,15}", "hello");
// → "          hello"

// Table-like output
logger.info("{name,-15} {level,7} {msg}",
    "name", "UserService", "level", "WARNING", "msg", "Connection timeout");
// → "UserService      WARNING Connection timeout"
```

### Application Order

1. Format specifier (`:spec`) is applied first
2. Pipe transforms (`|transform`) are applied next
3. Alignment (`,N`) is applied last on the final rendered string

### UTF-8 Awareness

Alignment counts Unicode code points, not bytes. Multi-byte UTF-8 characters are counted as single characters for alignment width calculation.

---

## Namespaced Placeholder Names

Colons in placeholder names are supported. The format spec splits on the **last** colon:

```cpp
logger.info("Value: {ns:key:.2f}", "ns:key", 3.14159);
// Output: Value: 3.14
// Placeholder name: "ns:key", format spec: ".2f"
```
