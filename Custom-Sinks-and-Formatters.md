# Custom Sinks and Formatters

Extend LunarLog with your own sinks and formatters.

## Custom Sink

A sink receives `LogEntry` objects and decides what to do with them. Extend `ISink`:

```cpp
#include "lunar_log.hpp"

class DatabaseSink : public minta::ISink {
public:
    DatabaseSink(const std::string& connectionString)
        : m_connStr(connectionString) {
        // Set a formatter (required for localizedMessage to work)
        setFormatter(minta::detail::make_unique<minta::JsonFormatter>());
    }

    void write(const minta::LogEntry& entry) override {
        // Use formatter to get the formatted string
        IFormatter* fmt = formatter();
        std::string formatted = fmt ? fmt->format(entry) : entry.message;

        // Write to database
        db_insert(m_connStr, formatted, entry.level, entry.timestamp);
    }

private:
    std::string m_connStr;
};
```

### Registering a Custom Sink

```cpp
auto sink = minta::detail::make_unique<DatabaseSink>("host=localhost dbname=logs");
logger.addCustomSink(std::move(sink));
```

### Sink Without Formatter

If your sink doesn't need formatting (e.g., it uses raw `LogEntry` fields):

```cpp
class MetricsSink : public minta::ISink {
public:
    MetricsSink() {
        // No formatter needed — we access LogEntry fields directly
        setFormatter(minta::detail::make_unique<minta::HumanReadableFormatter>());
    }

    void write(const minta::LogEntry& entry) override {
        // Count errors for metrics
        if (entry.level >= minta::LogLevel::ERROR) {
            incrementCounter("log.errors", {
                {"template_hash", std::to_string(entry.templateHash)}
            });
        }
    }
};
```

### Accessing Entry Fields in Custom Sinks

The `LogEntry` struct gives you everything:

```cpp
void write(const minta::LogEntry& entry) override {
    // Level
    minta::LogLevel level = entry.level;
    std::string levelStr = minta::getLevelString(level);

    // Message
    std::string rendered = entry.message;           // "User Alice logged in"
    std::string tmpl = entry.templateStr;           // "User {username} logged in"
    uint32_t hash = entry.templateHash;             // FNV-1a hash

    // Timestamp
    auto tp = entry.timestamp;

    // Arguments (name-value pairs)
    for (const auto& arg : entry.arguments) {
        // arg.first = "username", arg.second = "Alice"
    }

    // Properties (with operator info)
    for (const auto& prop : entry.properties) {
        // prop.name, prop.value, prop.op ('@', '$', or 0)
    }

    // Context
    for (const auto& ctx : entry.customContext) {
        // ctx.first = key, ctx.second = value
    }

    // Source location (if captured)
    std::string file = entry.file;
    int line = entry.line;
    std::string func = entry.function;

    // Locale
    std::string locale = entry.locale;
}
```

## Custom Formatter

A formatter converts a `LogEntry` into a string. Extend `IFormatter`:

```cpp
class CsvFormatter : public minta::IFormatter {
public:
    std::string format(const minta::LogEntry& entry) const override {
        std::string msg = localizedMessage(entry); // respects per-sink locale

        std::ostringstream oss;
        oss << minta::getLevelString(entry.level) << ","
            << formatTimestamp(entry.timestamp) << ","
            << "\"" << escapeQuotes(msg) << "\"";
        return oss.str();
    }

private:
    std::string escapeQuotes(const std::string& s) const {
        std::string result;
        for (char c : s) {
            if (c == '"') result += "\"\"";
            else result += c;
        }
        return result;
    }

    std::string formatTimestamp(std::chrono::system_clock::time_point tp) const {
        auto t = std::chrono::system_clock::to_time_t(tp);
        char buf[64];
        std::strftime(buf, sizeof(buf), "%Y-%m-%d %H:%M:%S", std::localtime(&t));
        return buf;
    }
};
```

### Using a Custom Formatter with Built-in Sink

```cpp
logger.addSink<minta::FileSink, CsvFormatter>("logs.csv");
```

### Using a Custom Formatter with Custom Sink

```cpp
class MyCustomSink : public minta::ISink {
public:
    MyCustomSink() {
        setFormatter(minta::detail::make_unique<CsvFormatter>());
    }

    void write(const minta::LogEntry& entry) override {
        IFormatter* fmt = formatter();
        std::string line = fmt->format(entry);
        // ... write somewhere
    }
};
```

## Locale Support in Custom Formatters

If your formatter should respect per-sink locale, use `localizedMessage()`:

```cpp
std::string format(const minta::LogEntry& entry) const override {
    // This returns the re-rendered message if the sink locale differs
    std::string msg = localizedMessage(entry);
    // Use msg instead of entry.message
    return "[" + minta::getLevelString(entry.level) + "] " + msg;
}
```

If you always want the original message (ignoring per-sink locale):

```cpp
std::string msg = entry.message; // always the global-locale version
```

## Full Example: Rotating File Sink

```cpp
class RotatingFileSink : public minta::ISink {
public:
    RotatingFileSink(const std::string& basePath, size_t maxSizeBytes, int maxFiles)
        : m_basePath(basePath), m_maxSize(maxSizeBytes), m_maxFiles(maxFiles),
          m_currentSize(0) {
        setFormatter(minta::detail::make_unique<minta::HumanReadableFormatter>());
        openFile();
    }

    void write(const minta::LogEntry& entry) override {
        IFormatter* fmt = formatter();
        std::string line = fmt->format(entry);

        if (m_currentSize + line.size() > m_maxSize) {
            rotate();
        }

        m_file << line << "\n";
        m_file.flush();
        m_currentSize += line.size() + 1;
    }

private:
    void openFile() {
        m_file.open(m_basePath, std::ios::app);
        m_file.seekp(0, std::ios::end);
        m_currentSize = m_file.tellp();
    }

    void rotate() {
        m_file.close();
        // Shift existing files: app.log.2 → app.log.3, app.log.1 → app.log.2, etc.
        for (int i = m_maxFiles - 1; i > 0; --i) {
            std::string from = m_basePath + "." + std::to_string(i);
            std::string to = m_basePath + "." + std::to_string(i + 1);
            std::rename(from.c_str(), to.c_str());
        }
        std::rename(m_basePath.c_str(), (m_basePath + ".1").c_str());
        openFile();
    }

    std::string m_basePath;
    size_t m_maxSize;
    int m_maxFiles;
    size_t m_currentSize;
    std::ofstream m_file;
};

// Usage
auto sink = minta::detail::make_unique<RotatingFileSink>("app.log", 10 * 1024 * 1024, 5);
logger.addCustomSink(std::move(sink));
```

## Full Example: Syslog Formatter

```cpp
class SyslogFormatter : public minta::IFormatter {
public:
    std::string format(const minta::LogEntry& entry) const override {
        // RFC 5424 style
        int severity = toSyslogSeverity(entry.level);
        std::string msg = localizedMessage(entry);
        return "<" + std::to_string(severity) + "> " + msg;
    }

private:
    int toSyslogSeverity(minta::LogLevel level) const {
        switch (level) {
            case minta::LogLevel::FATAL: return 2; // critical
            case minta::LogLevel::ERROR: return 3; // error
            case minta::LogLevel::WARN:  return 4; // warning
            case minta::LogLevel::INFO:  return 6; // informational
            case minta::LogLevel::DEBUG: return 7; // debug
            case minta::LogLevel::TRACE: return 7; // debug
            default: return 6;
        }
    }
};
```

## Tips

- **Always set a formatter** in your custom sink constructor, even if you don't use it — `localizedMessage()` needs it for locale support
- **Use `minta::detail::make_unique<T>()`** instead of `std::make_unique<T>()` for C++11 compatibility
- **Call `formatter()->format(entry)`** to get the formatted string, not `entry.message` — the formatter handles locale re-rendering
- **Sinks are called from the caller's thread** (synchronous dispatch) — if multiple threads log concurrently, your sink's `write()` may be called from different threads simultaneously. Use a mutex if your sink's I/O is not thread-safe. Built-in sinks (Console, File, RollingFile) handle this internally.
- **Don't call `setFormatter()` or `setTransport()` after the sink is registered** — these are for constructor use only
