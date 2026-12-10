# Proposal

Ships as: `perf(core): start jei loading while the world is still loading`
Wave: 3 · Depends on: `async-join-pipeline`, `derived-data-cache`

## Why

JEI starts only after login and the first recipe sync. Much of its input is known earlier: item and fluid registries and client resources are ready at the title screen, and in single player the integrated server has its recipes and tags before the player enters the world. The time spent generating or loading the world is wasted for JEI today.

## What Changes

- Start the parts of the load that depend only on client registries and resources (ingredient list, names, identifiers, mod names, cache lookup) during world load, in the background.
- In single player, read recipes and tags from the integrated server as soon as it has loaded them, and run JEI's recipe stage in parallel with world generation; plugin callbacks still run on the render thread in upstream order.
- Pre-cache tooltip search text while the title screen, server list or a loading screen is shown, using idle frames and worker threads, and store it in the derived-data cache.
- Reconcile early results with the data actually synced at login and discard anything that differs.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `world-join-loading`: adds requirements for starting before the world is shown (new requirements, added under ADDED because the capability is introduced by `async-join-pipeline` and not yet archived).

## Impact

NeoForge start-up observer, load pipeline, integrated-server hooks. No API change.
