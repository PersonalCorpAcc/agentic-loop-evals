## 1. Implementation

- [ ] 1.1 Add `add(...values)` to `src/duration.mjs`, exported alongside `parse` and `format`; parse every argument, return `null` if any parse fails or no arguments are given, otherwise sum and format the total <!-- agent: fullstack-engineer.build, depends_on: [], touches: [src/duration.mjs] -->

## 2. Tests

- [ ] 2.1 Add tests in `test/duration.test.mjs` covering `add("1h", "30m")` → `"90m"`, `add("1d", "1d")` → `"2d"`, an invalid value returning `null`, and no arguments returning `null` <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
