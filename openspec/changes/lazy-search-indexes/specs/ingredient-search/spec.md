# Spec Delta

## Purpose

Defines how the ingredient list and search stay responsive in large packs, including when mods add, remove, hide or show ingredients while the game is running.

## ADDED Requirements

### Requirement: Search data is built only when needed
Expensive search data (tooltips, tags, colours, creative tabs, resource locations) SHALL be built in the background or on first use of its search mode, never as a blocking step of the join. Disabled search modes SHALL cost nothing.

#### Scenario: Tooltip search used before its index is ready
- **WHEN** the player runs a tooltip query before the tooltip index is complete
- **THEN** name matches are shown at once, the result is marked as incomplete and it updates once the tooltip index is complete

#### Scenario: Disabled mode
- **WHEN** colour search is disabled in the config
- **THEN** no colour data is computed during the session

### Requirement: Faulty ingredients do not break the index
An ingredient whose name or tooltip throws SHALL be indexed with the data that could be read, logged once, and SHALL NOT abort or slow down indexing of other ingredients.

#### Scenario: Tooltip throws
- **WHEN** one ingredient's tooltip throws an exception during indexing
- **THEN** that ingredient is still findable by name and the error is logged once with the ingredient's id
