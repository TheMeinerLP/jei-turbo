# Tasks

## 1. Implementation

- [ ] 1.1 Start registry-only stages on the loading screen with cancellation on abort; verify: unit test drives a connect-abort-connect sequence and no stale stage publishes.
- [ ] 1.2 Hook the integrated server's recipe and tag load to feed the recipe stage early in single player; verify: test with a fake integrated server that recipe stage starts before the join event.
- [ ] 1.3 Reconcile early results with login-synced data and rebuild differing parts; verify: unit test with changed tags.
- [ ] 1.4 Pre-cache tooltip search text on the title screen, server list and loading screens using idle frames and allow-listed workers, marking entries that depend on server-synced registries; verify: test with a fake frame clock shows the per-frame budget is kept and server-dependent entries are recomputed after a changed sync.
- [ ] 1.5 Measure a new ATM10 single-player world and a multiplayer join with the timing report; verify: single player fully usable within 2 s after the world is shown.
- [ ] 1.6 Open the code pull request titled `perf(core): start jei loading while the world is still loading`; verify: PR is open with before/after numbers.
