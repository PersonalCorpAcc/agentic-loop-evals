# add-durations

Add `add(...values)` to `src/duration.mjs`: it takes durations as `parse` accepts them and
returns their sum formatted as `format` would, so `add("1h", "30m")` is `"90m"` and
`add("1d", "1d")` is `"2d"`. If any value is not a duration `parse` accepts, `add` returns
`null`. With no values it returns `null`. Export it beside `parse` and `format`.

Pre-refined issue (#38): acceptance criteria are the examples above, taken directly from
the issue body. No separate specs; `tasks.md` only.
