# Spec Delta

## Purpose

Defines how the ingredient list and search stay responsive in large packs, including when mods add, remove, hide or show ingredients while the game is running.

## ADDED Requirements

### Requirement: Incremental runtime ingredient changes
Adding, removing, hiding or showing ingredients at runtime SHALL update the list and the index incrementally, in time proportional to the number of changed ingredients, and SHALL NOT delay a frame by more than 16 ms per 1,000 changed ingredients.

#### Scenario: Quest completion reveals items
- **WHEN** a quest mod reveals 50 hidden ingredients through the JEI API
- **THEN** they appear in the list and in search without a visible stall

#### Scenario: Bulk change
- **WHEN** a mod removes 20,000 ingredients at runtime
- **THEN** the change is applied over several frames, the game keeps rendering and the list is consistent afterwards
