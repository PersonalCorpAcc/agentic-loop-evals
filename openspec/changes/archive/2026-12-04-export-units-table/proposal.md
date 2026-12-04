## Why

Other modules want the unit sizes that `parse` and `format` use in `src/duration.mjs`, but the
`UNITS` table is a private, unfrozen `const`. There is no supported way to read those sizes from
outside the module.

## What Changes

- Export `UNITS` from `src/duration.mjs`, frozen with `Object.freeze` so consumers cannot mutate
  it.
- Add a test asserting `UNITS` is frozen and that `UNITS.h` is `3_600_000`.
- No behavior change to `parse` or `format`.

## Capabilities

No spec-level behavior changes. This is a pure refactor (exporting and freezing an existing
internal constant); `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- `src/duration.mjs`: `UNITS` becomes a named export and frozen.
- `test/duration.test.mjs`: new test covering the frozen export.
