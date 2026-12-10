# Tasks

## 1. Rules and checks

- [ ] 1.1 Add ArchUnit as a test dependency and an architecture test source set; verify: an empty rule set runs in `./gradlew :Common:test`.
- [ ] 1.2 Implement rules for dependency direction, static mutable state, time sources, ad-hoc concurrency and sleeping tests, scoped to fork packages; verify: one deliberately violating fixture per rule makes the test fail with a clear message.
- [ ] 1.3 Implement the size-limit check with a reviewed exemption annotation; verify: fixture over the limit fails, fixture with exemption passes.
- [ ] 1.4 Add `docs/contributing/review-checklist.md` (SOLID, KISS, F.I.R.S.T., seam rule, measured-gain rule); verify: the file exists and a new `.github/pull_request_template.md` links it.
- [ ] 1.5 Write `docs/architecture/hotspot-audit.md`: per touched upstream class, its current responsibilities, the seam each performance change should use, and the risk for upstream merges; verify: every class named in the proposal has a section.
- [ ] 1.6 Open the code pull request titled `test(architecture): enforce maintainability rules for fork code`; verify: PR is open and the architecture tests run in CI.
