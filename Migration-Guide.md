# Migration Guide

Breaking changes by version. Only versions with actual breaking changes are listed.

---

## v1.23.0 — ExceptionInfo Extraction

### Breaking: `LogEntry` exception fields replaced with `unique_ptr<ExceptionInfo>`

The three individual exception string fields on `LogEntry` have been consolidated into an optional `std::unique_ptr<detail::ExceptionInfo>` to eliminate per-entry heap allocations when no exception is attached (the common case).

**Before (v1.22.x and earlier):**

```cpp
if (!entry.exceptionType.empty()) {
    std::cout << entry.exceptionType << ": " << entry.exceptionMessage;
    if (!entry.exceptionChain.empty()) {
        std::cout << "\n" << entry.exceptionChain;
    }
}
```

**After (v1.23.0):**

```cpp
if (entry.hasException()) {  // or: if (entry.exception)
    std::cout << entry.exception->type << ": " << entry.exception->message;
    if (!entry.exception->chain.empty()) {
        std::cout << "\n" << entry.exception->chain;
    }
}
```

**Field mapping:**

| Old field                | New field                  |
|--------------------------|----------------------------|
| `entry.exceptionType`    | `entry.exception->type`    |
| `entry.exceptionMessage` | `entry.exception->message` |
| `entry.exceptionChain`   | `entry.exception->chain`   |

**Guard:** Always check `entry.hasException()` or `entry.exception` before accessing. The pointer is `nullptr` when no exception is attached.

**Constructor:** The `LogEntry` constructor no longer accepts the three exception string parameters. If you were constructing `LogEntry` directly in custom sinks/formatters, remove the trailing `exceptionType`, `exceptionMessage`, `exceptionChain` arguments.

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
               arguments, file, line, function, customContext, properties,
               tags, locale, threadId);
```
