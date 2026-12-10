# Proposal

Ships as: `perf(search): build search indexes in stages and only when needed`
Wave: 1 · Depends on: none

## Why

Building the search index takes 18.2 s in ATM10 because all seven indexes, including tooltips for 87,953 ingredients, are built eagerly and sequentially. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Precompute and store lower-cased search strings per element once; remove repeated recomputation in `ListElementInfo`; verify: JMH index-build time drops and unit tests for string equivalence pass.
- Build indexes in stages and in parallel on workers (names/identifiers first); skip `DISABLED` modes and build `REQUIRE_PREFIX` modes on first use; verify: unit tests per search mode and golden comparison clean.
- Isolate faulty ingredient names/tooltips (index what is readable, log once); verify: unit test with a throwing ingredient.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `ingredient-search`: Search data is built only when needed, Faulty ingredients do not break the index

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
