## Why

`format(0)` throws "not a positive whole number of milliseconds". A soak of nothing is a real
value in a profile, so `format(0)` should return `"0s"` instead of throwing. Negative numbers,
fractions and anything that is not a number must still throw. `parse` is unchanged: it still
refuses `"0s"`.

## What Changes

- `format` accepts `0` as a special case and returns `"0s"`.
- `format` still throws for any value that is not an integer, and for any negative integer.
- `parse` is unchanged: `parse("0s")` still returns `null`.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `duration-formatting`: documents that `format(0)` now returns `"0s"` instead of throwing,
  while negative numbers, fractions and non-numbers still throw.

## Impact

- `src/duration.mjs`: add a zero special case to `format` ahead of the existing guard, and
  narrow the guard so it rejects negative and non-integer values without also rejecting zero.
- `test/duration.test.mjs`: add coverage for `format(0)` returning `"0s"`, for `format` still
  throwing on negative/fractional/non-numeric input, and confirm `parse("0s")` is unchanged.
