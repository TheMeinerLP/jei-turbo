# Tasks

## 1. Implementation

- [ ] 1.1 Implement the fingerprint (mods + jar hashes, configs, language, resource packs, ingredient UIDs with component hashes, recipe and tag payload hashes) with per-mod sub-fingerprints; verify: unit tests that each input change changes the fingerprint.
- [ ] 1.2 Implement the cache file format (header, checksum, atomic write, memory-mapped read, max 3 fingerprints, config switch); verify: unit tests for corrupted, truncated, foreign-version and concurrent-write files.
- [ ] 1.3 Fill indexes from the cache on a hit and reuse unaffected entries on a partial hit; verify: ATM10 warm join ≤ 1 s JEI-owned render-thread time and fully usable ≤ 5 s.
- [ ] 1.4 Make `RecipesUpdatedEvent` restarts reuse unchanged ingredient data; verify: `/reload` on an ATM10 test world meets the warm budget.
- [ ] 1.5 Open the code pull request titled `perf(cache): cache derived search data across sessions`; verify: PR is open and links the timing report before/after.
