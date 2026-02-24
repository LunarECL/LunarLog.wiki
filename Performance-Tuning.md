# Performance Tuning

This page summarizes practical performance tuning guidance based on LunarLog benchmark results from GitHub Actions CI (`ubuntu-24.04`).

## Benchmark snapshot (CI)

| Benchmark | Latency |
|-----------|---------|
| BM_LogInfo_SingleThread | 1,710 ns |
| BM_LogTrace_Disabled | 14.4 ns |
| BM_LogInfo_MultiThread/1 | 1,751 ns |
| BM_LogInfo_MultiThread/2 | 2,309 ns |
| BM_LogInfo_MultiThread/4 | 5,396 ns |
| BM_LogInfo_MultiThread/8 | 9,031 ns |
| BM_LogInfo_FlushEvery1 | 24,323 ns |
| BM_LogInfo_FlushEvery100 | 2,131 ns |
| BM_LogInfo_FlushEvery1000 | 2,093 ns |
| BM_Sink_Null | 1,722 ns |
| BM_Sink_File_HumanReadable | 1,343 ns |
| BM_Sink_File_Json | 759 ns |
| BM_Sink_File_CompactJson | 1,134 ns |
| BM_Sink_Rolling | 1,301 ns |
| BM_Enricher_None | 1,754 ns |
| BM_Enricher_ThreadId | 2,432 ns |
| BM_Enricher_Three | 2,869 ns |
| BM_Filter_None | 1,710 ns |
| BM_Filter_DSL_10Rules | 1,580 ns |
| BM_Filter_Compact | 1,962 ns |
| BM_E2E_Realistic | 32,806 ns |

## 1) Guard by level first

`BM_LogTrace_Disabled` is **14.4 ns**, showing the fast path when the message is below `minLevel`.

Practical guidance:

- Set an appropriate production `minLevel` (`INFO`/`WARN`) early.
- Keep noisy debug/trace logs in hot paths only when needed.

## 2) Flush frequency is a major lever

From CI:

- `FlushEvery1`: **24,323 ns**
- `FlushEvery100`: **2,131 ns**
- `FlushEvery1000`: **2,093 ns**

Flushing every message is much more expensive. Prefer batched flush behavior unless strict durability per entry is required.

## 3) Use `AsyncSink` for latency-sensitive producer threads

When sink I/O is slow or bursty, wrapping sinks with `AsyncSink<...>` decouples producer latency from sink write latency.

```cpp
minta::LunarLog logger;
logger.addSink<minta::AsyncSink<minta::FileSink>>("app.log");
```

Tune queue size and overflow policy to match your traffic profile.

## 4) Filter DSL overhead is manageable

CI snapshot:

- `BM_Filter_None`: **1,710 ns**
- `BM_Filter_DSL_10Rules`: **1,580 ns**
- `BM_Filter_Compact`: **1,962 ns**

In this run, 10 DSL rules did not regress latency versus the no-filter case.

## 5) Formatter choice matters

CI snapshot:

- `BM_Sink_File_Json`: **759 ns**
- `BM_Sink_File_CompactJson`: **1,134 ns**
- `BM_Sink_File_HumanReadable`: **1,343 ns**

Choose output format for your pipeline first, then validate with your own workload.

## 6) Enricher cost is real (and predictable)

CI snapshot:

- No enricher: **1,754 ns**
- ThreadId enricher: **2,432 ns**
- Three enrichers: **2,869 ns**

Add enrichers deliberately, especially in very high-frequency logging paths.

## Practical tuning checklist

- [ ] Set a production `minLevel` and avoid unnecessary hot-path trace/debug logs.
- [ ] Avoid `flush()` per message unless absolutely required.
- [ ] Wrap expensive sinks with `AsyncSink`.
- [ ] Keep filter expressions focused; benchmark your actual rule set.
- [ ] Pick formatter (`Json` vs `CompactJson` vs human-readable) based on downstream needs.
- [ ] Measure enricher overhead in your own deployment profile.

For benchmark build/run details, see [Benchmark Suite](Benchmark-Suite).

## Comparison with spdlog

LunarLog and spdlog have different design goals. This section provides honest numbers on the same machine.

**Setup:** Apple M4 Pro (10-core), Release build, Google Benchmark v1.9.1, null sink (no I/O)

| Benchmark | LunarLog v1.29.0 | spdlog v1.15.1 | Ratio |
|-----------|------------------|----------------|-------|
| Info (single thread) | 164 ns | 22 ns | 7.5x |
| Trace disabled | 11.7 ns | 1.46 ns | 8x |
| Flush every 1 | 176 ns | 24 ns | 7.3x |
| Flush every 100 | 193 ns | 23 ns | 8.4x |

### Why the difference?

spdlog uses **compile-time format strings** via `{fmt}` — the format is parsed at compile time and arguments are written directly to a buffer with minimal allocations.

LunarLog uses **runtime message templates** — placeholders like `{name}` are parsed at runtime (with caching), arguments are resolved by name, and structured properties are preserved for machine processing. This is the cost of structured logging.

### When to choose LunarLog

- You need **structured properties** (JSON/XML output with named key-value pairs)
- You want **message templates** (Serilog-style `{placeholder}` with named arguments)
- You need **pipe transforms**, **sub-loggers**, **dynamic config reload**
- You want **zero external dependencies** and **C++11 compatibility**
- Throughput of ~6M msgs/sec to null sink is sufficient for your workload

### When to choose spdlog

- Raw throughput is your primary concern (>40M msgs/sec)
- You only need printf-style or `{fmt}`-style formatting
- You don't need structured property preservation
