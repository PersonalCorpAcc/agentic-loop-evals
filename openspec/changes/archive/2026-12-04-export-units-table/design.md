## Context

See proposal.md for motivation. `UNITS` in `src/duration.mjs` is currently a module-private
`const`; `parse` and `format` are its only consumers.

## Goals / Non-Goals

**Goals:**
- Expose `UNITS` as a named export, frozen so callers cannot mutate it.

**Non-Goals:**
- No change to `parse`/`format` behavior or signatures.
- No new capability or spec-level behavior.

## Decisions

- Freeze with `Object.freeze(UNITS)` at declaration and `export` the same binding `parse` and
  `format` already use, rather than exporting a copy. One table, one source of truth, and
  `Object.freeze` is shallow but sufficient since every value is a primitive number.

## Risks / Trade-offs

- [Freezing a table also read internally] → `Object.freeze` only prevents mutation, not reads;
  `parse`/`format` continue to read `UNITS[unit]` exactly as before.
