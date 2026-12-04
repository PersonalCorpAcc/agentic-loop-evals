# duration-sum Specification

## Purpose
Lets callers combine several durations, each written the way `parse` accepts, into a single
total duration formatted the way `format` would produce it.
## Requirements
### Requirement: Sum parsed durations
The system SHALL provide `add(...values)` that parses each value with `parse`, sums the
resulting millisecond totals, and returns the sum formatted with `format`.

#### Scenario: Cross-unit sum
- **WHEN** `add("1h", "30m")` is called
- **THEN** it returns `"90m"`

#### Scenario: Same-unit sum promoted to a larger unit
- **WHEN** `add("1d", "1d")` is called
- **THEN** it returns `"2d"`

### Requirement: Reject invalid input
The system SHALL return `null` from `add` when any argument is not a duration string that
`parse` accepts, or when `add` is called with no arguments.

#### Scenario: Invalid value among the arguments
- **WHEN** `add("1h", "bogus")` is called
- **THEN** it returns `null`

#### Scenario: No arguments
- **WHEN** `add()` is called with no arguments
- **THEN** it returns `null`

