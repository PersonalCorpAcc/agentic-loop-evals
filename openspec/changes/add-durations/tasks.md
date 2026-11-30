## 1. Implementation

<!-- agent: fullstack-engineer tier: 1 depends_on: [] touches: [src/duration.mjs] -->
- [x] 1.1 Add `add(...values)` to `src/duration.mjs`: parse each value with `parse`, return `null`
      if any value fails to parse or if no values are given, otherwise sum the parsed milliseconds
      and return the result formatted with `format`. Export `add` alongside `parse` and `format`.

## 2. Tests

<!-- agent: fullstack-engineer tier: 1 depends_on: [1.1] touches: [test/duration.test.mjs] -->
- [x] 2.1 Add tests in `test/duration.test.mjs` covering: summing two durations of different units
      (`add("1h", "30m")` -> `"90m"`), summing into a promoted unit (`add("1d", "1d")` -> `"2d"`),
      an invalid value among valid ones returning `null`, and no arguments returning `null`.
