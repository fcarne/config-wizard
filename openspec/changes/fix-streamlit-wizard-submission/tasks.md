# Tasks

## 1. Choose the wizard layout from the schema

- [x] 1.1 Detect whether a resolved schema can render a sequence, dict or additional-properties section by walking its properties, collection items and prefix items, union alternatives and nested additional-properties schemas; verify with `Every collection kind`, `Nested collection` and `Collection in a union alternative` tests that each renders without a form and without a form restriction error
- [x] 1.2 Use the detection to render scalar-only schemas inside the existing form and every other schema formless; verify the existing `Default form` test still passes and the new formless tests find no form

## 2. Submit a formless wizard

- [x] 2.1 Render the title, description and fields directly into the page in formless mode and add a `Save` button scoped to the wizard; verify with `Not yet saved` and a test that the default `Save` label is shown
- [x] 2.2 On `Save`, pass the current values and extra caller arguments to the submit function and return its result, or return the values when no submit function is given; verify with `Saved with a submit function`, `Extra arguments` and `Saved without a submit function`
- [x] 2.3 Cover formless submission of list, set, tuple, dict and additional-properties values, including a nested collection; verify each scenario returns the entered values

## 3. Clear after formless submission

- [x] 3.1 Track a per-wizard widget-key generation and, when clearing is enabled, reset the wizard's values and row ids and advance the generation after submission; verify with `Clearing enabled` that the next run shows schema defaults and with `Clearing disabled` that entered values remain
- [x] 3.2 Remove widget keys from earlier generations at the start of a run before widgets are created, scoped by wizard key; verify two wizards on one page keep independent values after one of them saves

## 4. Integration checks

- [x] 4.1 Run `make lint` and verify Ruff and ty pass
- [x] 4.2 Run `make test` and verify the full suite and coverage floor pass
- [x] 4.3 Run `openspec validate --all --strict` and verify the change validates

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Delete `fix-streamlit-wizard-submission` from `ROADMAP.md` in the pull request that archives it.
