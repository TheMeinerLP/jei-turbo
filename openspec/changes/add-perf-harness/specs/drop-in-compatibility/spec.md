# Spec Delta

## Purpose

Guarantees that the fork replaces upstream JEI of the same Minecraft version by swapping one jar, with no change to addons, configs or modpack scripts.

## ADDED Requirements

### Requirement: Same mod identity
The fork SHALL register under the mod id `jei` and declare the same provided API version as the upstream JEI release it is based on, so that mods depending on `jei` resolve against it.

#### Scenario: Addon dependency resolves
- **WHEN** a mod declares a required dependency on `jei` within the upstream version range
- **THEN** the mod loader resolves the dependency to the fork and loads the mod

#### Scenario: Fork and upstream installed together
- **WHEN** both the fork and an upstream JEI jar are in the mods folder
- **THEN** the loader refuses to start with a duplicate-mod error naming both files

### Requirement: Binary-compatible public API
Every public type, method and field under `mezz.jei.api` of the base upstream release SHALL remain present with the same signature, and its documented behaviour SHALL be unchanged.

#### Scenario: API surface diff
- **WHEN** the API jar of the fork is compared with the API jar of the base upstream release by an API compatibility checker
- **THEN** the checker reports no removed or changed public signatures

#### Scenario: Addons work unchanged in ATM10
- **WHEN** ATM10 is started with the fork in place of upstream JEI and a world is joined
- **THEN** every JEI plugin that loads with upstream JEI also loads, registers the same recipe categories and reports no new errors

### Requirement: Plugin callbacks keep thread and order
Plugin callbacks defined by the API SHALL be invoked on the same thread and in the same relative order as in upstream JEI, so that plugins relying on client state stay correct.

#### Scenario: Registration order
- **WHEN** plugins are loaded on world join
- **THEN** each plugin receives subtypes, ingredients, categories, recipes and runtime callbacks in the upstream order, on the render thread

### Requirement: Config compatibility
The fork SHALL read and write the existing JEI config files, bookmarks and blacklist without migration and SHALL tolerate new options being absent.

#### Scenario: Existing pack config
- **WHEN** the fork starts with a `config/jei` directory written by upstream JEI
- **THEN** all existing settings, bookmarks and hidden ingredients take effect unchanged

#### Scenario: Revert to upstream
- **WHEN** a player replaces the fork with upstream JEI after using the fork
- **THEN** upstream JEI starts with the same settings, bookmarks and hidden ingredients

### Requirement: Same visible results
For identical content, the ingredient list, search results, recipe lookups and recipe layouts SHALL match upstream JEI, apart from timing.

#### Scenario: Golden comparison
- **WHEN** a recorded set of searches and recipe lookups is replayed against upstream JEI and the fork with the same mod list
- **THEN** both return the same ingredients in the same order and the same recipes per category
