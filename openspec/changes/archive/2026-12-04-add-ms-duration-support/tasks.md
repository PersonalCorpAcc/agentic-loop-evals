# Tasks

- [x] 1.1 Add `ms` to the `UNITS` table and extend `parse()`'s regex so `ms` is matched as its own token ahead of the single-character unit class, in `src/duration.mjs` <!-- agent: fullstack-engineer.fast, depends_on: [], touches: [src/duration.mjs] -->
- [x] 1.2 Extend `test/duration.test.mjs` with cases for parsing `ms` values, formatting sub-second and whole-second values, refusing `0ms`, and round-tripping canonical `ms` values like `250ms` <!-- agent: fullstack-engineer.fast, depends_on: [1.1], touches: [test/duration.test.mjs] -->
