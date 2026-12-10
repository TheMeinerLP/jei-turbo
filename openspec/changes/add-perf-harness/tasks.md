# Tasks

## 1. Implementation

- [ ] 1.1 Build the unmodified fork for NeoForge 1.21.1 and swap it into a copy of the ATM10 Prism instance; verify: join works and "Starting JEI took" is within 10% of the 19.70 baseline (37–46 s).
- [ ] 1.2 Script the reference join (fixed world, fixed seed, three cold and three warm runs) that collects the JSON reports into one summary; verify: two consecutive script runs differ by less than 10% per phase.
- [ ] 1.3 Record a Spark profile of a baseline join and of typing a ten-character search, and file both under `docs/perf/baseline/`; verify: profiles exist and the top 20 hot methods are listed in `docs/perf/baseline/README.md`.
- [ ] 1.4 Add a JMH module that builds and queries the search index from a recorded ATM10 ingredient dump; verify: `./gradlew :Benchmarks:jmh` prints build and query times.
- [ ] 1.5 Add the golden-comparison tool (recorded searches and recipe lookups, compared between two jars); verify: comparing upstream with the unmodified fork reports no differences.
- [ ] 1.6 Add an API compatibility check (e.g. japicmp) against upstream 19.70.0 and the fork's base to the build; verify: the check passes on the unmodified fork and fails on a deliberately removed API method.
- [ ] 1.7 Open the code pull request titled `test(perf): add performance and compatibility harness`; verify: PR is open and links the timing report before/after.
