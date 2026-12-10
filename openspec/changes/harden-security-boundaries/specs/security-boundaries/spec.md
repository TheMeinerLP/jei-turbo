# Spec Delta

## Purpose

Ensures that cached files, data from servers, mixins and released jars cannot be used to crash the client, exhaust its resources or run foreign code.

## ADDED Requirements

### Requirement: Cache files are untrusted input
The cache reader SHALL validate format version, declared sizes and checksum before use, SHALL enforce maximum sizes for the file, each record and each string, and SHALL NOT use Java serialization or class names from the file.

#### Scenario: Oversized declared length
- **WHEN** a cache record declares a string length larger than the configured limit or larger than the remaining file
- **THEN** the reader rejects the file, logs one warning and the data is rebuilt

#### Scenario: Crafted file
- **WHEN** a cache file contains arbitrary bytes crafted by a fuzzer
- **THEN** the reader never throws past its boundary, never allocates more than the configured limit and never loads a class

### Requirement: Network payloads are bounded
Any JEI payload received from a server SHALL be limited in compressed size, decompressed size, decompression ratio, entry count and message rate; on any violation the client SHALL discard the payload, log once and fall back to local computation.

#### Scenario: Decompression bomb
- **WHEN** a server sends a payload whose decompressed size would exceed the limit
- **THEN** decompression stops at the limit, the payload is discarded and the client computes its data locally

#### Scenario: Payload flood
- **WHEN** a server sends index payloads faster than the allowed rate
- **THEN** excess payloads are dropped and the client stays responsive

### Requirement: Server data cannot override client truth
Data received from a server SHALL only be used where the client cannot compute it more trustworthily, SHALL never be executed or used to select classes, and SHALL be checked against the client's own registries before use.

#### Scenario: Unknown ingredient id
- **WHEN** a server payload references an ingredient id that is not in the client's registries
- **THEN** that entry is ignored and counted in the telemetry report

### Requirement: Mixin scope is allow-listed
The fork SHALL apply mixins only to targets listed in its reviewed allow-list with a version range; adding a target SHALL require a review entry stating why and what the mixin changes.

#### Scenario: Unlisted mixin target
- **WHEN** a mixin targets a class that is not on the allow-list
- **THEN** the build fails

### Requirement: Release integrity
Release jars SHALL be built reproducibly from a tagged commit with Gradle dependency verification enabled, and each release SHALL publish SHA-256 checksums.

#### Scenario: Tampered dependency
- **WHEN** a dependency's checksum does not match the verification metadata
- **THEN** the build fails

#### Scenario: Reproducible build
- **WHEN** the same tag is built twice on different machines
- **THEN** both jars have the same SHA-256
