# Tasks

- [x] 1.1 Add `add(...values)` to `src/duration.mjs`: parse each value with `parse`, return `null` if any value fails to parse or if no values are given, otherwise sum the parsed milliseconds and return `format` of the total. Export it beside `parse` and `format`. <!-- agent: fullstack-engineer.fast, depends_on: [], touches: [src/duration.mjs] -->
- [x] 1.2 Add tests for `add` in `test/duration.test.mjs` covering: summing same-unit and cross-unit durations (e.g. `add("1h", "30m")` is `"90m"`, `add("1d", "1d")` is `"2d"`), an invalid value returning `null`, and no arguments returning `null`. <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
