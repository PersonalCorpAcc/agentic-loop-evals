# duration-parsing Specification

## Purpose
Defines how `parse` turns a duration string such as `5m` or `2H` into milliseconds, and how
`format` turns milliseconds back into the shortest exact duration string, so that profiles and
other callers share one unambiguous notation.
## Requirements
### Requirement: Parse accepts case-insensitive unit letters
The system SHALL parse a duration string made of one or more digits followed by a unit letter
in `s`, `m`, `h`, `d`, `w` (seconds, minutes, hours, days, weeks), in either lower case or upper
case, returning the equivalent number of milliseconds.

#### Scenario: Upper-case hours
- **WHEN** `parse` is called with `"2H"`
- **THEN** it returns `7_200_000`, the same value as `parse("2h")`

#### Scenario: Upper-case seconds
- **WHEN** `parse` is called with `"30S"`
- **THEN** it returns `30_000`, the same value as `parse("30s")`

#### Scenario: Lower-case unchanged
- **WHEN** `parse` is called with `"5m"`
- **THEN** it returns `300_000`, unchanged from before this change

### Requirement: Parse still refuses invalid input
The system SHALL return `null` for a duration string containing internal spaces, an unknown
unit letter, or a magnitude of zero, regardless of the case of any unit letter present.

#### Scenario: Refuses spaces
- **WHEN** `parse` is called with `"5 m"`
- **THEN** it returns `null`

#### Scenario: Refuses unknown unit regardless of case
- **WHEN** `parse` is called with `"1x"` or `"1X"`
- **THEN** it returns `null`

#### Scenario: Refuses zero
- **WHEN** `parse` is called with `"0m"` or `"0M"`
- **THEN** it returns `null`

### Requirement: Format always writes lower-case units
The system SHALL render a duration produced by `format` using a lower-case unit letter,
regardless of the case of any unit letter originally given to `parse`.

#### Scenario: Round-trips an upper-case input to lower case
- **WHEN** `format(parse("3D"))` is called
- **THEN** it returns `"3d"`

