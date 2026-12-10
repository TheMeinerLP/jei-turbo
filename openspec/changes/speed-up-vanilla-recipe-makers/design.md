# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D8 Vanilla plugin and recipe registry
- `ItemStackListFactory`: de-duplicate by item and component hash before computing
  subtype UIDs; walk each creative tab once.
- `AnvilRecipeMaker` and other `*RecipeMaker`: build lazily where the API allows
  (recipes are only needed when a category is opened), otherwise precompute per item
  instead of per item × enchantment pair.
- `RecipeManagerInternal`: keep registration order and contents identical, but move
  layout-builder execution for indexing (inputs/outputs) to the worker lane where the
  category is on the thread-safe allow-list; otherwise time-slice on the render lane.
