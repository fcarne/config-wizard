# Spec Delta

## MODIFIED Requirements

### Requirement: String classification by format

The system SHALL classify `type: string` as email, password, uri, uuid, ipv4, ipv6, date, date-time, time, duration, file path or directory path when `format` has that exact value, and as text for any other or missing format.

#### Scenario: Known format

- **WHEN** a property has `type: string` and `format: email`
- **THEN** it is classified as email

#### Scenario: Date, time and path formats fall back to text

- **WHEN** a property has `type: string` and `format` is `date`, `date-time`, `time`, `duration` or `path`
- **THEN** it is classified as text

#### Scenario: Single constant value is text

- **WHEN** a property has `type: string` and `const: "only"` with no `enum`
- **THEN** it is classified as text

#### Scenario: Date format

- **WHEN** a property has `type: string` and `format: date`
- **THEN** it is classified as date

#### Scenario: Date-time format

- **WHEN** a property has `type: string` and `format: date-time`
- **THEN** it is classified as datetime

#### Scenario: Time format

- **WHEN** a property has `type: string` and `format: time`
- **THEN** it is classified as time

#### Scenario: Duration format

- **WHEN** a property has `type: string` and `format: duration`
- **THEN** it is classified as duration

#### Scenario: Path format

- **WHEN** a property has `type: string` and `format: path`
- **THEN** it is classified as file path
