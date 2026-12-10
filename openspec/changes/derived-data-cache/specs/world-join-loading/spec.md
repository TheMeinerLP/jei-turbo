# Spec Delta

## Purpose

Defines how JEI loads on a world or server join so that the player can play immediately while JEI becomes available in the background, with measurable limits on render-thread blocking.

## ADDED Requirements

### Requirement: Recipe resync costs no more than a warm join
A recipe resync from the server or a `/reload` while JEI is running SHALL reuse unchanged ingredient and search data and SHALL meet the warm-join budgets.

#### Scenario: Reload with unchanged items
- **WHEN** an operator runs `/reload` and only recipes change
- **THEN** the search index is not rebuilt and the timing report shows at most 1 s of JEI-owned render-thread time
