# Proposal

Ships as: `perf(core): load jei in the background on world join`
Wave: 2 · Depends on: `add-load-scheduler`, `lazy-search-indexes`

## Why

JEI blocks the render thread for 37-46 s per join; the player should be able to play while JEI loads. Baseline and overall plan: see the ATM10 measurement in the shared roadmap (`openspec/changes/README.md`).

## What Changes

- Re-express `JeiStarter.start()` as a `CompletableFuture` graph: plugin callbacks on the render lane in upstream order, JEI-internal stages on workers; verify: plugin call-order test against a recorded upstream order, golden comparison clean, ATM10 join shows the player can move during load.
- Serve early recipe lookups and searches from a queue once their part is ready; verify: test that a lookup issued before readiness completes after publication without blocking.
- Produce tooltips on workers for allow-listed providers and time-sliced on the render lane for the rest, with automatic demotion on exception; verify: unit test for demotion, ATM10 join longest JEI frame stall ≤ 100 ms.
- Index runtime additions on workers and spread batches over 1,000 elements across frames; verify: ATM10 quest completion test without visible stall.
- Move recipe layout indexing to workers for allow-listed categories and time-slice the rest; verify: golden comparison clean and lower "Registering recipes" render-thread time.

No change to the public API, mod id or config format.

## Capabilities

### New Capabilities

- `world-join-loading`: Player is not frozen while JEI loads, Render-thread budget for JEI-owned work, Time to fully usable JEI, Visible loading state, Early lookups are served, not dropped, Disconnect during load

### Modified Capabilities

None.

## Impact

See design.md for the affected modules. Drop-in compatibility is checked by the harness from `add-perf-harness` once it exists.
