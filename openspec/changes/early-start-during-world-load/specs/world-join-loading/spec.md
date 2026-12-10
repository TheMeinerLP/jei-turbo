# Spec Delta

## Purpose

Defines how JEI loads on a world or server join so that the player can play immediately while JEI becomes available in the background, with measurable limits on render-thread blocking.

## ADDED Requirements

### Requirement: Registry-only work starts before join
Work that depends only on client registries and resources SHALL start in the background during world loading or connecting, so that it is complete or nearly complete when the world is shown.

#### Scenario: Multiplayer connect
- **WHEN** the player connects to a server and the loading screen is shown
- **THEN** the ingredient list and name index are built in the background during that time

### Requirement: Single player overlaps with world generation
In single player, JEI SHALL use recipes and tags from the integrated server as soon as they are loaded and SHALL run its recipe stage while the world is still generating.

#### Scenario: New single-player world
- **WHEN** the player creates a new world in the ATM10 reference pack
- **THEN** JEI is fully usable within 2 s after the world is shown

### Requirement: Early results are reconciled
Results computed before login SHALL be compared with the data synced at login, and any part that differs SHALL be recomputed before it is shown.

#### Scenario: Server sends different tags
- **WHEN** tags synced at login differ from those used for the early build
- **THEN** affected index parts are rebuilt and no stale search result is shown
