# Tasks

- [x] 1.1 Add `add(...values)` to `src/duration.mjs`: parse each value, sum the milliseconds, format the total; return `null` on any invalid value or no arguments <!-- agent: fullstack-engineer.build, depends_on: [], touches: [src/duration.mjs] -->
- [x] 1.2 Add tests in `test/duration.test.mjs` covering `add("1h","30m")→"90m"`, `add("1d","1d")→"2d"`, an invalid-value case returning `null`, and a no-arguments case returning `null` <!-- agent: fullstack-engineer.build, depends_on: [1.1], touches: [test/duration.test.mjs] -->
