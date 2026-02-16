# Culture-Specific Formatting

Format numbers, dates, and times according to locale conventions.

## Setting the Locale

```cpp
minta::LunarLog logger(minta::LogLevel::INFO);
logger.setLocale("de_DE");
```

The default locale is `"C"` — no culture-specific formatting. When `"C"` is active, culture format specs (`:n`, `:d`, etc.) return values without locale formatting.

### Supported Locale Names

Standard POSIX locale names: `"en_US"`, `"de_DE"`, `"fr_FR"`, `"ja_JP"`, `"ko_KR"`, `"zh_CN"`, etc.

LunarLog automatically tries the `.UTF-8` suffix if the base name fails. If the locale isn't available on the system, it silently falls back to `"C"`.

```cpp
logger.setLocale("de_DE");       // tries de_DE, then de_DE.UTF-8
logger.setLocale("nonexistent"); // falls back to "C"
```

### Checking the Locale

```cpp
std::string loc = logger.getLocale(); // "de_DE"
```

## Number Formatting (`:n` / `:N`)

Uses the locale's thousand separator and decimal point:

```cpp
logger.setLocale("en_US");
logger.info("{val:n}", "val", 1234567.89);
// Output: 1,234,567.89

logger.setLocale("de_DE");
logger.info("{val:n}", "val", 1234567.89);
// Output: 1.234.567,89

logger.setLocale("fr_FR");
logger.info("{val:n}", "val", 1234567.89);
// Output: 1 234 567,89
```

### Integer Values

```cpp
logger.setLocale("en_US");
logger.info("{val:n}", "val", 1000000);
// Output: 1,000,000
```

### Small Numbers

Numbers without thousand separators still get the locale's decimal point:

```cpp
logger.setLocale("de_DE");
logger.info("{val:n}", "val", 3.14);
// Output: 3,14
```

## Date/Time Formatting

Date/time specs work with **Unix timestamps** (seconds since epoch):

```cpp
long ts = 1705312245; // 2024-01-15 10:30:45 UTC
```

### Short Date (`:d`)

```cpp
logger.setLocale("en_US");
logger.info("{ts:d}", "ts", ts); // 01/15/2024

logger.setLocale("de_DE");
logger.info("{ts:d}", "ts", ts); // 15.01.2024

logger.setLocale("ja_JP");
logger.info("{ts:d}", "ts", ts); // 2024/01/15
```

### Long Date (`:D`)

```cpp
logger.setLocale("en_US");
logger.info("{ts:D}", "ts", ts); // Monday, January 15, 2024

logger.setLocale("de_DE");
logger.info("{ts:D}", "ts", ts); // Montag, Januar 15, 2024
```

### Short Time (`:t`)

```cpp
logger.info("{ts:t}", "ts", ts); // 10:30
```

### Long Time (`:T`)

```cpp
logger.info("{ts:T}", "ts", ts); // 10:30:45
```

### Full Date + Short Time (`:f`)

```cpp
logger.info("{ts:f}", "ts", ts); // Monday, January 15, 2024 10:30
```

### Full Date + Long Time (`:F`)

```cpp
logger.info("{ts:F}", "ts", ts); // Monday, January 15, 2024 10:30:45
```

### Non-Numeric Values

If the value isn't a number, date/time specs return it as-is:

```cpp
logger.info("{val:d}", "val", "not a timestamp");
// Output: not a timestamp
```

## Per-Sink Locale

Different sinks can format in different locales. Useful for multi-region logging:

```cpp
minta::LunarLog logger(minta::LogLevel::INFO);
logger.setLocale("en_US");

// Add a file sink for German reports
logger.addSink<minta::FileSink>("report_de.log");
logger.setSinkLocale(1, "de_DE");

// Add a file sink for French reports
logger.addSink<minta::FileSink>("report_fr.log");
logger.setSinkLocale(2, "fr_FR");

logger.info("Total: {amount:n}", "amount", 1234567.89);
// Console (en_US): Total: 1,234,567.89
// report_de.log:   Total: 1.234.567,89
// report_fr.log:   Total: 1 234 567,89
```

### Resetting Per-Sink Locale

Set to empty string to revert to the logger's global locale:

```cpp
logger.setSinkLocale(1, "de_DE"); // override
logger.setSinkLocale(1, "");      // back to global locale
```

### How It Works

1. The logger renders the message using the **global locale** and stores it in `LogEntry::message`
2. When a sink has a different locale, its formatter calls `localizedMessage(entry)` which **re-renders** the template with the sink's locale
3. If the sink locale matches the entry locale, no re-rendering occurs (zero overhead)

## Thread Safety

- `setLocale()` and `setSinkLocale()` are thread-safe
- Can be called concurrently with logging from other threads
- Uses atomic fast-path: when no locale is configured (default `"C"`), there's zero synchronization overhead on the logging hot path

## Locale Caching

Internally, `std::locale` objects are cached per-thread to avoid expensive OS locale construction on every log call. The cache holds up to 8 locales per thread, covering typical multi-sink setups.

## Combining with Other Features

Culture formatting works with all other LunarLog features:

```cpp
// With operators
logger.info("Price: {@amount:n}", "amount", 1234.56);
// JSON: {"amount": 1234.56}  (raw value, not formatted)
// Message: "Price: 1.234,56"  (formatted per locale)

// With context
logger.setContext("region", "EU");
logger.info("Total: {val:n}", "val", 9999.99);

// With filtering
logger.addFilterRule("level >= INFO");
logger.info("Revenue: {rev:n}", "rev", 1000000);
```

## Migration Note

In versions before v1.6.0, the `:d`, `:f`, and `:t` format specs were no-ops (returned value unchanged). Starting with v1.6.0, they produce date/time output from Unix timestamps. If your code uses `{val:d}` with non-timestamp numeric values, the output will change.
