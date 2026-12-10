# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D5 Incremental runtime changes
Visibility changes update a hidden-bitset and patch the cached, sorted list in place
(O(k log n) for k changed elements) instead of nulling it. Additions are indexed on the
worker lane (tooltips per D2), and appear in search when indexed. Removals delete the
documents from the indexes and the element from the list. Batches over 1,000 elements
are spread over frames. Listeners of `IngredientVisibility` are notified once per batch.
