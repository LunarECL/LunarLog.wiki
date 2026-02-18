# Copy-on-Write Optimization (v1.22.0)

## Overview

LunarLog v1.22.0 introduces an internal copy-on-write (CoW) optimization on hot read paths in filtering and template/tag metadata access.

Previously, several read-heavy operations created deep copies per log entry. In v1.22.0, those paths use immutable snapshots (`std::shared_ptr<const T>`) so readers only perform a shared pointer copy (atomic refcount increment), while writers (configuration-time mutators) perform copy-modify-swap.

## Performance Impact

| Operation | Before | After |
|-----------|--------|-------|
| Per-sink filter check | `vector<FilterRule>` deep copy | `shared_ptr` refcount bump |
| Template cache hit | `vector<PlaceholderInfo>` deep copy | `shared_ptr` refcount bump |
| Global filter eval | Evaluated inside mutex | Snapshot outside mutex |
| Tag routing check | `set<string>` evaluated inside lock | Snapshot outside lock |

## Design Notes

- Immutable snapshot model: `shared_ptr<const T>`
- Reader path: lock-light, no deep-copy allocations on hot paths
- Writer path: mutators (`setFilter`, `addFilterRule`, `addOnlyTag`, etc.) use copy-modify-swap under lock
- Snapshot helper (`snapshotGlobalFilters()`) centralizes one snapshot pattern to reduce duplicated locking logic
- C++11 compatibility retained

## Compatibility

- **No API changes required**
- Existing user code, logger configuration, and sinks continue to work as-is
- This is an internal performance optimization only
