# Proposal

Ships as: `feat(network): let servers announce and share jei index data`
Wave: 4 · Depends on: `derived-data-cache`, `harden-security-boundaries`

## Why

A dedicated server knows the exact recipes and tags every client will receive, and it can hash them once instead of every client doing so on each join. Clients with a matching local cache could then skip validation work, and clients without one could receive server-side derived data instead of computing it. Not everything can move to the server: display names and tooltips depend on the client's language, resource packs and client-only mods, so they stay client-side.

## What Changes

- Spike first: measure how much of the warm and cold join the server could take over in ATM10, with a go/no-go gate before building the rest.
- Optional server component (same jar) that, on join, sends a content fingerprint of recipes, tags and registries, computed once per server start and on `/reload`.
- Client uses the announced fingerprint to select its cache without hashing payloads itself.
- Optionally, the server sends compact, server-knowable derived data (recipe input/output indexes, tag memberships, identifiers) in bounded, compressed chunks; the client fills its indexes from it and computes the client-only parts (names, tooltips) locally.
- Without the server component, and with any server not running the fork, the client behaves exactly as without this change.

## Capabilities

### New Capabilities

- `server-index-sync`: optional server-to-client announcement of a content fingerprint and transfer of server-knowable index data, with fallback.

### Modified Capabilities

None.

## Impact

New network payloads (NeoForge payload registration, optional on both sides), server start and reload hooks, client index loader. Security limits from `security-boundaries` apply to every payload.
