# Proposal

Ships as: `feat(telemetry): report jei load timings per join`
Wave: 0 · Depends on: none

## Why

Players and developers need to see JEI's load cost per phase and plugin in a normal log, to confirm gains on their own client. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Add the `load-telemetry` per-join report (text log + optional JSON) with JEI-owned render-thread time, background time, per-phase and per-plugin times and longest frame stall; verify: unit tests for report formatting and an ATM10 join that writes the JSON file.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `load-telemetry`: Per-join timing report, Machine-readable export, Low overhead

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
