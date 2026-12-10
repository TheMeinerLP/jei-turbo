# Tasks

## 1. Implementation

- [ ] 1.1 Mark incomplete search results and refresh them when indexes complete; verify: test for incomplete-then-complete result.
- [ ] 1.2 Run queries on workers with debounce and sequence numbers; verify: test that stale results are discarded, ATM10 typing test shows no frame over 16 ms caused by JEI.
- [ ] 1.3 Open the code pull request titled `perf(search): run search queries off the render thread`; verify: PR is open and links the timing report before/after.
