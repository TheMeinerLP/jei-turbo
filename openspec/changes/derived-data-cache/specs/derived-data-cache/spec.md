# Spec Delta

## Purpose

Lets a repeat join with unchanged content load JEI's derived data, above all the search index with tooltip text, from a local cache instead of rebuilding it, without ever showing stale or wrong data.

## ADDED Requirements

### Requirement: Cache derived search data across sessions
The fork SHALL store derived search data (display names, tooltip search text, mod names, aliases, tags per ingredient) on disk after a complete build and SHALL load it on a later join whose fingerprint matches.

#### Scenario: Second join, same server
- **WHEN** the player joins the same server again with the same mod list and nothing else changed
- **THEN** the search index is loaded from the cache and no tooltip is computed for indexing

### Requirement: Fingerprint covers every input
The cache key SHALL change whenever any input that can change derived data changes: mod list with versions and file hashes, JEI and pack config, client resource packs and language, ingredient list with its data components, and the tags and recipes received from the server.

#### Scenario: Server changes a recipe
- **WHEN** the server sends different recipes or tags than at the time the cache was written
- **THEN** the affected cache is not used and is rebuilt in the background

#### Scenario: Language switch
- **WHEN** the player switches the game language
- **THEN** search data for the new language is not taken from the cache of the old language

#### Scenario: KubeJS script change
- **WHEN** a client or server script changes item names, tooltips or hidden items
- **THEN** the cache is treated as invalid

### Requirement: Partial reuse
When only part of the inputs changed, data for ingredients that are unaffected SHALL be reused and only changed ingredients SHALL be recomputed, where the fingerprint allows that to be determined safely.

#### Scenario: One mod updated
- **WHEN** a single mod is updated and everything else is unchanged
- **THEN** only ingredients from that mod and ingredients whose data components or tags changed are re-indexed

### Requirement: Cache failures fall back safely
A missing, truncated, corrupted, foreign-version or concurrently written cache SHALL be ignored with one log line and the data SHALL be rebuilt; a cache failure SHALL never crash the game or show wrong results.

#### Scenario: Corrupted cache file
- **WHEN** the cache file is truncated or its checksum does not match
- **THEN** JEI logs one warning, rebuilds the data and overwrites the cache

#### Scenario: Two clients share an instance folder
- **WHEN** two game instances write the cache at the same time
- **THEN** neither reads a half-written file and both end with a valid cache

### Requirement: Bounded size and user control
The cache SHALL live under the instance's JEI folder, SHALL keep at most a configurable number of fingerprints (default 3, oldest removed first), and SHALL be switchable off in the config.

#### Scenario: Cache disabled
- **WHEN** the cache option is turned off
- **THEN** nothing is read from or written to disk and JEI behaves as a cold join every time

### Requirement: Rendering stays live
Cached data SHALL be used for searching and ordering only. Tooltips and names shown to the player SHALL be computed live, so state-dependent tooltips stay correct.

#### Scenario: Shift-dependent tooltip
- **WHEN** an item's tooltip shows extra lines while shift is held
- **THEN** the displayed tooltip matches upstream JEI regardless of the cache
