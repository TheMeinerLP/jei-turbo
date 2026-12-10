# Spec Delta

## Purpose

Keeps the fork's own code small, isolated and simple enough to review, test and merge with upstream JEI, with rules the build enforces instead of conventions people have to remember.

## ADDED Requirements

### Requirement: Fork code lives behind seams
New fork logic SHALL live in its own classes inside internal packages; edits to upstream classes SHALL be limited to calling into those classes, so that an upstream merge conflicts only at call sites.

#### Scenario: Upstream merge
- **WHEN** a new upstream 1.21.1 release is merged into the fork
- **THEN** conflicts occur only in call-site lines of upstream classes, not in fork logic

### Requirement: Dependency direction is enforced
Fork code SHALL respect the module direction Common → Library → Gui → loader modules, and no fork class SHALL depend on a loader module from a shared module. The build SHALL fail on a violation.

#### Scenario: Wrong-direction import
- **WHEN** a fork class in Common imports a class from Gui or NeoForge
- **THEN** the architecture test fails and names both classes

### Requirement: Single responsibility per fork class
Each fork class SHALL have one reason to change, expressed in its name and its one-sentence class comment; scheduling, indexing, caching, telemetry and plugin acceleration SHALL NOT be mixed in one class.

#### Scenario: Review checklist
- **WHEN** a pull request adds a fork class
- **THEN** the review checklist records its single responsibility and the reviewer rejects classes that mix the listed concerns

### Requirement: Depend on abstractions at seams
Components that other fork code or tests replace (scheduler, clock, executor, cache store, telemetry sink) SHALL be consumed through interfaces and passed in by construction, never reached through static mutable state.

#### Scenario: Static mutable state
- **WHEN** a fork class declares a non-final static field or a static mutable collection
- **THEN** the architecture test fails

#### Scenario: Time source
- **WHEN** fork code needs the current time
- **THEN** it obtains it from an injected clock, and the architecture test fails on direct calls to `System.currentTimeMillis`, `System.nanoTime` or `Instant.now` outside the clock implementation

### Requirement: Keep it simple
Fork code SHALL use the simplest structure that meets the measured budget: no speculative abstraction, no configuration option without a stated user need, and any optimization that does not show a measured gain SHALL be removed.

#### Scenario: Optimization without gain
- **WHEN** an optimization's before/after numbers show less than 5% gain on its target phase
- **THEN** it is reverted rather than kept for possible future use

#### Scenario: Size limits
- **WHEN** a fork class exceeds 400 lines or a fork method exceeds 60 lines
- **THEN** the architecture check fails unless the class carries a reviewed exemption with a reason

### Requirement: Concurrency only through the scheduler
Fork code SHALL create threads, executors and futures only through the shared scheduler from `add-load-scheduler`, so that thread usage stays visible, bounded and testable.

#### Scenario: Ad-hoc thread
- **WHEN** fork code calls `new Thread`, `Executors.new*` or `CompletableFuture.*Async` without an explicit scheduler executor
- **THEN** the architecture test fails

### Requirement: Tests follow F.I.R.S.T.
Fork tests SHALL be fast, independent, repeatable and self-validating: no sleeps, no wall-clock reads, no shared mutable static state, no order dependence, and every test SHALL assert.

#### Scenario: Sleeping test
- **WHEN** a fork test calls `Thread.sleep` or waits on wall-clock time
- **THEN** the architecture test fails
