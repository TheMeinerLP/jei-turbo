# Proposal

Ships as: `perf(vanilla): reduce work in vanilla recipe makers`
Wave: 1 · Depends on: none

## Why

The vanilla plugin's recipe registration takes 5.9 s in ATM10; anvil recipes iterate items x enchantments x levels. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Reduce `AnvilRecipeMaker` and other vanilla recipe makers to per-item work or lazy creation where the API allows; verify: identical recipes (golden comparison) and lower `jei:minecraft` recipe time.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

None: pure performance or tooling change without spec-level behaviour (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
