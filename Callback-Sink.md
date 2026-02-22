# Callback Sink

`CallbackSink` sends each log entry to a user callback instead of writing through a transport.

Header: `<lunar_log/sink/callback_sink.hpp>`

## Variants

### EntryCallback

Receives raw `LogEntry`.

```cpp
#include <lunar_log.hpp>
#include <lunar_log/sink/callback_sink.hpp>

std::vector<std::string> captured;

auto logger = minta::LunarLog::configure()
    .writeTo<minta::CallbackSink>(
        minta::CallbackSink::EntryCallback(
            [&](const minta::LogEntry& e) {
                captured.push_back(e.message); // LogEntry is move-only; store derived data
            }))
    .build();

logger.info("Order {id} created", "id", "ORD-1001");
```

### StringCallback

Receives formatted text.

```cpp
std::vector<std::string> lines;

auto logger = minta::LunarLog::configure()
    .writeTo<minta::CallbackSink>(
        minta::CallbackSink::StringCallback(
            [&](const std::string& line) {
                lines.push_back(line);
            }))
    .build();

logger.warn("Queue depth {depth}", "depth", 42);
```

By default, string mode uses `CompactJsonFormatter`.

To use a custom formatter:

```cpp
auto fmt = minta::detail::make_unique<minta::HumanReadableFormatter>();
logger.addSink<minta::CallbackSink>(
    minta::CallbackSink::StringCallback([](const std::string& s) {
        // ...
    }),
    std::move(fmt));
```

## API

- `using EntryCallback = std::function<void(const LogEntry&)>`
- `using StringCallback = std::function<void(const std::string&)>`
- `explicit CallbackSink(EntryCallback cb)`
- `explicit CallbackSink(StringCallback cb, std::unique_ptr<IFormatter> fmt = nullptr)`
- `void write(const LogEntry& entry) override`
- `void flush() override` (`no-op`)

## Notes

- Callback is called synchronously in sink dispatch path.
- Callback mode does not buffer internally; `flush()` has no effect.
- If callback throws, logger dispatch loop catches the exception for this sink, and other sinks continue normally.
