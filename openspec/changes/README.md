# JEI performance roadmap

Goal: joining a world in ATM10 with this fork blocks the render thread for under 5 s
of JEI work (baseline 37-46 s), search and runtime ingredient updates never stall a
frame for more than 50 ms, and every JEI addon in ATM10 works unchanged.

Full design with all decisions (D1-D11): [`jei-performance-design.md`](jei-performance-design.md).

Measured baseline (latest.log, JEI 19.70.0.469):

| Phase | Time |
|---|---|
| Building ingredient filter (search index, tooltips for all 87,953 ingredients) | 18.2 s |
| Registering recipes (all plugins) | 17.7 s |
| — of which `jei:minecraft` | 5.9 s |
| — of which farmersdelight / create / botanypots / industrialforegoing | 2.0 / 1.5 / 1.3 / 0.5 s |
| Registering ingredients (`jei:minecraft`) | 5.3 s |
| Sending runtime (`kubejs:jei` 1.9 s) | 2.4 s |
| Registering vanilla category extensions (sophisticatedstorage*) | 0.8 s |
| **Starting JEI, total** | **46.2 s** |

## Changes and waves

Changes in the same wave are independent and can be implemented in parallel, each in
its own worktree and pull request. A change starts once all its dependencies are merged.

| Wave | Change | Ships as | Depends on |
|---|---|---|---|
| 0 | `add-perf-harness` | test(perf) | - |
| 0 | `add-load-telemetry` | feat(telemetry) | - |
| 0 | `add-load-scheduler` | perf(core) | - |
| 0 | `enforce-architecture-rules` | test(architecture) | - |
| 1 | `dedupe-creative-tab-ingredients` | perf(vanilla) | - (quick win) |
| 1 | `speed-up-vanilla-recipe-makers` | perf(vanilla) | - (quick win) |
| 1 | `incremental-ingredient-visibility` | perf(ingredients) | - (quick win) |
| 1 | `fix-runtime-ingredient-removal` | fix(ingredients) | - |
| 1 | `lazy-search-indexes` | perf(search) | - (quick win) |
| 1 | `add-plugin-acceleration-framework` | perf(compat) | - |
| 2 | `async-join-pipeline` | perf(core) | `add-load-scheduler`, `lazy-search-indexes` |
| 2 | `async-search-queries` | perf(search) | `add-load-scheduler`, `lazy-search-indexes` |
| 3 | `derived-data-cache` | perf(cache) | `lazy-search-indexes`, `async-join-pipeline` |
| 3 | `early-start-during-world-load` | perf(core) | `async-join-pipeline`, `derived-data-cache` |
| 3 | `harden-security-boundaries` | feat(security) | threat model now; limits land with cache and network |
| 3 | one change per accelerated plugin (farmersdelight, create, botanypots, industrialforegoing, sophisticatedstorage, kubejs) | perf(compat) | `add-plugin-acceleration-framework`, profile from `add-perf-harness` |
| 4 | `server-assisted-index-sync` | feat(network) | `derived-data-cache`, `harden-security-boundaries`; spike decides go/no-go |

Waves 0 and 1 run together: quick wins do not need the scheduler, and their effect is
visible on the client with the telemetry report.

## Not yet split into changes

## 8. Micro-optimizations

- [ ] 8.1 From the Spark profiles after groups 2–7, optimize the remaining top hot methods (streams to loops, primitive collections, pre-sizing, interning); verify: each change has a JMH or report before/after number in its commit message, golden comparison clean.

## 9. Integration

- [ ] 9.1 Run the full reference script (three cold, three warm joins, `/reload`, typing test, quest test) and file the summary under `docs/perf/results/`; verify: every budget in `world-join-loading` and `ingredient-search` is met or the gap is listed.
- [ ] 9.2 Play-test ATM10 for one session with the fork on a server, checking JEI addons (AE2, RS, Mekanism, Create, FTB Quests, KubeJS) and the error count against upstream; verify: no new JEI-related errors in the log.
- [ ] 9.3 Open the code pull request titled `perf(core): cut jei world-join time and runtime stalls`; verify: PR is open with the results summary linked.
