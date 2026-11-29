# Design

## Context

See `proposal.md` for motivation. The current wizard always enters `st.form` before rendering the schema, while collection rows render regular Streamlit buttons for `Add Item`, `Remove` and `Clear Items`. Streamlit rejects a regular button inside a form, so any schema that reaches those controls fails before the user can submit.

The existing `streamlit-backend` requirements already separate scalar form rendering from formless collection rendering. This change makes `render_wizard` follow that split.

Evidence for known issue 3, from the archived `baseline-existing-capabilities` design:

| Finding | Evidence |
|---|---|
| `render_wizard` wraps fields in a form, but collections use `st.button` | `StreamlitAPIException: st.button() can't be used in an st.form()` for a `dict[str, int]` field |

The current code shows the same split: the form is entered unconditionally, while sequence, dict and additional-properties rendering uses regular buttons.

## Goals / Non-Goals

**Goals:**

- Render every schema that can reach a collection control without a form.
- Keep the existing form behavior, including its submit and clear semantics, for scalar-only schemas.
- Make `Save` behave like the existing form submit: return nothing until pressed, then return the submit function's result or the current values.
- Clear only the submitting wizard's own state, without affecting another wizard on the page.

**Non-Goals:**

- Replacing collection controls with form-compatible widgets.
- Changing collection row behavior, which is covered by `fix-streamlit-collections`.
- Applying object defaults or adding new input kinds.

## Decisions

### Choose formless mode from the schema, not from the selected union alternative

A schema renders formless when any field can reach a sequence, dict or additional-properties section. The check walks resolved properties, collection items and prefix items, union alternatives and nested additional-properties schemas.

Alternatives considered:

- *Always render formless*: rejected because it removes the batching and clearing behavior the form requirement already gives scalar-only schemas.
- *Render formless only when the selected union alternative contains a collection*: rejected because a scalar alternative could be selected first, leaving the user in a form when they later select a collection alternative and hit the same exception.
- *Make collection controls form-compatible*: rejected because the existing sequence and dictionary requirements depend on immediate `Add Item`, `Remove` and `Clear Items` interactions. Reproducing them with form controls would weaken those requirements and is a larger redesign.

### Submit with a regular `Save` button outside the form

In formless mode the wizard renders its title, description and fields directly into the page, then a regular button labelled by the caller's submit text (`Save` by default). The rendered output is collected on the same rerun, so pressing `Save` passes the current values to the submit function exactly as the form path does. The button key is scoped to the wizard so two wizards do not share a click.

### Clear formless state with a per-wizard generation

Streamlit clears a form's widgets automatically. Outside a form, removing widget state after the widgets were created is not safe in the same run. Instead, a wizard that clears on submit resets its own value and row-id namespaces and advances a per-wizard generation included in its widget keys. The next run creates fresh widgets and therefore shows schema defaults.

Stale widget keys from earlier generations are removed at the start of a run, before that run creates widgets. Clearing is scoped by wizard key, so another wizard keeps its values. When clearing is disabled, the generation is not advanced and the submitted values remain.

Alternatives considered:

- *Delete widget keys immediately after submit*: rejected because Streamlit does not reliably allow removing a widget's session state after the widget was created in the same run.
- *Clear every session-state key*: rejected because a host application shares the session with the wizard and other wizards.
- *Bump the existing global run id*: rejected because it is shared by every wizard and would reset unrelated widgets.

### Keep the existing form path unchanged

The scalar path keeps `st.form` and `st.form_submit_button`, so its title, description, submit label and automatic clearing stay as they are. Only the layout choice and the formless submission path are new.

## Risks / Trade-offs

- [Recursive schema walk cost] -> Walk only schemas that can reach the renderer and stop at scalar input kinds; resolution already inlines references before rendering.
- [Stale widget keys across generations] -> Remove keys from earlier generations at the start of each run, before any widget with the current generation is created.
- [Tests that assume the first button is `Save`] -> Formless tests target the `Save` label; collection tests already target their own button labels.
- [Clearing surprise after `Save`] -> The default matches the existing form default; callers that need to keep values pass clearing disabled.

## Migration Plan

No data migration. Wizard state is per session and per wizard key, and the new generation is internal to the wizard.

## Open Questions

None.
