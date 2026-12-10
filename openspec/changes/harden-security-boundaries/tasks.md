# Tasks

## 1. Threat model

- [ ] 1.1 Write `docs/security/threat-model.md` (assets, entry points: cache files, server payloads, mixins, release channel; attackers: malicious server, local tampering, supply chain; mitigations mapped to requirements); verify: every requirement of `security-boundaries` is referenced by at least one threat.

## 2. Untrusted input

- [ ] 2.1 Add limit and validation rules to the cache reader with unit tests for oversized lengths, truncation and checksum mismatch; verify: tests pass and the reader has no Java serialization or reflection.
- [ ] 2.2 Add a fuzz test (Jazzer or a seeded random-bytes test) for the cache reader with a fixed seed; verify: 100,000 inputs run without uncaught exceptions or allocation over the limit.
- [ ] 2.3 Add payload limits (compressed and decompressed size, ratio, entry count, rate) to the network decoder with unit tests for a decompression bomb and a flood; verify: tests pass and fallback to local computation is asserted.
- [ ] 2.4 Check server-provided ids against client registries and count ignored entries in telemetry; verify: unit test with unknown ids.

## 3. Mixins and release

- [ ] 3.1 Add a build check that compares mixin targets with the reviewed allow-list; verify: an unlisted target fails the build.
- [ ] 3.2 Enable Gradle dependency verification and reproducible archive settings; publish SHA-256 checksums with release artifacts; verify: a modified checksum fails the build and two clean builds produce the same jar hash.
- [ ] 3.3 Open the code pull request titled `feat(security): harden cache, network and mixin boundaries`; verify: PR is open and links the threat model.
