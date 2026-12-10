# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D4 Derived-data cache
A versioned binary file per fingerprint under `config/jei/cache/` (or the JEI data dir),
written to a temp file and moved atomically, with a header (format version, fingerprint,
checksum) and per-ingredient records (UID, lower-cased search strings per index).
Loaded via a memory-mapped read on the worker lane; the Lucene indexes are filled
from it instead of from tooltips. Fingerprint = hash of: mod ids + versions + jar
hashes, JEI config, language, active resource packs, the ordered ingredient UID list
with data-component hashes, and hashes of the received recipe and tag payloads. Per-mod
sub-fingerprints allow partial reuse (`specs/derived-data-cache`, "Partial reuse").
Alternative "SQLite/H2" rejected: a flat sequential file is faster to load, adds no
dependency, and we never query it, we only stream it. Alternative "persist the Lucene
index directory" kept as a follow-up if loading from our file is too slow.

### D9 Restart is a warm join
`restart()` on `RecipesUpdatedEvent` computes the new fingerprint first. Unchanged
ingredient data reuses the current search index and only the recipe part is rebuilt.
