# Pipe Transforms

Pipe transforms apply post-format transformations to placeholder values using the `|` (pipe) operator. Added in v1.9.0.

## Syntax

```
{name|transform}
{name|transform1|transform2}
{name:spec|transform}
{@name|transform}
{$name|transform}
```

### Parsing Order

A placeholder is parsed in this order:

1. **Operator** — `@` or `$` prefix (optional)
2. **Name** — placeholder name (may contain `:` for namespacing)
3. **Pipes** — split on the first `|` to separate name+spec from transforms
4. **Spec** — split name+spec on the last `:` to separate name from format spec

Example: `{@amount:.2f|comma|quote}`
- Operator: `@`
- Name: `amount`
- Spec: `.2f`
- Transforms: `comma`, `quote`

### Execution Order

1. Format specifier is applied to the raw value → formatted string
2. Pipe transforms are applied left-to-right on the formatted string

## Built-in Transforms

LunarLog ships with 18 built-in transforms in three categories.

### String Transforms

#### `upper`

Converts ASCII letters to uppercase. Non-ASCII bytes pass through unchanged.

```cpp
logger.info("{name|upper}", "alice");           // ALICE
logger.info("{name|upper}", "café");            // CAFé (non-ASCII é unchanged)
```

**Note:** Only ASCII a-z are converted. For full Unicode case mapping, apply your own transform.

#### `lower`

Converts ASCII letters to lowercase. Non-ASCII bytes pass through unchanged.

```cpp
logger.info("{name|lower}", "HELLO");           // hello
```

#### `trim`

Strips leading and trailing whitespace (space, tab, newline, etc.).

```cpp
logger.info("[{val|trim}]", "  hello  ");       // [hello]
logger.info("[{val|trim}]", "\t\n");            // []
```

#### `truncate:N`

Limits the string to N UTF-8 codepoints. If truncated, appends `…` (U+2026 horizontal ellipsis).

```cpp
logger.info("{msg|truncate:10}", "Hello, World! This is long");
// Hello, Wor…

logger.info("{msg|truncate:100}", "short");     // short (no truncation)
```

If N is missing or invalid, the value passes through unchanged.

#### `pad:N`

Right-pads with spaces to N UTF-8 codepoints. If the string is already ≥ N characters, returns unchanged.

```cpp
logger.info("[{name|pad:10}]", "Alice");        // [Alice     ]
```

#### `padl:N`

Left-pads with spaces to N UTF-8 codepoints.

```cpp
logger.info("[{val|padl:8}]", "42");            // [      42]
```

#### `quote`

Wraps the value in double quotes.

```cpp
logger.info("{path|quote}", "/usr/bin");        // "/usr/bin"
```

### Number Transforms

Number transforms parse the string value as a double. If parsing fails (non-numeric input), the value is returned unchanged.

#### `comma`

Adds thousands separators to a number.

```cpp
logger.info("{amount|comma}", 1234567);          // 1,234,567
logger.info("{val|comma}", 1234567.89);          // 1,234,567.89
logger.info("{val|comma}", -42000);              // -42,000
```

Handles scientific notation input by normalizing to fixed-point first.

#### `hex`

Converts to hexadecimal with `0x` prefix. Truncates to integer.

```cpp
logger.info("{val|hex}", 255);                   // 0xff
logger.info("{val|hex}", 4096);                  // 0x1000
logger.info("{val|hex}", -1);                    // -0x1
```

#### `oct`

Converts to octal with `0` prefix. Zero returns `"0"`.

```cpp
logger.info("{val|oct}", 8);                     // 010
logger.info("{val|oct}", 255);                   // 0377
logger.info("{val|oct}", 0);                     // 0
```

#### `bin`

Converts to binary with `0b` prefix.

```cpp
logger.info("{val|bin}", 10);                    // 0b1010
logger.info("{val|bin}", 255);                   // 0b11111111
logger.info("{val|bin}", 0);                     // 0b0
```

#### `bytes`

Converts a byte count to human-readable form (B, KB, MB, GB, TB, PB). Uses 1024-based units. Byte values show as integers; larger units show one decimal place.

```cpp
logger.info("{size|bytes}", 0);                  // 0 B
logger.info("{size|bytes}", 1024);               // 1.0 KB
logger.info("{size|bytes}", 1048576);            // 1.0 MB
logger.info("{size|bytes}", 1073741824);         // 1.0 GB
```

#### `duration`

Converts milliseconds to human-readable duration (`Nh Nm Ns` or `Nms`).

```cpp
logger.info("{ms|duration}", 42);                // 42ms
logger.info("{ms|duration}", 1000);              // 1s
logger.info("{ms|duration}", 61000);             // 1m 1s
logger.info("{ms|duration}", 3661000);           // 1h 1m 1s
logger.info("{ms|duration}", 0);                 // 0s
logger.info("{ms|duration}", -5000);             // -5s
```

#### `pct`

Multiplies by 100 and appends `%`. One decimal place.

```cpp
logger.info("{rate|pct}", 0.856);                // 85.6%
logger.info("{rate|pct}", 1.0);                  // 100.0%
logger.info("{rate|pct}", 0.0);                  // 0.0%
```

### Structural Transforms

#### `json`

Forces JSON serialization of the value:
- Booleans (`true`/`false`) → pass through
- `(null)` → `null`
- Numbers → numeric literal
- Strings → quoted with JSON escape sequences (`\"`, `\\`, `\n`, etc.)

```cpp
logger.info("{val|json}", "hello world");        // "hello world"
logger.info("{val|json}", 42);                   // 42
logger.info("{val|json}", true);                 // true
logger.info("{val|json}", "line\nnewline");      // "line\nnewline"
```

#### `type`

Returns the detected type name of the value: `"int"`, `"double"`, `"string"`, `"bool"`, or `"nullptr_t"`.

```cpp
logger.info("{val|type}", 42);                   // int
logger.info("{val|type}", 3.14);                 // double
logger.info("{val|type}", "hello");              // string
logger.info("{val|type}", true);                 // bool
```

#### `expand`

Operator alias for `@` (destructure). Equivalent to writing `{@name}`. Affects how the value is emitted in structured output (JSON/XML). In human-readable output, this is a no-op on the string.

```cpp
// These two are equivalent:
logger.info("{@val}", 42);
logger.info("{val|expand}", 42);
```

#### `str`

Operator alias for `$` (stringify). Equivalent to writing `{$name}`. Forces the property to be emitted as a string in structured output.

```cpp
// These two are equivalent:
logger.info("{$val}", 42);
logger.info("{val|str}", 42);
```

## Chaining

Transforms are applied left-to-right. Each transform receives the output of the previous one:

```cpp
logger.info("{val|trim|upper|truncate:10}", "  Hello, World!  ");
// trim    → "Hello, World!"
// upper   → "HELLO, WORLD!"
// truncate:10 → "HELLO, WOR…"
```

You can chain any number of transforms. Structural no-ops (`expand`, `str`) are skipped during string processing.

## Combining with Format Specifiers

Format specifiers are applied **before** pipe transforms. The spec formats the raw value into a string, then transforms process that string:

```cpp
logger.info("{revenue:.2f|comma}", 9876543.21);
// .2f   → "9876543.21"
// comma → "9,876,543.21"

logger.info("{id:04|quote}", 42);
// 04    → "0042"
// quote → "\"0042\""
```

The spec is separated from the name by the last `:` before the first `|`:
- `{amount:.2f|comma}` — name: `amount`, spec: `.2f`, transforms: `comma`
- `{ns:key:.2f|comma}` — name: `ns:key`, spec: `.2f`, transforms: `comma`

## Combining with `@` and `$` Operators

Operators and transforms serve different purposes and combine freely:
- **Operators** (`@`/`$`) affect how the **raw value** is stored in structured properties (JSON/XML)
- **Transforms** affect the **rendered message** text

```cpp
logger.info("Total: {@amount:.2f|comma}", 1234567.89);
// Rendered message: "Total: 1,234,567.89"
// JSON properties:  {"amount": 1234567.89}  (raw value, native type via @)
```

The `expand` and `str` transforms are pipe-based alternatives to the `@` and `$` operators:

```cpp
// These produce identical structured output:
logger.info("{@val}", 42);
logger.info("{val|expand}", 42);

logger.info("{$val}", true);
logger.info("{val|str}", true);
```

When both an operator prefix and an `expand`/`str` transform are present, the transform takes effect on the property metadata.

## JSON and XML Output

Pipe transforms affect the rendered `message` field. The `properties` in JSON/XML output contain the **raw values** (before transforms), unless `expand`/`str` changes the serialization mode.

**JSON:**
```json
{
  "message": "User: ALICE, Size: 1.0 MB",
  "properties": {
    "name": "alice",
    "size": 1048576
  }
}
```

**XML:**
```xml
<properties>
  <property name="name">alice</property>
  <property name="size">1048576</property>
</properties>
```

The `transforms` field on `PlaceholderProperty` records the transform names for downstream consumers.

## Error Handling

- **Unknown transforms** are silently ignored — the value passes through unchanged (fail-open design)
- **Invalid arguments** (e.g., `truncate:abc`, `pad:-1`) cause the transform to return the value unchanged
- **Non-numeric input** to number transforms returns the value unchanged
- **Empty values** are handled gracefully by all transforms

```cpp
logger.info("{val|nonexistent}", "hello");       // hello (unknown → pass-through)
logger.info("{val|upper|bogus|quote}", "hi");    // "HI" (upper, skip bogus, quote)
logger.info("{val|comma}", "not-a-number");      // not-a-number (non-numeric → pass-through)
```

## Thread Safety

All built-in transform functions are **pure functions** — they take a string input and return a string output with no shared mutable state. They are safe to call concurrently from any number of threads.

## Performance

- **Template caching:** Parsed templates (including transform chains) are cached alongside the template. The transform list is parsed once and reused on every log call with the same template.
- **No allocation for skipped transforms:** `expand` and `str` are checked by name and skipped in the string pipeline — they only affect property metadata.
- **Fail-open is cheap:** Unknown transform names hit a simple string comparison chain and return immediately.

## Complete Example

```cpp
#include "lunar_log.hpp"

int main() {
    minta::LunarLog logger(minta::LogLevel::INFO, false);
    logger.addSink<minta::ConsoleSink>();
    logger.addSink<minta::FileSink, minta::JsonFormatter>("app.json");

    // Clean user display
    logger.info("Welcome, {name|trim|truncate:20}!", "  Alice Wonderland  ");
    // Welcome, Alice Wonderland!

    // Human-readable metrics
    logger.info("Disk: {used|bytes} / {total|bytes} ({ratio|pct})",
                1073741824, 5368709120, 0.2);
    // Disk: 1.0 GB / 5.0 GB (20.0%)

    // Formatted financial report
    logger.info("Revenue: {@amount:.2f|comma}", 9876543.21);
    // Revenue: 9,876,543.21
    // JSON: {"amount": 9876543.21}

    // Debug with type info
    logger.info("Config value {key|quote}: {val} (type: {val|type})",
                "timeout", 30);
    // Config value "timeout": 30 (type: int)

    // Aligned table-style output
    logger.info("{name|upper|pad:12} {status|pad:8} {elapsed|duration}",
                "auth-svc", "OK", 1234);
    // AUTH-SVC     OK       1s

    logger.flush();
    return 0;
}
```

## Combining with Alignment

When alignment (`,N`) is used together with pipe transforms, the transforms are applied first and alignment is applied last:

```cpp
logger.info("{name,-20|upper}", "name", "alice");
// Step 1 (upper):     "ALICE"
// Step 2 (align -20): "ALICE               "

logger.info("{price,15:.2f|comma}", "price", 1234567.89);
// Step 1 (spec .2f):  "1234567.89"
// Step 2 (comma):     "1,234,567.89"
// Step 3 (align 15):  "  1,234,567.89"
```

See [Message Templates — Alignment & Padding](Message-Templates#alignment--padding) for full alignment details.

## See Also

- [Format Specifiers](Format-Specifiers) — format specs applied before pipe transforms
- [Message Templates](Message-Templates) — placeholder syntax, operators, alignment, escaping
- [API Reference](API-Reference) — `PlaceholderProperty.transforms`, `Transform` struct
- [Cookbook](Cookbook) — real-world pipe transform recipes
