# Tasks

## 1. Implementation

- [ ] 1.1 Precompute and store lower-cased search strings per element once; remove repeated recomputation in `ListElementInfo`; verify: JMH index-build time drops and unit tests for string equivalence pass.
- [ ] 1.2 Build indexes in stages and in parallel on workers (names/identifiers first); skip `DISABLED` modes and build `REQUIRE_PREFIX` modes on first use; verify: unit tests per search mode and golden comparison clean.
- [ ] 1.3 Isolate faulty ingredient names/tooltips (index what is readable, log once); verify: unit test with a throwing ingredient.
- [ ] 1.4 Open the code pull request titled `perf(search): build search indexes in stages and only when needed`; verify: PR is open and links the timing report before/after.
