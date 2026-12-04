# duration-formatting Specification

## Purpose
Defines how `format` turns a number of milliseconds into the shortest exact duration string,
including the special case of zero, so that profiles and other callers share one unambiguous
notation.
## Requirements
### Requirement: Format returns "0s" for zero
The system SHALL return `"0s"` when `format` is called with `0`, without throwing.

#### Scenario: Zero milliseconds
- **WHEN** `format` is called with `0`
- **THEN** it returns `"0s"`

### Requirement: Format still refuses invalid input
The system SHALL throw when `format` is called with a value that is not an integer, or with a
negative integer.

#### Scenario: Refuses negative numbers
- **WHEN** `format` is called with `-1`
- **THEN** it throws

#### Scenario: Refuses fractions
- **WHEN** `format` is called with `1.5`
- **THEN** it throws

#### Scenario: Refuses non-numbers
- **WHEN** `format` is called with a value that is not a number, such as `"5"` or `null`
- **THEN** it throws

### Requirement: Parse still refuses zero
The system SHALL continue to return `null` when `parse` is called with `"0s"`, unchanged by
`format`'s new zero handling.

#### Scenario: Parse refuses zero
- **WHEN** `parse` is called with `"0s"`
- **THEN** it returns `null`

