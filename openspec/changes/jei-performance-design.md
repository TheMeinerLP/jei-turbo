# Design

## Context

See proposal.md (Why) for the ATM10 baseline. Code facts this design builds on
(branch `1.21.1`, file references relative to the repo root):

- Start-up is triggered by `StartEventObserver` after `LoggingIn` + `RecipesUpdatedEvent`
  and runs `JeiStarter.start()` entirely on the render thread. Nothing on the start-up
  path is asynchronous. A later `RecipesUpdatedEvent` (`/reload`, server resync) calls
  `restart()`, which repeats the full path (`NeoForge/.../startup/StartEventObserver.java`).
- The search index is Lucene 10.5 (`Common/.../search/LuceneSearchStorage*`), seven
  indexes built by `ElementSearch` from `ElementPrefixParser`: names, mod names, tags,
  tooltips, creative tabs, colours, identifiers. Each ingredient's `ListElementInfo`
  computes names eagerly; tooltips are rendered for every ingredient at build time in
  both normal and advanced mode (`Gui/.../ingredients/ListElementInfo.java`).
  `REQUIRE_PREFIX` still builds the tooltip index; only `DISABLED` skips it.
- Unprefixed search tokens query every `ENABLED` index with leading-wildcard queries,
  synchronously per keystroke, on the render thread, without debounce.
- Visibility changes invalidate the cached list; the next frame re-filters and re-sorts
  all ~88k elements. Runtime additions render tooltips synchronously; runtime removal
  appears to leave elements in the index (to be confirmed by test).
- `ItemStackListFactory` walks every creative tab twice and computes subtype UIDs per
  tab entry before de-duplication. `RecipeManagerInternal.addRecipe` runs each
  category's layout builder for every recipe eagerly. `AnvilRecipeMaker` is
  items × enchantments × levels.
- ATM10 ships JEI 19.70.0; the fork's base is the head of upstream `1.21.1`
  (19.76.x). The public API between them only grew (additions only), so addons built
  against 19.70 keep linking.

## Goals / Non-Goals

**Goals:**
- Meet the budgets in `specs/world-join-loading` and `specs/ingredient-search` on the
  ATM10 reference without changing the pack.
- Make `/reload` and server recipe resyncs as cheap as a warm join.

**Non-Goals:**
- Client start-up until the title screen (68–90 s in ATM10). JEI does almost nothing
  there; it is other mods. Out of scope.
- Fabric and Forge loaders: kept compiling, not optimized or tested in this change.
- Changing what third-party plugins register, or skipping their callbacks.
- Rendering performance of the overlay while idle (not reported as a problem).

## Decisions

### D1 Base: fork upstream `1.21.1` head, keep API and mod id
Merge upstream releases by hand. Alternative "base on tag v19.70.0" rejected: we would
lose upstream fixes and still need the same rebase work later; the API only grew.
All fork changes stay inside non-API packages so upstream merges conflict as little
as possible.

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

### D3 Search index: staged and lazy
Build order: names and identifiers first (cheap, makes the list usable), then mod names
and tags, then tooltips, creative tabs and colours. Indexes for `DISABLED` modes are
never built. Indexes for `REQUIRE_PREFIX` modes are built on first use of their prefix.
Unprefixed queries use only ready indexes and mark the result as incomplete until the
rest is ready. Per-ingredient strings are lower-cased once and stored; `ListElementInfo`
stops recomputing them.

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

### D5 Incremental runtime changes
Visibility changes update a hidden-bitset and patch the cached, sorted list in place
(O(k log n) for k changed elements) instead of nulling it. Additions are indexed on the
worker lane (tooltips per D2), and appear in search when indexed. Removals delete the
documents from the indexes and the element from the list. Batches over 1,000 elements
are spread over frames. Listeners of `IngredientVisibility` are notified once per batch.

### D6 Search execution
The search field's responder only records the text and a sequence number. The query runs
on the worker lane after a short debounce (default 30 ms, 0 for the first keystroke),
and the result is published if its sequence number is still the latest. Completion
strings are computed incrementally instead of by full scans per revision.

### D7 Third-party accelerations as conditional mixins
A mixin config plugin (`IMixinConfigPlugin.shouldApplyMixin`) checks the target mod and
version range from a small table, plus a config switch, before applying a mixin.
Initial candidates from the baseline: farmersdelight (2.0 s), create (1.5 s),
botanypots (1.3 s), industrialforegoing (0.5 s), sophisticatedstorage(inmotion) category
extensions (0.8 s), kubejs runtime (1.9 s). Each is profiled first; typical causes are
repeated recipe-manager scans per category or per-item stack building, which a mixin can
replace with one pass or a memoized lookup. Each acceleration is wrapped so that a throw
falls back to the original method (`specs/third-party-plugin-acceleration`).

### D8 Vanilla plugin and recipe registry
- `ItemStackListFactory`: de-duplicate by item and component hash before computing
  subtype UIDs; walk each creative tab once.
- `AnvilRecipeMaker` and other `*RecipeMaker`: build lazily where the API allows
  (recipes are only needed when a category is opened), otherwise precompute per item
  instead of per item × enchantment pair.
- `RecipeManagerInternal`: keep registration order and contents identical, but move
  layout-builder execution for indexing (inputs/outputs) to the worker lane where the
  category is on the thread-safe allow-list; otherwise time-slice on the render lane.

### D9 Restart is a warm join
`restart()` on `RecipesUpdatedEvent` computes the new fingerprint first. Unchanged
ingredient data reuses the current search index and only the recipe part is rebuilt.

### D10 Micro-optimizations follow measurement
Applied only to code that Spark or JMH shows hot, each with a before/after number:
plain loops instead of streams, `Optional` and capturing lambdas in hot loops;
fastutil primitive collections (already on the classpath via Minecraft); pre-sized
collections; one-time lower-casing and string interning; no repeated `ItemStack` copies.
`CompletableFuture` and functional interfaces are used for structure (D2), not as a
speed-up by themselves.

### D11 Measurement harness
`load-telemetry` report (spec) plus: a JMH module for index build and query paths fed
with a recorded ingredient dump, and a scripted ATM10 reference join (Prism instance,
fixed world, fixed seed) that writes the JSON report. All acceptance numbers in the
specs are taken from this harness on the reference machine.

## Risks / Trade-offs

- [Off-thread tooltip code in a mod is not thread-safe] → allow-list only, exception moves
  the mod to the render lane, golden comparison test on ATM10.
- [Cache returns stale data] → broad fingerprint including server payload hashes;
  `derived-data-cache` scenarios as tests; cache switch in config.
- [Single slow plugin callback still stalls one frame] → reported by telemetry; addressed
  by D7 per plugin; cannot be fixed generally without breaking the API contract.
- [Mixins break on addon updates] → version gate, fallback, per-acceleration switch.
- [Upstream merges get harder] → changes kept in internal packages; one merge per upstream
  release, verified by the API diff and golden comparison.
- [Order-sensitive addons notice staged readiness] → API-visible calls keep upstream
  order; only JEI-internal derived data becomes available in stages.
- [More memory for snapshots and cache buffers] → old snapshot released on publish;
  budget checked in the reference run (8 GB heap).

## Migration Plan

Drop-in: players replace `jei-*.jar` with the fork. Rollback: put the upstream jar back;
configs stay compatible (`drop-in-compatibility`). The cache folder can be deleted at any
time. Releases are tagged `<upstream-version>-turbo.<n>`.

## Open Questions

- Exact allow-list of thread-safe tooltip providers: settled by testing during apply.
- Whether persisting the Lucene directory beats rebuilding from the cache file: decided by
  measurement during apply (D4 follow-up).
- Final project and jar name (`jei-turbo` is a working name).
