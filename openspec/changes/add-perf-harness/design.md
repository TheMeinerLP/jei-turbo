# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D1 Base: fork upstream `1.21.1` head, keep API and mod id
Merge upstream releases by hand. Alternative "base on tag v19.70.0" rejected: we would
lose upstream fixes and still need the same rebase work later; the API only grew.
All fork changes stay inside non-API packages so upstream merges conflict as little
as possible.

### D11 Measurement harness
`load-telemetry` report (spec) plus: a JMH module for index build and query paths fed
with a recorded ingredient dump, and a scripted ATM10 reference join (Prism instance,
fixed world, fixed seed) that writes the JSON report. All acceptance numbers in the
specs are taken from this harness on the reference machine.
