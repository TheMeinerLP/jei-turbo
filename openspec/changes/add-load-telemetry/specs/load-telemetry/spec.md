# Spec Delta

## Purpose

Makes JEI's loading cost visible from a normal log, so that improvements and regressions can be measured against a baseline without a profiler.

## ADDED Requirements

### Requirement: Per-join timing report
At the end of each join's loading, the fork SHALL log one compact report with: total wall time, JEI-owned render-thread time, background time, time per phase, the slowest plugin callbacks, the longest frame stall, cache hit or miss and active accelerations.

#### Scenario: Report after join
- **WHEN** JEI finishes loading after a join
- **THEN** the log contains one report block with all listed fields

### Requirement: Machine-readable export
The same report SHALL be writable as a JSON file when enabled in the config, so runs can be compared by script.

#### Scenario: JSON export
- **WHEN** report export is enabled and a join completes
- **THEN** a JSON file with the report fields is written under the JEI folder

### Requirement: Low overhead
Collecting the report SHALL add less than 1% to load time and SHALL NOT allocate per ingredient.

#### Scenario: Overhead check
- **WHEN** the reference join is measured with reporting enabled and disabled
- **THEN** the difference in total load time is below 1%
