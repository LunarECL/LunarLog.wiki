# Format Specifiers

Append a format spec after a colon in any placeholder: `{name:spec}`.

## Quick Reference

| Spec | Name | Example Input | Output |
|------|------|---------------|--------|
| `.Nf` | Fixed-point | `{val:.2f}` with `3.14159` | `3.14` |
| `.Ng` | General float | `{val:.4g}` with `3.14159` | `3.142` |
| `X` | Uppercase hex | `{val:X}` with `255` | `FF` |
| `x` | Lowercase hex | `{val:x}` with `255` | `ff` |
| `C` / `c` | Currency | `{val:C}` with `9.99` | `$9.99` |
| `P` / `p` | Percentage | `{val:P}` with `0.856` | `85.60%` |
| `E` / `e` | Scientific | `{val:e}` with `1500.0` | `1.500000e+03` |
| `0N` | Zero-padded | `{val:04}` with `42` | `0042` |
| `n` / `N` | Locale number | `{val:n}` with `1234.56` | `1,234.56` (en_US) |
| `d` | Short date | `{val:d}` with timestamp | `01/15/2024` |
| `D` | Long date | `{val:D}` with timestamp | `Monday, January 15, 2024` |
| `t` | Short time | `{val:t}` with timestamp | `10:30` |
| `T` | Long time | `{val:T}` with timestamp | `10:30:45` |
| `f` | Full short | `{val:f}` with timestamp | `Monday, January 15, 2024 10:30` |
| `F` | Full long | `{val:F}` with timestamp | `Monday, January 15, 2024 10:30:45` |

## Numeric Formatting

### Fixed-Point (`.Nf`)

Controls decimal places:

```cpp
logger.info("Pi: {val:.2f}", "val", 3.14159);   // Pi: 3.14
logger.info("Pi: {val:.4f}", "val", 3.14159);   // Pi: 3.1416
logger.info("Pi: {val:.0f}", "val", 3.14159);   // Pi: 3
```

### General Float (`.Ng`)

Significant digits, removes trailing zeros:

```cpp
logger.info("Val: {val:.4g}", "val", 3.14159);  // Val: 3.142
logger.info("Val: {val:.2g}", "val", 3.14159);  // Val: 3.1
```

### Scientific Notation (`e` / `E`)

```cpp
logger.info("Sci: {val:e}", "val", 1500.0);     // Sci: 1.500000e+03
logger.info("Sci: {val:E}", "val", 1500.0);     // Sci: 1.500000E+03
logger.info("Sci: {val:.2e}", "val", 1500.0);   // Sci: 1.50e+03
```

### Hexadecimal (`x` / `X`)

Converts integer values to hex:

```cpp
logger.info("Hex: {val:X}", "val", 255);         // Hex: FF
logger.info("Hex: {val:x}", "val", 255);         // Hex: ff
logger.info("Hex: {val:X}", "val", 4096);        // Hex: 1000
```

Non-integer values are returned as-is.

### Zero-Padding (`0N`)

Pads integers with leading zeros:

```cpp
logger.info("ID: {val:04}", "val", 42);          // ID: 0042
logger.info("ID: {val:08}", "val", 42);          // ID: 00000042
logger.info("Code: {val:03}", "val", 7);         // Code: 007
```

### Currency (`C` / `c`)

Prefixes with `$` and formats to 2 decimal places:

```cpp
logger.info("Cost: {val:C}", "val", 9.99);       // Cost: $9.99
logger.info("Cost: {val:C}", "val", 1234);        // Cost: $1234.00
```

### Percentage (`P` / `p`)

Multiplies by 100 and appends `%`:

```cpp
logger.info("Rate: {val:P}", "val", 0.856);      // Rate: 85.60%
logger.info("Rate: {val:P}", "val", 1.0);         // Rate: 100.00%
```

## Locale-Aware Number Formatting (`n` / `N`)

Requires `setLocale()`. Uses the locale's thousand and decimal separators:

```cpp
logger.setLocale("en_US");
logger.info("Total: {val:n}", "val", 1234567.89);
// Output: Total: 1,234,567.89

logger.setLocale("de_DE");
logger.info("Total: {val:n}", "val", 1234567.89);
// Output: Total: 1.234.567,89

logger.setLocale("fr_FR");
logger.info("Total: {val:n}", "val", 1234567.89);
// Output: Total: 1 234 567,89
```

Without `setLocale()` (default `"C"` locale), `:n` behaves like no format spec.

See [Culture-Specific Formatting](Culture-Specific-Formatting) for the full locale guide.

## Date/Time Formatting

Date/time specs expect the value to be a **Unix timestamp** (seconds since epoch, integer or double). Non-numeric values are returned as-is.

```cpp
long ts = 1705312245; // 2024-01-15 10:30:45 UTC

logger.info("Short: {ts:d}", "ts", ts);   // Short: 01/15/2024
logger.info("Long: {ts:D}", "ts", ts);    // Long: Monday, January 15, 2024
logger.info("Time: {ts:t}", "ts", ts);    // Time: 10:30
logger.info("Full: {ts:T}", "ts", ts);    // Full: 10:30:45
logger.info("DateTime: {ts:f}", "ts", ts); // DateTime: Monday, January 15, 2024 10:30
logger.info("Full DT: {ts:F}", "ts", ts); // Full DT: Monday, January 15, 2024 10:30:45
```

Output varies by locale. See [Culture-Specific Formatting](Culture-Specific-Formatting).

## Combining with Operators

Format specs work with `@` and `$` operators:

```cpp
logger.info("Price: {@amount:.2f}", "amount", 3.14159);
// Message: "Price: 3.14"
// JSON properties: {"amount": 3.14159}  (raw value preserved)
```

## Namespaced Names with Specs

The spec splits on the **last** colon, so colons in names work:

```cpp
logger.info("Val: {ns:key:.2f}", "ns:key", 3.14159);
// Placeholder name: "ns:key"
// Format spec: ".2f"
// Output: Val: 3.14
```

## Combining with Pipe Transforms

Format specifiers and [pipe transforms](Pipe-Transforms) can be used together. The format spec is applied **first**, then pipe transforms process the formatted string:

```cpp
logger.info("{revenue:.2f|comma}", 9876543.21);
// Step 1 (.2f):  "9876543.21"
// Step 2 (comma): "9,876,543.21"

logger.info("{id:04|quote}", 42);
// Step 1 (04):   "0042"
// Step 2 (quote): "\"0042\""
```

Syntax: `{name:spec|transform1|transform2}`. The spec and transforms are separated by the first `|` character. See [Pipe Transforms](Pipe-Transforms) for the full list of built-in transforms.

## Combining with Alignment

Format specifiers can be combined with alignment. The spec is applied first, then the result is padded to the alignment width:

```cpp
logger.info("{price,12:.2f}", "price", 9.99);
// → "        9.99"  (right-aligned in 12 chars)

logger.info("{price,-12:.2f}", "price", 9.99);
// → "9.99        "  (left-aligned in 12 chars)

// Full combo: spec + transform + alignment
logger.info("{val,15:.2f|comma}", "val", 1234567.89);
// → "  1,234,567.89"
```

Syntax: `{name,alignment:spec|transforms}`. See [Message Templates — Alignment & Padding](Message-Templates#alignment--padding) for full details.

## Unknown Specs

Unrecognized format specs return the value as-is:

```cpp
logger.info("Val: {val:z}", "val", 42);
// Output: Val: 42
```
