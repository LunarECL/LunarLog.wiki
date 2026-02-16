# Contributing to LunarLog

Thanks for considering a contribution! This guide covers everything you need to get started.

## Getting Started

### Clone and Build

```bash
git clone https://github.com/LunarECL/LunarLog.git
cd LunarLog
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DLUNARLOG_CXX_STANDARD=17
cmake --build build
cd build && ctest --output-on-failure
```

### Run Specific Tests

```bash
cd build
ctest -R test_filtering --output-on-failure
```

### Build with Different C++ Standards

```bash
cmake -B build11 -DLUNARLOG_CXX_STANDARD=11
cmake -B build14 -DLUNARLOG_CXX_STANDARD=14
cmake -B build17 -DLUNARLOG_CXX_STANDARD=17
```

## Code Style

### General

- **Header-only:** All code lives in header files under `include/`
- **C++11 compatible:** New features must compile with C++11 (test it!)
- **Namespace:** `minta` (public), `minta::detail` (internal)
- **Include guards:** `#ifndef LUNAR_LOG_FILENAME_HPP`, `#define`, `#endif`
- **No external dependencies** in the core library (GoogleTest is test-only)

### Naming

| Element | Style | Example |
|---------|-------|---------|
| Classes | PascalCase | `LogManager`, `FileSink` |
| Methods | camelCase | `setMinLevel()`, `addFilterRule()` |
| Member variables | `m_camelCase` | `m_locale`, `m_hasFilters` |
| Constants | UPPER_SNAKE | `MAX_CACHE_SIZE` |
| Namespaces | lowercase | `minta`, `detail` |
| Template params | PascalCase | `SinkType`, `FormatterType` |

### Formatting

- 4-space indentation
- Braces on same line for functions and control flow
- `const` after type for parameters: `const std::string& value`
- `override` on virtual methods
- `noexcept` on destructors

### C++11 Compatibility

Use `minta::detail::make_unique<T>()` instead of `std::make_unique<T>()`.

Avoid:
- `std::make_unique` (C++14)
- `if constexpr` (C++17)
- Structured bindings (C++17)
- `std::optional`, `std::variant` (C++17)
- `std::filesystem` in core (C++17, OK in tests)
- Fold expressions (C++17)

## Adding a New Feature

### 1. Create a Branch

```bash
git checkout -b feature/my-feature master
```

### 2. Implement

Typical files to modify:

| Adding... | Files |
|-----------|-------|
| New format spec | `log_common.hpp` (parsing), `log_source.hpp` (applyFormat) |
| New sink | New file in `include/lunar_log/sink/`, update `lunar_log.hpp` |
| New formatter | New file in `include/lunar_log/formatter/`, update `lunar_log.hpp` |
| New LogEntry field | `log_entry.hpp`, all formatters, `log_source.hpp` |
| New public API | `log_source.hpp` (LunarLog class), `log_manager.hpp` if needed |

### 3. Write Tests

- Add tests in `test/tests/test_<feature>.cpp`
- Add the test file to `CMakeLists.txt`
- Add cleanup entries to `test/tests/utils/test_utils.cpp` for any files created
- Aim for comprehensive coverage: happy path, edge cases, error cases

### 4. Update Single Header

```bash
python3 tools/generate_single_header.py
```

### 5. Update Documentation

- Update `README.md` with a summary of the feature
- Add/update the relevant [Wiki page](https://github.com/LunarECL/LunarLog/wiki)
- Add an example in `examples/` if the feature is user-facing

### 6. Build and Test

```bash
# Test all supported standards
cmake -B build11 -DLUNARLOG_CXX_STANDARD=11 && cmake --build build11 && cd build11 && ctest --output-on-failure && cd ..
cmake -B build17 -DLUNARLOG_CXX_STANDARD=17 && cmake --build build17 && cd build17 && ctest --output-on-failure && cd ..
```

## Pull Request Process

1. **One feature per PR** — keep them focused
2. **All CI must pass** — GCC (11/14/17), Clang, MSVC, static analysis, coverage
3. **Write descriptive PR body** — what, why, and how
4. **Include test evidence** — "X/X tests passed"
5. **Update docs** — README + Wiki for user-facing changes

## Commit Messages

Keep them concise and descriptive:

```
Add locale-aware number formatting with :n spec

Per-sink log levels for independent filtering

Fix thread-safety bug in IFormatter locale access
```

Prefixes (optional but encouraged):
- `fix:` — bug fix
- `feat:` — new feature  
- `docs:` — documentation only
- `test:` — test only
- `ci:` — CI/build changes
- `refactor:` — code restructuring without behavior change

## Adding a New Sink

1. Create `include/lunar_log/sink/my_sink.hpp`
2. Inherit from `ISink`
3. Call `setFormatter()` in constructor
4. Override `write(const LogEntry&)`
5. Add `#include` to `include/lunar_log.hpp`
6. Add to `tools/generate_single_header.py` include list
7. Write tests in `test/tests/test_my_sink.cpp`
8. Add example in `examples/`

## Adding a New Formatter

1. Create `include/lunar_log/formatter/my_formatter.hpp`
2. Inherit from `IFormatter`
3. Override `format(const LogEntry&) const`
4. Use `localizedMessage(entry)` instead of `entry.message` for locale support
5. Add `#include` to `include/lunar_log.hpp`
6. Add to single header generator
7. Write tests and example

## Reporting Issues

- Use [GitHub Issues](https://github.com/LunarECL/LunarLog/issues)
- Include: what you expected, what happened, minimal reproduction code
- Include compiler and C++ standard version

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
