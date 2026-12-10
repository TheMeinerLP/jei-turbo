# Proposal

Ships as: `perf(cache): cache derived search data across sessions`
Wave: 3 · Depends on: `lazy-search-indexes`, `async-join-pipeline`

## Why

With an unchanged mod list and server, every join recomputes the same search data; a fingerprinted cache turns that into a fast load, and /reload into a warm join. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Implement the fingerprint (mods + jar hashes, configs, language, resource packs, ingredient UIDs with component hashes, recipe and tag payload hashes) with per-mod sub-fingerprints; verify: unit tests that each input change changes the fingerprint.
- Implement the cache file format (header, checksum, atomic write, memory-mapped read, max 3 fingerprints, config switch); verify: unit tests for corrupted, truncated, foreign-version and concurrent-write files.
- Fill indexes from the cache on a hit and reuse unaffected entries on a partial hit; verify: ATM10 warm join ≤ 1 s JEI-owned render-thread time and fully usable ≤ 5 s.
- Make `RecipesUpdatedEvent` restarts reuse unchanged ingredient data; verify: `/reload` on an ATM10 test world meets the warm budget.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `derived-data-cache`: Cache derived search data across sessions, Fingerprint covers every input, Partial reuse, Cache failures fall back safely, Bounded size and user control, Rendering stays live
- `world-join-loading`: Recipe resync costs no more than a warm join

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
