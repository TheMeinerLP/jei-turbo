# Proposal

Ships as: `perf(vanilla): de-duplicate creative tab stacks before computing uids`
Wave: 1 · Depends on: none

## Why

Registering ingredients takes 5.3 s in ATM10, largely from computing subtype uids for the same stack once per creative tab. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- De-duplicate creative-tab stacks before computing subtype UIDs and walk each tab once; verify: same ingredient list (golden comparison) and lower "Registering ingredients" time in the report.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

None: pure performance or tooling change without spec-level behaviour (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
