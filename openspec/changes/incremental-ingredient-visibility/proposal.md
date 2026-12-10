# Proposal

Ships as: `perf(ingredients): patch ingredient list on visibility changes`
Wave: 1 · Depends on: none

## Why

Every visibility change (e.g. quest mods revealing items) re-filters and re-sorts all ~88k ingredients on the next frame, which freezes the client. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Replace list invalidation on visibility change with in-place patching and batched listener notification; verify: unit test with 50 and 20,000 changes, JMH shows O(k log n) behaviour.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `ingredient-search`: Incremental runtime ingredient changes

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
