## 1. Implementation

- [ ] 1.1 Add the `ms` unit to `UNITS` in `src/duration.mjs` so `parse` accepts strings like `250ms`. <!-- agent: fullstack-engineer.build, depends_on: [], touches: [src/duration.mjs] -->
- [ ] 1.2 Update `format` to emit `ms` when the value is not a whole number of seconds, instead of throwing. <!-- agent: fullstack-engineer.build, depends_on: [1.1], touches: [src/duration.mjs] -->
- [ ] 1.3 Keep `format` formatting whole-second values in the largest exact unit, unchanged. <!-- agent: fullstack-engineer.build, depends_on: [1.2], touches: [src/duration.mjs] -->

## 2. Tests

- [ ] 2.1 Add a test asserting `parse("250ms")` returns `250`. <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
- [ ] 2.2 Add a test asserting `format(1500)` returns `"1500ms"` and `format(1000)` returns `"1s"`. <!-- agent: fullstack-engineer.fast, depends_on: [1.2,1.3], touches: [test/duration.test.mjs] -->
- [ ] 2.3 Extend the round-trip test to include an `ms` value. <!-- agent: fullstack-engineer.fast, depends_on: [1.2,1.3], touches: [test/duration.test.mjs] -->
