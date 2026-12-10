# Proposal

Ships as: `perf(core): add frame-budgeted render lane and worker pool`
Wave: 0 · Depends on: none

## Why

Moving work off the frozen render thread needs a shared, cancellable scheduling foundation that later changes build on. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Add the frame-budgeted render-lane executor (default 4 ms per frame) with unit tests that drive frames explicitly; verify: tests show queued steps spread across frames and order kept.
- Add the `jei-worker` pool (bounded, daemon, named) and generation-based cancellation; verify: unit tests for cancel-on-disconnect and that stale generations never publish.
- Add immutable runtime snapshots with atomic publication and per-part readiness (list, name search, full search, recipes); verify: concurrency unit tests (no torn reads) and the loading indicator visible in an ATM10 join.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

None: pure performance or tooling change without spec-level behaviour (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
