## 1. Implementation

- [ ] 1.1 Add a zero special case to `format` in `src/duration.mjs` that returns `"0s"`, and narrow the existing guard from `<= 0` to `< 0` so negative and non-integer values still throw <!-- agent: fullstack-engineer.fast, depends_on: [], touches: [src/duration.mjs] -->

## 2. Tests

- [ ] 2.1 Add test coverage in `test/duration.test.mjs` for `format(0)` returning `"0s"`, `format` still throwing on negative/fractional/non-numeric input, and `parse("0s")` still returning `null` <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
