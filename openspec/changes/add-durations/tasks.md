## 1. Implementation

- [ ] 1.1 Add `add(...values)` to `src/duration.mjs`, exported beside `parse` and `format`: parse each value with `parse`, return `null` if any value fails to parse or if no values are given, otherwise sum the parsed milliseconds and return `format` of the sum
- [ ] 1.2 Add test coverage in `test/duration.test.mjs` for `add("1h", "30m")` returning `"90m"`, `add("1d", "1d")` returning `"2d"`, `add("1x")` returning `null`, and `add()` returning `null`
