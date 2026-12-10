# Tasks

## 1. Implementation

- [ ] 1.1 Add the frame-budgeted render-lane executor (default 4 ms per frame) with unit tests that drive frames explicitly; verify: tests show queued steps spread across frames and order kept.
- [ ] 1.2 Add the `jei-worker` pool (bounded, daemon, named) and generation-based cancellation; verify: unit tests for cancel-on-disconnect and that stale generations never publish.
- [ ] 1.3 Add immutable runtime snapshots with atomic publication and per-part readiness (list, name search, full search, recipes); verify: concurrency unit tests (no torn reads) and the loading indicator visible in an ATM10 join.
- [ ] 1.4 Open the code pull request titled `perf(core): add frame-budgeted render lane and worker pool`; verify: PR is open and links the timing report before/after.
