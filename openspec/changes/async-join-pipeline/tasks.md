# Tasks

## 1. Implementation

- [ ] 1.1 Re-express `JeiStarter.start()` as a `CompletableFuture` graph: plugin callbacks on the render lane in upstream order, JEI-internal stages on workers; verify: plugin call-order test against a recorded upstream order, golden comparison clean, ATM10 join shows the player can move during load.
- [ ] 1.2 Serve early recipe lookups and searches from a queue once their part is ready; verify: test that a lookup issued before readiness completes after publication without blocking.
- [ ] 1.3 Produce tooltips on workers for allow-listed providers and time-sliced on the render lane for the rest, with automatic demotion on exception; verify: unit test for demotion, ATM10 join longest JEI frame stall ≤ 100 ms.
- [ ] 1.4 Index runtime additions on workers and spread batches over 1,000 elements across frames; verify: ATM10 quest completion test without visible stall.
- [ ] 1.5 Move recipe layout indexing to workers for allow-listed categories and time-slice the rest; verify: golden comparison clean and lower "Registering recipes" render-thread time.
- [ ] 1.6 Open the code pull request titled `perf(core): load jei in the background on world join`; verify: PR is open and links the timing report before/after.
