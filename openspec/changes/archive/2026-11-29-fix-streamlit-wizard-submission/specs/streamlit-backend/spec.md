# Spec Delta

## MODIFIED Requirements

### Requirement: Formless rendering

The Streamlit wizard SHALL render a schema directly into the page without a form when its fields include a sequence, dict or additional-properties field, including through a nested object or any union alternative. Rendering the schema without the submit action SHALL return the current values on every rerun.

#### Scenario: Live values
- **WHEN** the schema is rendered without a form and the user changes a field
- **THEN** the next rerun returns the updated value

#### Scenario: Every collection kind
- **WHEN** a schema has list, set, tuple, dict and additional-properties fields and the wizard is rendered
- **THEN** the page renders without a form and no form restriction error occurs

#### Scenario: Nested collection
- **WHEN** a nested object property contains a list field and the wizard is rendered
- **THEN** the page renders without a form

#### Scenario: Collection in a union alternative
- **WHEN** a union has a scalar alternative and an alternative containing a list, and the wizard is rendered with the scalar alternative selected
- **THEN** the page renders without a form, so selecting the list alternative cannot fail

## ADDED Requirements

### Requirement: Formless submission

In formless mode, the Streamlit wizard SHALL show a submit button labelled `Save` by default, SHALL return nothing until it is pressed, and on press SHALL pass the current values and any extra caller arguments to the submit function and return its result. Without a submit function it SHALL return the current values.

#### Scenario: Not yet saved
- **WHEN** a formless wizard is displayed and the user has not pressed `Save`
- **THEN** the wizard returns nothing

#### Scenario: Saved with a submit function
- **WHEN** the user presses `Save` and the caller supplied a submit function that returns a path
- **THEN** the wizard returns that path

#### Scenario: Extra arguments
- **WHEN** the user presses `Save` and the caller supplied extra arguments with the submit function
- **THEN** the submit function receives the current values and those arguments

#### Scenario: Saved without a submit function
- **WHEN** the user presses `Save` without a submit function
- **THEN** the wizard returns the current values as a mapping

### Requirement: Formless clearing

When clearing on submit is enabled, the Streamlit wizard SHALL clear its stored values and widget state after a formless submission returns, so the next run shows the schema defaults; when it is disabled, the submitted values SHALL remain.

#### Scenario: Clearing enabled
- **WHEN** a formless wizard with a default value is saved with clearing on submit enabled and the page reruns
- **THEN** the field shows the schema default again

#### Scenario: Clearing disabled
- **WHEN** a formless wizard is saved with clearing on submit disabled and the page reruns
- **THEN** the field keeps the value the user entered
