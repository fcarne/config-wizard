# Proposal

## Why

`render_wizard` always wraps the rendered schema in a Streamlit form, but sequence, dict and additional-properties fields use `st.button`, which Streamlit forbids inside a form. Any such schema therefore fails with `st.button() can't be used in an st.form()` instead of presenting a working wizard.

## What Changes

- Render a schema whose fields include a sequence, dict or additional-properties field without a form, so the collection controls can rerun the page and keep their state.
- Keep the existing form layout for schemas with only scalar fields.
- Add a regular `Save` button to the formless wizard that submits the current values, applies the caller's submit function and returns its result.
- Apply `clear_on_submit` in formless mode by clearing the wizard's own stored values and widget state after a successful submit; when disabled, values remain.
- Treat a collection as present when it is reachable through a nested object or any union alternative, so the layout is stable while the user changes the selection.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `streamlit-backend`: the form layout requirement is narrowed to scalar-only schemas, and formless submission gains the `Save` action, submission result and clearing behavior that collection schemas need.

## Impact

- Modified: `config_wizard/backends/streamlit.py` (`render_wizard` and the state-clearing path).
- Added: Streamlit backend tests for formless submission with each collection kind, nested collections, additional properties, clearing and multiple collection rows.
- Unchanged: the backend contract, schema resolution, input-kind mapping and collection rendering behavior.

## Out of Scope

- Applying object defaults to nested fields, which is a separate roadmap item (`fix-streamlit-object-defaults`).
- Date, time, duration and path widgets, which are a separate roadmap item (`fix-schema-edge-cases`).
- Required-field enforcement, which is a separate roadmap item (known issue 8).
- Changing the collection controls to be form-compatible; the existing `Add Item`, `Remove` and `Clear Items` interactions stay as they are.
