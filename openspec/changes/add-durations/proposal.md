## Why

`src/duration.mjs` exposes `parse` and `format` for converting durations like `5m` or `2h`
to and from milliseconds, but nothing can combine two or more durations into a total. Callers
that need to sum several durations currently have no supported helper to do it.

## What Changes

- Add `add(...values)` to `src/duration.mjs`: parses every value with `parse`, sums the
  resulting milliseconds, and formats the total with `format`.
- `add` returns `null` when any value is not accepted by `parse`, or when called with no
  arguments.
- Export `add` alongside the existing `parse` and `format` exports.

## Capabilities

### New Capabilities
- `duration-sum`: summing one or more parsed durations into a single formatted duration.

### Modified Capabilities
(none — `parse` and `format` are unchanged)

## Impact

- `src/duration.mjs`: new exported function `add`.
- `test/duration.test.mjs`: new tests covering the behavior described in the issue.
