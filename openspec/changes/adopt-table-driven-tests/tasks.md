# Tasks

## 1. Table-drive scalar-field Streamlit backend scenarios

- [ ] 1.1 Convert enum scenarios (several options, single option) into a parametrized table whose case ids name their spec scenarios (`enum-several-options`, `enum-single-option`); verify each case still asserts the same widget and value as before
- [ ] 1.2 Convert boolean toggle scenario into a table row (`boolean-toggle`); verify the toggle assertion is unchanged
- [ ] 1.3 Convert integer number scenarios (bounded slider, exclusive bound number field) into a parametrized table whose case ids name their spec scenarios (`number-bounded-integer`, `number-exclusive-bound`); verify slider and number-input assertions are unchanged
- [ ] 1.4 Convert text/password scenario into a table row (`text-password`); verify the masked-text assertion is unchanged
- [ ] 1.5 Convert validation scenarios (invalid email, custom pattern) into a parametrized table whose case ids name their spec scenarios (`validation-invalid-email`, `validation-custom-pattern`); verify error and result assertions are unchanged

## 2. Keep collection scenarios as single tests

- [ ] 2.1 Verify collection click-and-rerun scenarios (formless rendering, add/remove item, dict rename, clearing) remain single tests with no table conversion; verify they still pass

## 3. Record Hypothesis / mutmut comparison and decision

- [ ] 3.1 Record in design.md the comparison of Hypothesis (pure helpers in `utils.py`) and mutmut (assertion strength) and the decision not to adopt either; verify design.md documents the decision and rationale

## 4. Integration checks

- [ ] 4.1 Run `make lint` and verify Ruff and ty pass
- [ ] 4.2 Run `make test` and verify the full suite and coverage floor pass
- [ ] 4.3 Run `openspec validate --all --strict` and verify the change validates

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Delete `adopt-table-driven-tests` from `ROADMAP.md` in the pull request that archives it.
- Verify the archived result.
