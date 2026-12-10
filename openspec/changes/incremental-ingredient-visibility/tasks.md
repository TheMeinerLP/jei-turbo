# Tasks

## 1. Implementation

- [ ] 1.1 Replace list invalidation on visibility change with in-place patching and batched listener notification; verify: unit test with 50 and 20,000 changes, JMH shows O(k log n) behaviour.
- [ ] 1.2 Open the code pull request titled `perf(ingredients): patch ingredient list on visibility changes`; verify: PR is open and links the timing report before/after.
