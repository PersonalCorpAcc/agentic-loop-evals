# Add duration sum helper

## Why

Several chains of stages need to total a set of durations written the way `parse` accepts them
(e.g. `"1h"`, `"30m"`) into one formatted duration, without each caller re-implementing the
parse/sum/format composition.

## What changes

Add `add(...values)` to `src/duration.mjs`, exported beside `parse` and `format`:

- Parses each value the way `parse` does, sums the resulting milliseconds, and returns the total
  formatted the way `format` would (`add("1h", "30m")` → `"90m"`, `add("1d", "1d")` → `"2d"`).
- Returns `null` if any value is not a duration `parse` accepts.
- Returns `null` when called with no values.

## Impact

- Affected files: `src/duration.mjs`, `test/duration.test.mjs`
- No breaking changes to existing `parse`/`format` exports.
