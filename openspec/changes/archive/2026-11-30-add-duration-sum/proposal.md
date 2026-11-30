# Add duration sum helper

Refs #44

## Why

`src/duration.mjs` exports `parse` and `format` but has no way to combine several durations
into one. Issue #44 asks for an `add(...values)` helper that sums durations and formats the
result the same way `format` does.

## What changes

- Add `add(...values)` to `src/duration.mjs`, exported beside `parse` and `format`.
- `add` parses every argument with `parse`, sums the resulting millisecond values, and
  formats the total with `format`.
- `add` returns `null` when any argument is not a duration `parse` accepts, or when called
  with no arguments.

## Acceptance criteria

- `add("1h", "30m")` returns `"90m"`.
- `add("1d", "1d")` returns `"2d"`.
- `add("1x")` returns `null` (invalid duration).
- `add()` returns `null` (no arguments).
- `add` is exported from `src/duration.mjs` beside `parse` and `format`.
