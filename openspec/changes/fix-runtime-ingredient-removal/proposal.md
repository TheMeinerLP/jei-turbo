# Proposal

Ships as: `fix(ingredients): remove runtime-removed ingredients from search`
Wave: 1 · Depends on: none

## Why

Code reading suggests ingredients removed at runtime stay in the search index; this must be reproduced by a failing test and fixed. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Write a failing test that reproduces removal leaving elements in the index, then fix removal to delete documents and list entries; verify: the test passes.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

None: pure performance or tooling change without spec-level behaviour (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
