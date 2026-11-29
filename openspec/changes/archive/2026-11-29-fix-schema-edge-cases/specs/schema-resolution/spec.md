# Spec Delta

## MODIFIED Requirements

### Requirement: Fail without a reference map

The system SHALL fail with a value error only when resolution requires a reference map that is not available (a `$ref` is present); a schema with no `$ref` resolves successfully even when no reference map is available.

#### Scenario: No map available

- **WHEN** a schema loaded from a document without `$defs` is resolved with no map supplied
- **THEN** resolution fails with a value error stating that no reference map was provided

#### Scenario: Ref-less schema without map resolves

- **WHEN** a schema loaded from a document without `$defs` and containing no `$ref` is resolved with no map supplied
- **THEN** resolution succeeds and returns the schema unchanged

#### Scenario: Ref present without map fails

- **WHEN** a schema containing a `$ref` is resolved with no reference map supplied
- **THEN** resolution fails with a value error stating that no reference map was provided
