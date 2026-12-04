## Context

See proposal.md - Why. `src/duration.mjs` already exports `parse` and `format`; `add` is a thin
composition of both.

## Goals / Non-Goals

**Goals:**
- Reuse `parse` and `format` exactly as they exist today; no changes to their behavior.

**Non-Goals:**
- Supporting negative totals, zero totals, or any duration string `parse` does not already
  accept.

## Decisions

- Implement `add` as: parse every argument, return `null` immediately if any parse fails or if
  there are no arguments, otherwise sum the millisecond values and pass the sum to `format`.
  Alternative considered: validating arguments with a separate regex instead of reusing `parse`
  - rejected, since it would duplicate parsing logic that already exists and risk drifting from
  `parse`'s accepted syntax.

## Risks / Trade-offs

- `format` throws on a non-positive-integer input, but since `parse` only ever returns a
  positive integer, and the sum of positive integers is a positive integer, `add` cannot pass an
  invalid value to `format` once parsing succeeds for every argument.
