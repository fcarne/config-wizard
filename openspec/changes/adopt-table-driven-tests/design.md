# Design

## Context

See proposal.md - Why for motivation. Current state:

- `tests/test_mapper.py` and `tests/test_utils.py` already use parametrized tables (7 of 7 tests), with case ids that do not need to name spec scenarios since these modules have no spec.
- `tests/backends/test_base.py` title-case cases are already a parametrized table (`max_retry_count`, `maxRetryCount`), matching the wizard-backend spec's "Snake case key" and "Camel case key" scenarios.
- `tests/backends/test_streamlit.py` scalar-field scenarios (enum several options, enum single option, boolean toggle, bounded integer, exclusive minimum, password format, invalid email, custom pattern) are each a separate single test function; none of their ids name a spec scenario.
- Collection click-and-rerun scenarios in `test_streamlit.py` (formless rendering, add/remove item, dict rename, clearing) remain single tests by design.
- `hypothesis` and `mutmut` are not installed and not in any dependency group; adopting either is a separate tooling decision, not part of this refactor.

## Goals / Non-Goals

**Goals:**

- Express each scalar-field Streamlit backend spec scenario as a row in a parametrized table whose id names the scenario (e.g., `enum-several-options`, `boolean-toggle`, `number-bounded-integer`, `text-password`, `validation-invalid-email`, `validation-custom-pattern`).
- Keep each spec scenario's existing assertions intact (same widget, same expected value).
- Keep the click-and-rerun collection scenarios as single tests.
- Leave all spec requirements and runtime behavior unchanged.

**Non-Goals:**

- Changing any spec requirement text or behavior.
- Adopting Hypothesis for `utils.py` (separate tooling decision).
- Adopting mutmut mutation testing (separate tooling decision).

## Decisions

### 1. One parametrized test per widget-kind group, with per-case `check` callables

Scalar cases assert against different AppTest attributes (`selectbox`, `toggle`, `slider`, `number_input`, `text_input`, `error`) and different expected values, so a single uniform assertion cannot cover them all. Each case carries a small `check(app)` callable; the test body runs `run_wizard(schema)` then `check(app)`. Case ids name the spec scenario.

Alternatives considered:

- *Split into one parametrized test per widget kind* (rejected: even within a kind, assertions diverge — enum's two cases differ in widget presence; boolean vs. number differ in attribute — so the per-kind split still needs per-case callables and fragments the table unnecessarily).
- *One uniform parametrized test with a shared assertion* (rejected: assertions are not uniform across scalar cases).

### 2. Keep collection scenarios as single tests

Collection scenarios involve multi-step click-and-rerun flows (add item → rerun → remove row → rerun → assert state), so they do not benefit from table parametrization and stay as single tests, per the roadmap.

### 3. Do not adopt Hypothesis or mutmut

Neither is a declared dependency; adding one is a separate tooling decision that belongs to its own change. Record the comparison and decision in this change's design/tasks instead.

## Risks / Trade-offs

- [Test ids must match spec scenario names exactly] → use the scenario names from `openspec/specs/streamlit-backend/spec.md` as case ids so a reader can map each row to its scenario.
- [Per-case callables in parametrize are unusual for this codebase] → document the pattern in the test docstrings and keep callables small and side-effect free.
- [Collection scenarios keep duplicated setup] → accepted; they are explicitly out of scope for table conversion per the roadmap.

## Migration Plan

None: test-only refactor, no persisted data, no behavior change.

## Open Questions

None.
