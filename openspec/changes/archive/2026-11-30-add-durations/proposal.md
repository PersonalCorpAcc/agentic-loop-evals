## Why

`src/duration.mjs` can parse a single duration string and format milliseconds back into one, but
callers who need to total several durations (for example, summing stage soak times) have no
supported way to do that without re-implementing `parse`/`format` composition themselves.

## What Changes

- Add `add(...values)` to `src/duration.mjs`: it parses each argument the way `parse` would,
  sums the resulting milliseconds, and formats the total the way `format` would.
- `add` returns `null` when any argument is not a duration `parse` accepts, or when called with
  no arguments at all.
- Export `add` alongside the existing `parse` and `format` exports.

## Capabilities

### New Capabilities
- `duration-arithmetic`: summing one or more parsed durations into a single formatted duration.

### Modified Capabilities
(none)

## Impact

- `src/duration.mjs`: new exported function `add`.
- `test/duration.test.mjs`: new tests covering summation, unit promotion, invalid input, and the
  empty-argument case.
