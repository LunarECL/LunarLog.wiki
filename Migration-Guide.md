# Migration Guide

Breaking changes by version. Only versions with actual breaking changes are listed.

---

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

---

## v1.4.0 — Template Handling

### Breaking: `LogEntry` constructor

`LogEntry` now has an explicit constructor instead of aggregate initialization. If you were constructing `LogEntry` directly (custom sinks), update to use the constructor:

```cpp
// Before (aggregate init — still works but fragile)
LogEntry entry{level, message, timestamp, ...};

// After (explicit constructor — preferred)
LogEntry entry(level, message, timestamp, templateStr, templateHash,
               arguments, file, line, function, customContext, properties, locale);
```
