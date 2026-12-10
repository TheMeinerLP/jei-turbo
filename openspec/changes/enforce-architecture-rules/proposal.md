# Proposal

Ships as: `test(architecture): enforce maintainability rules for fork code`
Wave: 0 (runs alongside all others; rules apply to every later change) · Depends on: none

## Why

Twelve changes built in parallel by many contributors and agents will drift apart in style and structure unless the rules are checked by the build. The fork must also stay mergeable with upstream JEI releases, which only works if fork code stays small, isolated and simple. SOLID and KISS are the yardsticks; architecture tests and review checklists make them enforceable instead of aspirational.

## What Changes

- Add architecture tests (ArchUnit) that fail the build on rule violations in fork code.
- Define module and package boundaries for fork code and the allowed dependency direction.
- Add a review checklist for SOLID, KISS and F.I.R.S.T. used for every fork pull request.
- Audit the classes the performance changes touch (`IngredientFilter`, `ElementSearch`, `ListElementInfo`, `JeiStarter`, `RecipeManagerInternal`, `ItemStackListFactory`) and record, per class, which responsibilities a change may add and where a seam should go, without refactoring them up front.

## Capabilities

### New Capabilities

- `maintainability`: enforceable structure rules for fork code (boundaries, dependency direction, simplicity limits, test rules, upstream mergeability).

### Modified Capabilities

None.

## Impact

Build (test dependency on ArchUnit, test source set), contribution docs. No runtime behaviour change.
