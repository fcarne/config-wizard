# Proposal

## Why

The Streamlit backend tests and the title-case cases in `tests/backends/test_base.py` are written as single tests, one per spec scenario. When a new case is added, a new test function must be written instead of a new table row, and the test ids do not name the spec scenario they cover. `tests/test_mapper.py` and `tests/test_utils.py` already use parametrized tables for this (7 of 7 tests); the backend tests do not (1 of 37). Adopting table-driven tests makes each spec scenario a table row whose id names the scenario, keeps collections' click-and-rerun scenarios as single tests, and leaves behavior unchanged.

## What Changes

- Convert the scalar-field Streamlit backend scenarios (enum several options, enum single option, boolean toggle, bounded integer, exclusive minimum, password format, invalid email, custom pattern) into parametrized tables whose case ids name their spec scenario.
- Convert the title-case cases in `tests/backends/test_base.py` (`max_retry_count`, `maxRetryCount`) into a parametrized table.
- Keep the click-and-rerun collection scenarios (formless rendering, add/remove item, dict rename, etc.) as single tests.
- Record the comparison of Hypothesis (pure helpers in `utils.py`) and mutmut (assertion strength) and the decision reached.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

- Modified: `tests/backends/test_streamlit.py` (scalar-field scenarios become table-driven).
- Modified: `tests/backends/test_base.py` (title-case cases become table-driven).
- Unchanged: all spec requirements and behavior; no capability requirements change, so no spec files change.

## Out of Scope

- Changing any spec requirement text or behavior.
- Adopting Hypothesis for `utils.py` (a separate tooling decision; not a dependency today).
- Adopting mutmut mutation testing (a separate tooling decision; not a dependency today).
