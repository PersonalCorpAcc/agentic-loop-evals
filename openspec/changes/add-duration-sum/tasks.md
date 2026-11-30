# Tasks

- [ ] 1.1 Implement and export `add(...values)` in `src/duration.mjs`: sum the parsed
      milliseconds of every argument and return `format` of the total; return `null` if any
      argument fails `parse` or if no arguments are given. <!-- agent: fullstack-engineer.build, depends_on: [], touches: ["src/duration.mjs"] -->
- [ ] 1.2 Add tests in `test/duration.test.mjs` covering: summing mixed units
      (`add("1h", "30m")` -> `"90m"`), summing same units (`add("1d", "1d")` -> `"2d"`), an
      invalid value returning `null`, and no arguments returning `null`. <!-- agent: fullstack-engineer.build, depends_on: [1.1], touches: ["test/duration.test.mjs"] -->
