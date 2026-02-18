# Source Location Macros

## Overview

LunarLog's `logWithSourceLocation()` method captures file, line, and function for every log entry — but the call site is verbose:

```cpp
logger.logWithSourceLocation(minta::LogLevel::ERROR, __FILE__, __LINE__, __func__,
    "Connection failed for {host}", "host", "db-01");
```

The macros in `<lunar_log/macros.hpp>` wrap this pattern into concise, single-line calls that capture source location automatically:

```cpp
#include <lunar_log/macros.hpp>

LUNAR_ERROR(logger, "Connection failed for {host}", "host", "db-01");
```

The macros capture `__FILE__`, `__LINE__`, and `__func__` at the call site and forward them to `logWithSourceLocation()` or `logWithSourceLocationAndException()`.

## Quick Start

```cpp
#include "lunar_log.hpp"
#include <lunar_log/macros.hpp>

int main() {
    minta::LunarLog logger(minta::LogLevel::TRACE);

    LUNAR_INFO(logger, "Server started on port {port}", "port", 8080);
    LUNAR_WARN(logger, "Cache miss for key {key}", "key", "user:42");

    try {
        riskyOperation();
    } catch (const std::exception& ex) {
        LUNAR_ERROR_EX(logger, ex, "Operation failed");
    }

    return 0;
}
```

## Macro Reference

### Standard Macros

These call `logWithSourceLocation()` on the provided logger:

| Macro | Equivalent Level | Signature |
|-------|-----------------|-----------|
| `LUNAR_LOG(logger, level, ...)` | *explicit* | Generic — pass any `LogLevel` |
| `LUNAR_TRACE(logger, ...)` | `TRACE` | Shorthand for `LUNAR_LOG(logger, TRACE, ...)` |
| `LUNAR_DEBUG(logger, ...)` | `DEBUG` | Shorthand for `LUNAR_LOG(logger, DEBUG, ...)` |
| `LUNAR_INFO(logger, ...)`  | `INFO`  | Shorthand for `LUNAR_LOG(logger, INFO, ...)` |
| `LUNAR_WARN(logger, ...)`  | `WARN`  | Shorthand for `LUNAR_LOG(logger, WARN, ...)` |
| `LUNAR_ERROR(logger, ...)` | `ERROR` | Shorthand for `LUNAR_LOG(logger, ERROR, ...)` |
| `LUNAR_FATAL(logger, ...)` | `FATAL` | Shorthand for `LUNAR_LOG(logger, FATAL, ...)` |

**Arguments after `logger`** (or `level` for `LUNAR_LOG`) follow the same [Message Templates](Message-Templates) syntax as `logger.info(...)`:

```cpp
LUNAR_INFO(logger, "User {name} logged in from {ip}", "name", "alice", "ip", "127.0.0.1");
```

### Exception Macros

These call `logWithSourceLocationAndException()`, attaching a `std::exception` to the log entry:

| Macro | Equivalent Level | Signature |
|-------|-----------------|-----------|
| `LUNAR_LOG_EX(logger, level, ex, ...)` | *explicit* | Generic with exception |
| `LUNAR_TRACE_EX(logger, ex, ...)` | `TRACE` | Shorthand |
| `LUNAR_DEBUG_EX(logger, ex, ...)` | `DEBUG` | Shorthand |
| `LUNAR_INFO_EX(logger, ex, ...)`  | `INFO`  | Shorthand |
| `LUNAR_WARN_EX(logger, ex, ...)`  | `WARN`  | Shorthand |
| `LUNAR_ERROR_EX(logger, ex, ...)` | `ERROR` | Shorthand |
| `LUNAR_FATAL_EX(logger, ex, ...)` | `FATAL` | Shorthand |

```cpp
try {
    connectToDatabase();
} catch (const std::exception& ex) {
    LUNAR_ERROR_EX(logger, ex, "DB connection failed for {host}", "host", "db-01");
}
```

The exception type, message, and nested chain are captured exactly as with `logger.error(ex, ...)`. See [Exception Attachment](Exception-Attachment) for details.

## Usage Examples

### Basic Logging

```cpp
#include "lunar_log.hpp"
#include <lunar_log/macros.hpp>

minta::LunarLog logger(minta::LogLevel::TRACE, false);
logger.addSink<minta::ConsoleSink>();
logger.addSink<minta::FileSink, minta::JsonFormatter>("app.json.log");

LUNAR_TRACE(logger, "Entering function {fn}", "fn", "processOrder");
LUNAR_DEBUG(logger, "Order details: {id}, {amount}", "id", "ORD-100", "amount", 59.99);
LUNAR_INFO(logger, "Order {id} processed successfully", "id", "ORD-100");
LUNAR_WARN(logger, "Inventory low for SKU {sku}: {remaining} left", "sku", "WIDGET-A", "remaining", 3);
LUNAR_ERROR(logger, "Payment gateway timeout for order {id}", "id", "ORD-100");
LUNAR_FATAL(logger, "Data corruption detected in table {table}", "table", "orders");
```

### Exception Variants

```cpp
try {
    processPayment(order);
} catch (const std::exception& ex) {
    // Exception + message template + arguments
    LUNAR_ERROR_EX(logger, ex, "Payment failed for order {id}", "id", order.id);
}
```

### Generic LUNAR_LOG

Use `LUNAR_LOG` when the level is determined at runtime or stored in a variable:

```cpp
auto level = config.isVerbose() ? minta::LogLevel::DEBUG : minta::LogLevel::INFO;
LUNAR_LOG(logger, level, "Configuration loaded from {path}", "path", configPath);
```

## Interaction with setCaptureSourceLocation

The macros always pass source location to `logWithSourceLocation()` regardless of the `setCaptureSourceLocation()` setting. The two mechanisms are independent:

| Method | Source location captured? |
|--------|--------------------------|
| `logger.info(...)` | Only if `setCaptureSourceLocation(true)` |
| `LUNAR_INFO(logger, ...)` | **Always** — captured by the macro |
| `logger.logWithSourceLocation(...)` | **Always** — passed explicitly |

You do **not** need to call `setCaptureSourceLocation(true)` when using the macros. However, enabling it does not conflict — if both are active, the macro's explicit location takes precedence.

## LUNAR_LOG_NO_MACROS Opt-Out

If the macro names conflict with your project (e.g., another library defines `LUNAR_INFO`), define `LUNAR_LOG_NO_MACROS` before including the header to suppress all 14 macros:

```cpp
#define LUNAR_LOG_NO_MACROS
#include <lunar_log/macros.hpp>   // nothing defined — safe to include
```

You can still use `logWithSourceLocation()` and `logWithSourceLocationAndException()` directly.

## Design Notes

### Level Check Optimization

Each macro checks `level >= logger.getMinLevel()` **before** evaluating the message template and arguments. When the level is disabled, argument expressions are never evaluated:

```cpp
// expensiveToString() is NOT called when TRACE is below the minimum level
LUNAR_TRACE(logger, "Details: {data}", "data", expensiveToString());
```

This is the same level-gating that `logger.trace(...)` performs internally, but it happens at the macro expansion site before any function call.

### auto& Capture (No Double Evaluation)

The `logger` expression is captured once into a local reference:

```cpp
#define LUNAR_LOG(logger, level, ...) \
    do { \
        auto& lunar_log_ref_ = (logger); \
        auto  lunar_log_lvl_ = (level); \
        ...
    } while (0)
```

This means `LUNAR_INFO(getLogger(), ...)` calls `getLogger()` exactly once, even though the macro uses the logger for both the level check and the log call.

The level is similarly captured once into a local variable.

### do-while(0) Safety

All macros use the `do { ... } while (0)` idiom so they behave as a single statement in any control-flow context:

```cpp
if (condition)
    LUNAR_INFO(logger, "Yes");    // safe — no dangling-else problem
else
    LUNAR_WARN(logger, "No");
```

Without the `do-while` wrapper, the `else` would bind to the `if` inside the macro expansion instead of the outer `if`.

## Comparison with Manual API

| Approach | Code | Source location |
|----------|------|-----------------|
| Method call | `logger.info("msg {k}", "k", "v")` | Only with `setCaptureSourceLocation(true)` |
| Manual source location | `logger.logWithSourceLocation(LogLevel::INFO, __FILE__, __LINE__, __func__, "msg {k}", "k", "v")` | Always |
| **Macro** | `LUNAR_INFO(logger, "msg {k}", "k", "v")` | **Always** |

The macro provides the same source location capture as `logWithSourceLocation()` with the brevity of `logger.info()`.
