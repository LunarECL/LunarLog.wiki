# Exception Attachment

Attach a caught `std::exception` to any log call. LunarLog captures the demangled exception type, the message, and the full nested exception chain.

## Overview

When logging inside a `catch` block, pass the exception object as the first argument to any log method. LunarLog extracts three pieces of information from the exception:

| Field | Description |
|-------|-------------|
| **Type** | Demangled class name (e.g. `std::runtime_error`) |
| **Message** | Result of `what()` with nullptr safety |
| **Chain** | Nested exceptions unwound via `std::rethrow_if_nested` |

These are stored in `LogEntry::exception` as a `std::unique_ptr<detail::ExceptionInfo>` (null when no exception is attached), and rendered by every built-in formatter. Access via `entry.exception->type`, `entry.exception->message`, `entry.exception->chain`, guarded by `entry.hasException()`.

## API Reference

Every log level provides two exception overloads:

### Exception + Message Template

```cpp
void trace(const std::exception& ex, const std::string& messageTemplate, const Args&... args);
void debug(const std::exception& ex, const std::string& messageTemplate, const Args&... args);
void info(const std::exception& ex, const std::string& messageTemplate, const Args&... args);
void warn(const std::exception& ex, const std::string& messageTemplate, const Args&... args);
void error(const std::exception& ex, const std::string& messageTemplate, const Args&... args);
void fatal(const std::exception& ex, const std::string& messageTemplate, const Args&... args);
```

Log a message template with arguments, and attach the exception. The rendered message is the template; the exception info appears separately in formatter output.

```cpp
try {
    riskyDatabaseQuery();
} catch (const std::exception& ex) {
    logger.error(ex, "Operation failed for user {name}", "john");
}
```

### Exception Only

```cpp
void trace(const std::exception& ex);
void debug(const std::exception& ex);
void info(const std::exception& ex);
void warn(const std::exception& ex);
void error(const std::exception& ex);
void fatal(const std::exception& ex);
```

Log the exception with no custom message. The rendered message is `ex.what()` (or `"(no message)"` if `what()` returns nullptr).

```cpp
try {
    riskyDatabaseQuery();
} catch (const std::exception& ex) {
    logger.error(ex);
}
```

### Generic Log with Exception

```cpp
void log(LogLevel level, const std::exception& ex, const std::string& messageTemplate, const Args&... args);
void log(LogLevel level, const std::exception& ex);
```

Same as the per-level methods but with an explicit level parameter.

### Source Location + Exception

```cpp
void logWithSourceLocationAndException(LogLevel level, const char* file, int line, const char* function,
                                       const std::exception& ex, const std::string& messageTemplate, const Args&... args);
```

Attach both explicit source location and an exception to a single log entry. This is the most complete overload — it combines `logWithSourceLocation` and exception attachment.

```cpp
try {
    process();
} catch (const std::exception& ex) {
    logger.logWithSourceLocationAndException(
        minta::LogLevel::ERROR, __FILE__, __LINE__, __func__,
        ex, "Processing failed for {id}", "id", "req-001");
}
```

## Nested Exceptions

When an exception was thrown using `std::throw_with_nested`, LunarLog recursively unwinds the chain via `std::rethrow_if_nested`:

```cpp
void riskyDatabaseQuery() {
    throw std::runtime_error("connection refused: host=db-01 port=5432");
}

void serviceLayer() {
    try {
        riskyDatabaseQuery();
    } catch (...) {
        std::throw_with_nested(std::logic_error("DB layer failed"));
    }
}

// Later, in a catch block:
try {
    serviceLayer();
} catch (const std::exception& ex) {
    logger.error(ex, "Request failed for endpoint {path}", "/api/users");
}
```

The chain is stored as a newline-separated string in `entry.exception->chain`, with each line in the format `Type: message`.

## Formatter Output

### Human-Readable Formatter

Exception info is appended below the message, indented with two spaces. Chain entries are prefixed with `--- `:

```
[2026-02-18 12:00:00.000] [ERROR] Operation failed for user john
  std::runtime_error: connection refused: host=db-01 port=5432
```

With nested exceptions:

```
[2026-02-18 12:00:00.000] [ERROR] Request failed for endpoint /api/users
  std::logic_error: DB layer failed
  --- std::runtime_error: connection refused: host=db-01 port=5432
```

### JSON Formatter

An `"exception"` object is added with `type`, `message`, and (if present) `chain` fields:

```json
{
  "level": "ERROR",
  "timestamp": "2026-02-18T12:00:00.000Z",
  "messageTemplate": "Request failed for endpoint {path}",
  "templateHash": "a1b2c3d4",
  "message": "Request failed for endpoint /api/users",
  "exception": {
    "type": "std::logic_error",
    "message": "DB layer failed",
    "chain": "std::runtime_error: connection refused: host=db-01 port=5432"
  },
  "properties": { "path": "/api/users" }
}
```

Without nested exceptions, the `"chain"` field is omitted.

### Compact JSON Formatter

Exception info is placed in the `@x` field as `type: message`, with the chain appended after a newline:

```json
{"@t":"2026-02-18T12:00:00.123Z","@l":"ERR","@mt":"Request failed for endpoint {path}","@x":"std::logic_error: DB layer failed\nstd::runtime_error: connection refused: host=db-01 port=5432","path":"/api/users"}
```

The `@x` field is omitted when there is no exception.

### XML Formatter

An `<exception>` element is added with the type as an attribute. The message is the text content, and a `<chain>` child element holds the nested chain:

```xml
<log level="ERROR" timestamp="2026-02-18T12:00:00.000Z">
  <messageTemplate>Request failed for endpoint {path}</messageTemplate>
  <message>Request failed for endpoint /api/users</message>
  <exception type="std::logic_error">DB layer failed<chain>std::runtime_error: connection refused: host=db-01 port=5432</chain></exception>
  <properties>
    <property name="path">/api/users</property>
  </properties>
</log>
```

Without nested exceptions, the `<chain>` element is omitted.

## Output Template Token

The `{exception}` token is available in [output templates](Human-Readable-Output-Templates) for `HumanReadableFormatter`:

```cpp
logger.sink("console").outputTemplate("[{timestamp:HH:mm:ss}] [{level:u3}] {message}{exception}");
```

When an exception is present, `{exception}` renders as:

```
TypeName: message
  --- NestedType: nested message
```

When no exception is attached, `{exception}` renders as an empty string.

The `{exception}` token supports alignment: `{exception,80}` right-aligns in 80 characters. It does not support format specifiers or pipe transforms.

## Type Name Demangling

Exception type names are demangled for readability:

| Compiler | Mechanism | Example Output |
|----------|-----------|----------------|
| GCC / Clang | `abi::__cxa_demangle` | `std::runtime_error` |
| MSVC | `typeid(...).name()` (already readable) | `class std::runtime_error` |

If demangling fails, the raw mangled name is used as a fallback.

## `safeWhat()` and Nullptr Safety

LunarLog guards against `what()` returning `nullptr`:

```cpp
inline const char* safeWhat(const std::exception& ex) {
    const char* msg = ex.what();
    return msg ? msg : "(no message)";
}
```

If an exception's `what()` returns `nullptr` (permitted by the standard, though rare), the message is recorded as `"(no message)"`.

## Depth Limit

Nested exception unwinding is capped at **20 levels** (`kMaxNestedExceptionDepth = 20`) to prevent stack overflow from pathological or circular exception chains. If the depth limit is reached, unwinding stops silently.

## Thread Safety

Exception attachment follows the same thread-safety rules as normal logging:

- Exception info is extracted on the calling thread before the log entry is enqueued.
- `extractExceptionInfo` and `demangleTypeName` are thread-safe (no shared mutable state).
- The `abi::__cxa_demangle` call allocates heap memory and frees it immediately — this is safe for concurrent use.
- All existing thread-safety guarantees for logging, filtering, and sink dispatch apply unchanged.

## Examples

### Basic Exception Logging

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE);

try {
    throw std::runtime_error("connection refused");
} catch (const std::exception& ex) {
    logger.error(ex, "Database connection failed for host {host}", "db-01");
}
```

### Exception-Only Logging

```cpp
try {
    throw std::invalid_argument("negative age");
} catch (const std::exception& ex) {
    logger.warn(ex);
    // Message: "negative age"
    // Exception type: std::invalid_argument
}
```

### Nested Exception Chain

```cpp
void inner() { throw std::runtime_error("disk full"); }

void middle() {
    try { inner(); }
    catch (...) { std::throw_with_nested(std::logic_error("write failed")); }
}

void outer() {
    try { middle(); }
    catch (...) { std::throw_with_nested(std::runtime_error("save failed")); }
}

try {
    outer();
} catch (const std::exception& ex) {
    logger.error(ex, "Could not save document {name}", "report.pdf");
}
// Human-readable output:
// [2026-02-18 12:00:00.000] [ERROR] Could not save document report.pdf
//   std::runtime_error: save failed
//   --- std::logic_error: write failed
//   --- std::runtime_error: disk full
```

### Multi-Format Output

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ConsoleSink>();
logger.addSink<minta::FileSink, minta::JsonFormatter>("exceptions.json");
logger.addSink<minta::FileSink, minta::CompactJsonFormatter>("exceptions.jsonl");
logger.addSink<minta::FileSink, minta::XmlFormatter>("exceptions.xml");

try {
    riskyOperation();
} catch (const std::exception& ex) {
    logger.error(ex, "Operation failed for user {name}", "alice");
    // All four sinks receive the exception info in their native format
}
```

### Output Template with Exception

```cpp
minta::LunarLog logger(minta::LogLevel::INFO, false);
logger.addSink<minta::ConsoleSink>(minta::named("console"));

logger.sink("console").outputTemplate(
    "[{timestamp:HH:mm:ss}] [{level:u3}] {message}\n{exception}");

try {
    throw std::runtime_error("timeout");
} catch (const std::exception& ex) {
    logger.error(ex, "Request to {service} failed", "payment-api");
}
// Output:
// [12:00:00] [ERR] Request to payment-api failed
// std::runtime_error: timeout
```

### Combined Source Location + Exception

```cpp
logger.setCaptureSourceLocation(true);

try {
    processRequest(req);
} catch (const std::exception& ex) {
    logger.error(ex, "Failed to process {requestId}", "req-789");
    // LogEntry will have file, line, function AND exception info
}
```

See also: [API Reference](API-Reference), [Cookbook](Cookbook), [examples/exception_attachment.cpp](https://github.com/LunarECL/LunarLog/blob/master/examples/exception_attachment.cpp)
