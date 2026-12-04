# Add a helper that sums durations

## Why

`src/duration.mjs` can parse a single duration string and format milliseconds back into one,
but there is no way to add several durations together and get a formatted result. Issue #40
asks for an `add(...values)` helper that sums durations the way `parse` accepts them and
returns the sum formatted the way `format` would.

## What changes

- Add `export function add(...values)` to `src/duration.mjs`.
  - Parses each value with `parse`.
  - If any value fails to parse (including when called with no values), returns `null`.
  - Otherwise sums the parsed milliseconds and returns `format` of the sum.
- Add tests in `test/duration.test.mjs` covering summation, unit promotion, an invalid value,
  and the no-arguments case.

## Impact

- Affected files: `src/duration.mjs`, `test/duration.test.mjs`.
- No existing exports or behavior change; `add` is a new additive export.
