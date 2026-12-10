# Tasks

## 1. Spike and decision

- [ ] 1.1 Prototype the fingerprint and a server-side dump of recipe indexes and tag memberships on an ATM10 server; measure payload size and the client time it would save on a cold and a warm join; record go/no-go in `design.md`; verify: numbers and decision are written down.

## 2. Fingerprint announcement

- [ ] 2.1 Register an optional NeoForge payload for the fingerprint, sent at join when the client advertises support; verify: unit tests for encode/decode and integration tests for all four client/server combinations from the spec.
- [ ] 2.2 Compute the fingerprint once per server start and per `/reload`; verify: unit test that reload changes it only when content changes.
- [ ] 2.3 Use the announced fingerprint for cache selection on the client; verify: warm-join test without client-side payload hashing.

## 3. Data transfer (only on "go")

- [ ] 3.1 Send server-knowable index data in bounded, compressed chunks after login, within `security-boundaries` limits; verify: unit tests for chunking and limits.
- [ ] 3.2 Fill client indexes from received data when it arrives before local computation; verify: tests for early and late arrival.
- [ ] 3.3 Measure an ATM10 cold join with and without transfer; verify: saving of at least 3 s or the transfer is disabled by default.
- [ ] 3.4 Open the code pull request titled `feat(network): let servers announce and share jei index data`; verify: PR is open with measurements.
