# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D2 Threading model: three lanes, one pipeline
- **Render lane (render thread, frame-budgeted):** everything that calls plugin code or
  reads client state that is not thread-safe. Implemented as a cooperative executor
  that runs queued steps until a per-frame budget (default 4 ms) is used up, then yields
  to rendering. A plugin callback is one indivisible step (it cannot be split), so the
  slowest callback bounds the worst frame; those are the targets for D7.
- **Worker lane (`jei-worker-N`, fixed pool, size `max(1, cores - 2)`, daemon, low
  priority):** pure JEI data work: Lucene document building and writing (Lucene's
  `IndexWriter` is thread-safe, so the seven indexes are filled in parallel), sorting,
  UID de-duplication, recipe map building, fingerprint hashing, cache I/O, search
  queries. No access to `Minecraft`, levels, players or screens.
  The JDK common pool is not used: other mods saturate it.
- **Tooltip lane:** tooltips are client-state-dependent and may call mod code. They are
  produced on the worker lane only for ingredients whose mod is on an allow-list of
  verified thread-safe tooltip providers (vanilla and mods confirmed by test). All other
  tooltips are produced on the render lane in time-sliced batches. A tooltip call that
  throws off-thread moves its mod to the render lane for the session.
- **Composition:** the load is a `CompletableFuture` graph. Dependencies follow the
  upstream phase order; stages that do not depend on each other run concurrently
  (e.g. the name index is written while recipe plugins still run on the render lane).
- **Publication:** each load builds a new immutable runtime snapshot and publishes it
  with one volatile write. Readers never lock. Partial readiness is exposed per part
  (list, name search, full search, recipes) for the loading indicator and for queued
  lookups (`specs/world-join-loading`, "Early lookups are served").
- **Cancellation:** every load carries a generation number. Disconnect or restart bumps
  it; stages check it between steps and drop results from old generations.

Alternatives rejected: running plugin callbacks off-thread (breaks addons that touch
client state; violates `drop-in-compatibility`); virtual threads (the work is CPU-bound,
they bring no gain); one big background thread (leaves cores idle).

### D8 Vanilla plugin and recipe registry
- `ItemStackListFactory`: de-duplicate by item and component hash before computing
  subtype UIDs; walk each creative tab once.
- `AnvilRecipeMaker` and other `*RecipeMaker`: build lazily where the API allows
  (recipes are only needed when a category is opened), otherwise precompute per item
  instead of per item × enchantment pair.
- `RecipeManagerInternal`: keep registration order and contents identical, but move
  layout-builder execution for indexing (inputs/outputs) to the worker lane where the
  category is on the thread-safe allow-list; otherwise time-slice on the render lane.
