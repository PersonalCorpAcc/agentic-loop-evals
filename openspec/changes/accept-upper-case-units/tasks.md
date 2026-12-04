## 1. Implementation

- [x] 1.1 Broaden `parse`'s regex in `src/duration.mjs` to accept upper-case unit letters and normalize the captured unit to lower case before the `UNITS` lookup <!-- agent: fullstack-engineer.fast, depends_on: [], touches: [src/duration.mjs] -->

## 2. Tests

- [x] 2.1 Add test coverage in `test/duration.test.mjs` for upper-case and zero/space/unknown-unit refusal cases, and a round-trip check that `format` still always writes lower case <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
