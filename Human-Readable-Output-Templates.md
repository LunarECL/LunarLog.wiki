# Human-Readable Output Templates

`HumanReadableFormatter` supports custom per-sink text output templates via `SinkProxy::outputTemplate()`.

This is useful when one sink (console/file) needs a specific line format for humans, while
JSON/XML sinks remain structured.

## API

- `logger.sink(name).outputTemplate(template)`
  - Applies only to `HumanReadableFormatter`
  - No-op for JSON/XML formatters
  - Pass `""` to clear and revert to default format

## Supported Tokens

- `timestamp` / `timestamp:FORMAT`
- `level` / `level:u3` / `level:l`
- `message`
- `newline`
- `properties`
- `template`
- `source`
- `threadId`
- `exception`

`exception` is reserved for future structured exception rendering and currently resolves to empty string.

## Alignment

Use `,N` and `,-N` after token names for right/left alignment:

- `{level,8}` right-align to width 8
- `{message,-20}` left-align to width 20

Width works with specs too:
- `{level,6:u3}`
- `{level,-10:l}`

## Timestamp Format

Formatting accepts simple Serilog-like tokens converted to `strftime` internally:

- `yyyy`, `MM`, `dd`, `HH`, `mm`, `ss`, `fff`

```cpp
logger.sink("console").outputTemplate("[{timestamp:yyyy-MM-dd HH:mm:ss.fff}] [{level:u3}] {threadId,6} {message}");
```

## Example

```cpp
minta::LunarLog logger(minta::LogLevel::TRACE, false);
logger.addSink<minta::ConsoleSink>();
logger.sink("sink_0").outputTemplate("[{timestamp:HH:mm:ss}] [{level:u3}] {threadId,6} {message}");
logger.info("Request {id} completed in {ms}ms", "id", "A-42", "ms", 143);
```

## Related

- [`SinkProxy`](API-Reference#sinkproxy)
- [`Format Specifiers`](Format-Specifiers)
- [Named Sinks](Named-Sinks-and-Tag-Routing)
- [API Reference](API-Reference)
