# Design

## Context

Extracted from the overall JEI performance design; code references are relative to the repo root.

## Decisions

### D6 Search execution
The search field's responder only records the text and a sequence number. The query runs
on the worker lane after a short debounce (default 30 ms, 0 for the first keystroke),
and the result is published if its sequence number is still the latest. Completion
strings are computed incrementally instead of by full scans per revision.
