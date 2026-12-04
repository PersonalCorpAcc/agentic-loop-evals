# Tasks

- [x] 1.1 Add `add(...values)` to `src/duration.mjs`: parse each value with `parse`, return `null` if any value fails to parse or no values are given, otherwise return `format` of the summed milliseconds <!-- agent: fullstack-engineer.build, depends_on: [], touches: [src/duration.mjs] -->
- [x] 1.2 Add tests in `test/duration.test.mjs` for `add`: summation (`add("1h","30m")` -> `"90m"`), unit promotion (`add("1d","1d")` -> `"2d"`), an invalid value -> `null`, and no arguments -> `null` <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
