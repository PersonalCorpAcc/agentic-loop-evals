## 1. Implementation

- [x] 1.1 Add `add(...values)` to `src/duration.mjs`: parse each value, sum the milliseconds, and format the total; return `null` when any value fails to parse or no values are given. Export it alongside `parse` and `format`. <!-- agent: fullstack-engineer.build, depends_on: [], touches: [src/duration.mjs] -->

## 2. Tests

- [x] 2.1 Add tests in `test/duration.test.mjs` covering: cross-unit sum (`add("1h", "30m")` -> `"90m"`), same-unit sum promoted to a larger unit (`add("1d", "1d")` -> `"2d"`), an invalid value among the arguments returning `null`, and no arguments returning `null`. <!-- agent: fullstack-engineer.build, depends_on: [1.1], touches: [test/duration.test.mjs] -->
