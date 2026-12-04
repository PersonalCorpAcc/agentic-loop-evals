## 1. Export the frozen unit table

- [ ] 1.1 Export `UNITS` from `src/duration.mjs`, frozen with `Object.freeze` <!-- agent: fullstack-engineer.fast, depends_on: [], touches: [src/duration.mjs] -->
- [ ] 1.2 Add a test asserting `UNITS` is frozen and `UNITS.h` is `3_600_000` <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
