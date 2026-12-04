# Add millisecond (ms) duration support

Refs #21

## Why

`src/duration.mjs` supports `s`, `m`, `h`, `d`, `w` duration literals through `parse()` and
`format()`, but has no way to express sub-second durations. Millisecond-precision values
(for example `250ms`) cannot be written or read back, even though the module is meant to
cover every duration literal the loop's own soak values use.

## What changes

- Extend the `UNITS` table in `src/duration.mjs` with an `ms` entry (`1` millisecond per unit).
- Extend `parse()`'s regular expression so the two-character `ms` unit is matched as its own
  token, ahead of the existing single-character unit class, without changing the existing
  `[1-9]` leading-digit rule.
- `format()` already iterates `UNITS` from the largest unit down and returns the first exact
  match; adding `ms` as the smallest entry means whole-second values keep formatting in their
  existing largest unit, and only genuine sub-second values fall through to `ms`.
- Extend `test/duration.test.mjs` to cover parsing `ms` values, formatting sub-second and
  whole-second values, refusing `0ms`, and round-tripping canonical `ms` values like `250ms`.

## Impact

- Affected code: `src/duration.mjs`, `test/duration.test.mjs`.
- No public API shape changes beyond the additive `ms` unit; existing `parse()`/`format()`
  behavior for `s`/`m`/`h`/`d`/`w` is unchanged.
