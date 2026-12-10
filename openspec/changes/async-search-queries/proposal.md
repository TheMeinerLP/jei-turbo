# Proposal

Ships as: `perf(search): run search queries off the render thread`
Wave: 2 · Depends on: `add-load-scheduler`, `lazy-search-indexes`

## Why

Each keystroke runs leading-wildcard queries over every enabled index on the render thread, which stalls typing in large packs. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Mark incomplete search results and refresh them when indexes complete; verify: test for incomplete-then-complete result.
- Run queries on workers with debounce and sequence numbers; verify: test that stale results are discarded, ATM10 typing test shows no frame over 16 ms caused by JEI.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `ingredient-search`: Search input is never blocked, Search latency

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
