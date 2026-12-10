# Proposal

Ships as: `feat(security): harden cache, network and mixin boundaries`
Wave: 3 (requirements bind `derived-data-cache` and `server-assisted-index-sync` from their start) · Depends on: none for the threat model; enforcement tasks land with the changes they guard

## Why

The performance work adds new attack and failure surfaces that upstream JEI does not have: files read back from disk, data received from servers, mixins into other mods and a public release channel. A malicious or broken server, a tampered cache file or a compromised build dependency must never crash the client, exhaust its memory or run foreign code.

## What Changes

- Write a threat model for the fork (assets, entry points, attackers: malicious server, local tampering, supply chain).
- Treat every cache file and every network payload as untrusted input: bounded sizes, checked formats, no Java serialization or reflection-driven decoding.
- Bound network payloads (size, decompression ratio, entry counts, rate) and fail closed to local computation.
- Restrict mixins to an allow-list of targets and versions, reviewed per change.
- Secure the supply chain: Gradle dependency verification, pinned versions, reproducible release jars with published checksums.

## Capabilities

### New Capabilities

- `security-boundaries`: handling of untrusted input (cache, network), resource limits, mixin scope and release integrity.

### Modified Capabilities

None.

## Impact

Cache format and loader (`derived-data-cache`), network payload handling (`server-assisted-index-sync`), mixin config plugin (`add-plugin-acceleration-framework`), build and release pipeline.
