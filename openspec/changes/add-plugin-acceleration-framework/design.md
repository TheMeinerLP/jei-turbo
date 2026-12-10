# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D7 Third-party accelerations as conditional mixins
A mixin config plugin (`IMixinConfigPlugin.shouldApplyMixin`) checks the target mod and
version range from a small table, plus a config switch, before applying a mixin.
Initial candidates from the baseline: farmersdelight (2.0 s), create (1.5 s),
botanypots (1.3 s), industrialforegoing (0.5 s), sophisticatedstorage(inmotion) category
extensions (0.8 s), kubejs runtime (1.9 s). Each is profiled first; typical causes are
repeated recipe-manager scans per category or per-item stack building, which a mixin can
replace with one pass or a memoized lookup. Each acceleration is wrapped so that a throw
falls back to the original method (`specs/third-party-plugin-acceleration`).
