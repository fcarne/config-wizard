# Proposal

## Why

An object's default does not reach its fields: `db: Db = Db(host="example.org")` shows `host` as `localhost` (the field's own default) instead of `example.org`. The same gap hides in discriminated unions: the right alternative is preselected but its fields show their own defaults, not the union default's values (`Age` shows `0`, not `7`). The object default should fill the fields that are shown, overriding a field default when the object supplies one.

## What Changes

- Apply an object's default to its fields when rendering an object property, so a nested model default (`Db(host="example.org")`) fills its fields and overrides each field's own default.
- Preserve sibling keys such as `default` on a `$ref` node during schema resolution, so a `$ref`-sourced object default reaches the backend.
- Pre-fill the fields of a union alternative selected by a default, so a discriminated-union default (`VariantB(age=7)`) fills `Type=B` and `Age=7`.
- Add a test per new spec scenario and extend the existing discriminated-default test.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `streamlit-backend`: the "Object fields" requirement now fills each field from the object default (overriding the field default), and the "Discriminated default" scenario additionally asserts that the preselected alternative's fields show the default's values.

## Impact

- Modified: `config_wizard/schema.py` (`resolve_refs` preserves `$ref` sibling keys such as `default`).
- Modified: `config_wizard/backends/streamlit.py` (`_render_object_properties` seeds each field's value from the object default; object default wins over a field default).
- Added: Streamlit backend tests in `tests/backends/test_streamlit.py` for object-default and union-default scenarios.
- Unchanged: schema-loading, input-kind mapping, collection rendering, form layout, the backend contract, date/time/duration/path widgets, required-field enforcement (known issue 8), export/validation/CLI, other backends.

## Out of Scope

- Applying object defaults when the object has no `$ref`/properties beyond what the backend already handles.
- Date, time, duration and path widgets (`fix-schema-edge-cases`).
- Required-field enforcement (known issue 8).
- Changing collection behavior (`fix-streamlit-collections`, already archived).
- Typer/Textual backends, CLI, exporter, validation step, session save/load.
