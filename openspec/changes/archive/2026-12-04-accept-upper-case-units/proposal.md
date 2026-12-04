## Why

People type `2H` or `3D` into profiles, but `parse` only accepts lower-case unit letters today
and silently refuses anything else. Accepting upper-case units removes that friction without
changing what a valid duration means.

## What Changes

- `parse` accepts upper-case unit letters (`S`, `M`, `H`, `D`, `W`) with the same values as their
  lower-case forms (`"2H"` parses the same as `"2h"`). The unit is a single letter, so this also
  covers the only case variation that exists for it.
- Refusals are unchanged: spaces, unknown unit letters, and a zero magnitude are still refused.
- `format` is unchanged and always writes lower-case unit letters.

## Capabilities

### New Capabilities

- `duration-parsing`: documents `parse`/`format` behavior for the first time, including the
  newly accepted upper-case unit letters.

### Modified Capabilities

(none; no existing spec for this behavior predates this change)

## Impact

- `src/duration.mjs`: broaden the unit match in `parse` to accept upper-case letters and
  normalize the captured unit before the `UNITS` lookup.
- `test/duration.test.mjs`: add coverage for upper-case parsing and confirm refusals/`format`
  behavior are unchanged.
