# Spec Delta

## Purpose

Defines how the ingredient list and search stay responsive in large packs, including when mods add, remove, hide or show ingredients while the game is running.

## ADDED Requirements

### Requirement: Search input is never blocked
Typing in the JEI search field SHALL never delay a frame by more than 16 ms. Results for a query SHALL replace earlier results when ready; a stale query SHALL be discarded.

#### Scenario: Fast typing in ATM10
- **WHEN** a player types a ten-character query quickly with the ATM10 reference list (about 88,000 ingredients)
- **THEN** every keystroke appears immediately and only the result of the final query is shown

### Requirement: Search latency
A plain name query SHALL return results within 50 ms and a tooltip, tag or mod query within 200 ms on the ATM10 reference, once the index for that search mode is built.

#### Scenario: Name search
- **WHEN** the player searches for `iron` after JEI is fully loaded
- **THEN** results appear within 50 ms

#### Scenario: Tooltip search
- **WHEN** the player searches with tooltip search enabled after the tooltip index is built
- **THEN** results appear within 200 ms
