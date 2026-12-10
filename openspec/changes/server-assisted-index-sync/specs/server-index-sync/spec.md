# Spec Delta

## Purpose

Lets a server running the fork help its clients load JEI faster by announcing a content fingerprint and sharing data only the server needs to compute, while any client works unchanged without it.

## ADDED Requirements

### Requirement: Optional on both sides
The network component SHALL be optional: a client with the fork SHALL join servers without it, a vanilla or upstream-JEI client SHALL join servers with it, and neither side SHALL be disconnected or show errors.

#### Scenario: Fork client, plain server
- **WHEN** a client with the fork joins a server without the fork
- **THEN** JEI loads by local computation and no network error is logged

#### Scenario: Plain client, fork server
- **WHEN** a client without the fork joins a server with the fork
- **THEN** the client connects normally and the server sends no JEI payload to it

### Requirement: Server announces a content fingerprint
A server with the fork SHALL compute a fingerprint of its recipes, tags and registries once per start and per reload, and SHALL send it to clients with the fork at join.

#### Scenario: Warm join with announced fingerprint
- **WHEN** a client with a cache for the announced fingerprint joins
- **THEN** it selects the cache without hashing recipe and tag payloads itself

### Requirement: Server-knowable data only
The server SHALL share only data it can compute identically to the client (recipe input and output indexes, tag memberships, identifiers); names, tooltips and anything depending on client language, resources or client-only mods SHALL always be computed on the client.

#### Scenario: Client language differs from server
- **WHEN** the client uses German and the server English
- **THEN** names and tooltips in the client's index are German

### Requirement: Transfer does not slow the join
Shared data SHALL be sent in bounded, compressed chunks after login without delaying the join, and the client SHALL use it only if it arrives before its own computation of the same part finishes.

#### Scenario: Slow connection
- **WHEN** the connection is too slow for the data to arrive before the client finishes locally
- **THEN** the client uses its own result and ignores the late data

### Requirement: Go/no-go based on measurement
The data transfer part SHALL only be built if the spike shows it saves at least 3 s on a cold ATM10 join over a 50 Mbit/s connection; otherwise only the fingerprint announcement ships.

#### Scenario: Spike result below threshold
- **WHEN** the spike measures less than 3 s saving
- **THEN** the transfer tasks are dropped and the decision is recorded in this change's design
