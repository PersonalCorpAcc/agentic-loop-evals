## Why

`src/duration.mjs` can parse a single duration string and format a millisecond value back into
one, but nothing sums several durations together. Issue #56 asks for a small `add` helper that
rounds out the module with that capability.

## What Changes

- Add `add(...values)` to `src/duration.mjs`, exported alongside `parse` and `format`.
- `add` parses each argument with `parse`, sums the resulting millisecond values, and formats
  the total with `format`.
- `add` returns `null` when any argument is not a duration `parse` accepts, or when no
  arguments are given at all.

## Capabilities

### New Capabilities
- `duration-sum`: summing multiple parsed durations into one formatted duration, with `null`
  returned for invalid or empty input.

### Modified Capabilities
(none)

## Impact

- `src/duration.mjs`: new exported function `add`.
- `test/duration.test.mjs`: new tests covering the examples from the issue.
