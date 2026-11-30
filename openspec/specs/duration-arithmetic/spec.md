# duration-arithmetic Specification

## Purpose
Lets callers total several durations expressed the way `parse` accepts them into a single
formatted duration, without re-implementing parse/format composition themselves.
## Requirements
### Requirement: Sum durations into a formatted total
The system SHALL provide `add(...values)` that parses each value the way `parse` accepts it,
sums the resulting milliseconds, and returns the total formatted the way `format` would.

#### Scenario: Summing two compatible durations
- **WHEN** `add("1h", "30m")` is called
- **THEN** it returns `"90m"`

#### Scenario: Summing promotes to a larger unit when it divides exactly
- **WHEN** `add("1d", "1d")` is called
- **THEN** it returns `"2d"`

### Requirement: Reject any value `parse` does not accept
The system SHALL return `null` from `add` when any supplied value is not a duration that `parse`
accepts.

#### Scenario: One invalid value among valid ones
- **WHEN** `add("1h", "bogus")` is called
- **THEN** it returns `null`

### Requirement: Reject a call with no values
The system SHALL return `null` from `add` when it is called with no arguments.

#### Scenario: No arguments supplied
- **WHEN** `add()` is called
- **THEN** it returns `null`

