# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D3 Search index: staged and lazy
Build order: names and identifiers first (cheap, makes the list usable), then mod names
and tags, then tooltips, creative tabs and colours. Indexes for `DISABLED` modes are
never built. Indexes for `REQUIRE_PREFIX` modes are built on first use of their prefix.
Unprefixed queries use only ready indexes and mark the result as incomplete until the
rest is ready. Per-ingredient strings are lower-cased once and stored; `ListElementInfo`
stops recomputing them.

### Scope in wave 1
This change does not wait for `add-load-scheduler`. The parallel fill uses a private,
bounded executor that is joined before the filter is published, so the join still blocks
but for less time. Indexes for `REQUIRE_PREFIX` modes are built on a background thread on
first use; until then, prefixed queries return the results marked as incomplete.
Moving the remaining build off the join path is done by `async-join-pipeline`.
