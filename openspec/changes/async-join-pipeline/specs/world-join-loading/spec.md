# Spec Delta

## Purpose

Defines how JEI loads on a world or server join so that the player can play immediately while JEI becomes available in the background, with measurable limits on render-thread blocking.

## ADDED Requirements

### Requirement: Player is not frozen while JEI loads
After the world is shown, JEI loading SHALL NOT keep the client from rendering and accepting input. Work that must run on the render thread SHALL be spread over frames.

#### Scenario: Join ATM10 server
- **WHEN** a player joins a world or server with the ATM10 reference mod list
- **THEN** the client keeps rendering and the player can move and open inventories while JEI is still loading

#### Scenario: Longest stall caused by JEI
- **WHEN** the reference join is profiled
- **THEN** no single frame is delayed by more than 100 ms by JEI-owned code

### Requirement: Render-thread budget for JEI-owned work
JEI-owned work on the render thread during a join SHALL stay within a fixed budget, measured on the ATM10 reference: at most 3 s on a cold join and at most 1 s on a join with a valid cache. Time spent inside third-party plugin callbacks is reported separately.

#### Scenario: Cold join budget
- **WHEN** the reference pack joins a world with no cache present
- **THEN** the timing report shows at most 3 s of JEI-owned render-thread time

#### Scenario: Warm join budget
- **WHEN** the reference pack joins again with unchanged content and a valid cache
- **THEN** the timing report shows at most 1 s of JEI-owned render-thread time

### Requirement: Time to fully usable JEI
JEI SHALL be fully usable (ingredient list, search and recipe lookup) within 15 s of the world being shown on a cold join and within 5 s on a warm join of the ATM10 reference on the reference machine.

#### Scenario: Warm join availability
- **WHEN** the reference pack joins with a valid cache
- **THEN** search and recipe lookup return complete results within 5 s after the world is shown

### Requirement: Visible loading state
While JEI is not yet fully usable, its overlay SHALL show that it is loading and how far it is, instead of an empty or partial list without notice.

#### Scenario: Open inventory during load
- **WHEN** the player opens an inventory before the ingredient list is ready
- **THEN** the JEI area shows a loading indicator with progress and no error

### Requirement: Early lookups are served, not dropped
A recipe or usage lookup or a search issued before loading completes SHALL be answered as soon as the data it needs is ready, without blocking the render thread while waiting.

#### Scenario: Press recipe key during load
- **WHEN** the player presses the show-recipe key on an item before recipes are indexed
- **THEN** the recipe screen opens once the data is ready, and the game keeps rendering in between

### Requirement: Disconnect during load
Leaving the world while JEI is loading SHALL cancel the background work cleanly without errors, leaks or effect on the next join.

#### Scenario: Leave mid-load
- **WHEN** the player disconnects while JEI is still loading and then joins another world
- **THEN** no background task from the first join touches the second join's data and the log shows no exception
