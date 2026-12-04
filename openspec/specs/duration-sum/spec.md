# duration-sum Specification

## Purpose
Lets callers combine several parsed duration strings into a single total, formatted the same
way a single duration would be, so chained durations do not need manual millisecond math.
## Requirements
### Requirement: Sum valid durations
The system SHALL provide `add(...values)` that parses each value with `parse`, sums the
resulting millisecond totals, and returns the sum formatted with `format`.

#### Scenario: Summing durations in different units
- **WHEN** `add("1h", "30m")` is called
- **THEN** the result is `"90m"`

#### Scenario: Sum promotes to a larger unit
- **WHEN** `add("1d", "1d")` is called
- **THEN** the result is `"2d"`

### Requirement: Reject invalid or empty input
The system SHALL return `null` from `add` when any argument is not a duration `parse` accepts,
or when `add` is called with no arguments.

#### Scenario: One invalid value
- **WHEN** `add("1x")` is called
- **THEN** the result is `null`

#### Scenario: No arguments
- **WHEN** `add()` is called
- **THEN** the result is `null`

