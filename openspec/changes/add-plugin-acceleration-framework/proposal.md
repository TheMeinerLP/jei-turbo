# Proposal

Ships as: `perf(compat): add version-gated third-party plugin accelerations`
Wave: 1 · Depends on: none

## Why

About 12 s of recipe registration in ATM10 is spent inside third-party plugins; speeding them up needs a safe, switchable mixin mechanism. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Add the conditional mixin config plugin (target mod, version range, config switch, fallback on throw, telemetry listing); verify: unit tests for absent mod, unverified version and disabled switch.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `third-party-plugin-acceleration`: Version-gated acceleration, Same results as without acceleration, Individually switchable, Failure isolation, Initial targets from measurement

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
