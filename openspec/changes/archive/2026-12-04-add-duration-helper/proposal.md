## Why

`src/duration.mjs` exports `parse` and `format` for working with a single duration string
(`"1h"`, `"30m"`, etc.), but there is no supported way to total several durations together.
Issue #42 asks for an `add(...values)` helper so callers can sum durations without
re-implementing the parse/sum/format sequence themselves.

## What Changes

- Add `add(...values)` to `src/duration.mjs`: it parses each argument the way `parse` would,
  sums the resulting milliseconds, and returns the total formatted the way `format` would.
- `add` returns `null` when any argument is not a duration `parse` accepts, or when called
  with no arguments at all.
- Export `add` alongside the existing `parse` and `format` exports.

## Capabilities

### New Capabilities
- `duration-sum`: summing one or more parsed durations into a single formatted duration.

### Modified Capabilities
(none)

## Impact

- `src/duration.mjs`: new exported function `add`.
- `test/duration.test.mjs`: new tests covering same-unit and cross-unit summation, invalid
  input, and the no-argument case.
