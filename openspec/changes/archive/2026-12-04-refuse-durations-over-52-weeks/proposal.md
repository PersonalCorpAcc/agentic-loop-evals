## Why

`parse()` in `src/duration.mjs` accepts any positive integer duration with a known unit
suffix, with no upper bound. A mistyped or runaway value (`53w`, `400d`) is read as valid
and can silently stand in for more than a year wherever a profile expects a bounded
duration.

## What Changes

- `parse()` in `src/duration.mjs` rejects (returns `null` for) any literal whose total
  length in milliseconds exceeds 52 weeks (364 days, `31449600000` ms), after the existing
  regular-expression guard still runs first.
- `parse("52w")` and `parse("364d")` (the limit itself) keep returning `31449600000`,
  unchanged from today.
- `test/duration.test.mjs` gains assertions pinning down the new boundary: `parse("53w")`
  and `parse("400d")` return `null`; `parse("52w")` and `parse("364d")` both still return
  `31449600000`.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

(none — this is a pure implementation-level validation tightening inside the existing
`parse()` function; no spec-level capability exists for this repo's duration module)

## Impact

- `src/duration.mjs`: `parse()` gains a bound check after the existing regex match.
- `test/duration.test.mjs`: new assertions for the 52-week boundary.
- `format()` is unaffected; nothing in the codebase calls `format()` with a value `parse()`
  would now refuse.
