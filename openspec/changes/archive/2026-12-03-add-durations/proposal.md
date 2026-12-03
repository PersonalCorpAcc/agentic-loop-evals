# Add a helper that sums durations

## Why

`src/duration.mjs` exports `parse` and `format` for working with single durations
(`"1h"`, `"30m"`, etc.), but nothing adds several durations together. Issue #100
asks for an `add(...values)` helper so callers can combine durations without
re-deriving the parse/sum/format sequence themselves.

## What changes

- Add `add(...values)` to `src/duration.mjs`, exported alongside `parse` and `format`.
- `add` parses each argument with `parse`, sums the resulting milliseconds, and
  formats the total with `format`.
- `add` returns `null` when any value is not a duration `parse` accepts, or when
  called with no arguments.

## Impact

- Affected files: `src/duration.mjs`, `test/duration.test.mjs`.
- No breaking changes: `parse` and `format` are untouched.
