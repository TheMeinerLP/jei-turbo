# Proposal

Ships as: `test(perf): add performance and compatibility harness`
Wave: 0 · Depends on: none

## Why

Every later change must prove its gain and its drop-in safety with the same numbers; without a reference harness, results are anecdotes. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Build the unmodified fork for NeoForge 1.21.1 and swap it into a copy of the ATM10 Prism instance; verify: join works and "Starting JEI took" is within 10% of the 19.70 baseline (37–46 s).
- Script the reference join (fixed world, fixed seed, three cold and three warm runs) that collects the JSON reports into one summary; verify: two consecutive script runs differ by less than 10% per phase.
- Record a Spark profile of a baseline join and of typing a ten-character search, and file both under `docs/perf/baseline/`; verify: profiles exist and the top 20 hot methods are listed in `docs/perf/baseline/README.md`.
- Add a JMH module that builds and queries the search index from a recorded ATM10 ingredient dump; verify: `./gradlew :Benchmarks:jmh` prints build and query times.
- Add the golden-comparison tool (recorded searches and recipe lookups, compared between two jars); verify: comparing upstream with the unmodified fork reports no differences.
- Add an API compatibility check (e.g. japicmp) against upstream 19.70.0 and the fork's base to the build; verify: the check passes on the unmodified fork and fails on a deliberately removed API method.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `drop-in-compatibility`: Same mod identity, Binary-compatible public API, Plugin callbacks keep thread and order, Config compatibility, Same visible results

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
