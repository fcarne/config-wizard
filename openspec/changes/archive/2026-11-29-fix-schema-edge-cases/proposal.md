# Proposal

## Why

Three schema edge cases produce wrong or unusable input kinds: string `format` values `date`, `date-time`, `time`, `duration` and `path` all fall back to text so Streamlit's date/time/datetime/path widgets are never reached; a single-value `Literal` (emitted as `const`) classifies as text so discriminator fields render as editable text instead of being fixed; and a schema document without `$defs` cannot be resolved even when it contains no `$ref`, so it cannot be handed to a backend.

## What Changes

- Classify string `format` values `date`, `date-time`, `time`, `duration` and `path` to their dedicated input kinds (date, datetime, time, duration, file path / directory path) instead of text.
- Treat a single constant value (`const`, emitted for a single-value `Literal`) as fixed rather than text, so discriminator fields are not editable text inputs.
- Allow resolving a schema document that has no `$defs` and no `$ref` instead of always requiring a reference map, while keeping failure for unknown, missing and circular references.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `input-type-mapping`: string classification by format gains date/datetime/time/duration/path kinds; single constant value classifies as fixed instead of text.
- `schema-resolution`: resolution no longer fails for a `$defs`-less document that contains no `$ref`; failure is kept for unknown, missing and circular references.

## Impact

- Modified: `config_wizard/mapper.py` (`property_to_input_type` string and const handling).
- Modified: `config_wizard/schema.py` (`resolve_refs` reference-map requirement).
- Added: mapper unit tests for the new formats and const; schema-resolution tests for `$defs`-less documents.
- Unchanged: Streamlit widget rendering (date/time/datetime widgets already exist and are reached once classified), collection handling, form layout, other backends.

## Out of Scope

- DURATION widget in Streamlit (pre-existing `TODO` in `_render_datetime_input`; classification alone does not add a dedicated widget).
- Disambiguating `path` into file vs. directory path (no signal in the schema alone; both map to a path-capable input).
- Required-field enforcement (known issue 8), object defaults (`fix-streamlit-object-defaults`, already archived), collection handling (`fix-streamlit-collections`, already archived).
