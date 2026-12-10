# Spec Delta

## Purpose

Lets the fork speed up known-slow third-party JEI plugins in the pack without changing those mods' jars or the pack's configuration, and without risk when a target mod is absent or updated.

## ADDED Requirements

### Requirement: Version-gated acceleration
Each bundled acceleration SHALL apply only when its target mod is loaded in a version range it was verified against. Otherwise it SHALL be skipped with one info log line.

#### Scenario: Target mod absent
- **WHEN** the target mod of an acceleration is not installed
- **THEN** the acceleration is not applied and no error or warning is logged

#### Scenario: Unverified target version
- **WHEN** the target mod is installed in a version outside the verified range
- **THEN** the acceleration is skipped and the log names the mod, its version and the verified range

### Requirement: Same results as without acceleration
An acceleration SHALL produce the same registered recipes, categories and ingredients as the unaccelerated plugin.

#### Scenario: Recipe equivalence
- **WHEN** a plugin's registrations are recorded with and without its acceleration on the reference pack
- **THEN** both recordings are equal

### Requirement: Individually switchable
Each acceleration SHALL have its own config switch, default on, and SHALL be listed with its state in the timing report.

#### Scenario: Disable one acceleration
- **WHEN** a player turns off one acceleration in the config and restarts
- **THEN** only that acceleration is inactive and the report shows it as disabled

### Requirement: Failure isolation
If an accelerated code path throws, the fork SHALL fall back to the unaccelerated behaviour for that plugin for the rest of the session and log the failure once.

#### Scenario: Acceleration throws
- **WHEN** an accelerated path throws during recipe registration
- **THEN** the plugin's original registration runs and the game continues

### Requirement: Initial targets from measurement
The first set of accelerations SHALL target the third-party plugins whose callbacks take more than 250 ms in the ATM10 baseline, each accepted only when it saves at least half of its baseline time.

#### Scenario: Baseline-driven selection
- **WHEN** an acceleration is proposed for a plugin
- **THEN** the change records the plugin's baseline time and its time with the acceleration on the reference pack
