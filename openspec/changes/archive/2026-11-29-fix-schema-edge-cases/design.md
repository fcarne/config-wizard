# Design

## Context

See proposal.md - Why for motivation. Current state:

- `config_wizard/mapper.py` `property_to_input_type` classifies `type: string` by `format` only for `email`, `password`, `uri`, `uuid`, `ipv4`, `ipv6`; every other or missing format falls to `text`. The `InputType` enum already defines `DATE`, `DATETIME`, `TIME`, `DURATION`, `FILE_PATH` and `DIRECTORY_PATH`, and the Streamlit backend already renders them (`_render_datetime_input`), so the mapper is the sole gatekeeper.
- A pydantic single-value `Literal` emits `{"const": "only", ...}` with no `enum`. The mapper checks `prop.enum` (None for const), so a const field classifies as `text` and renders as an editable text input instead of being fixed.
- `config_wizard/schema.py` `resolve_refs` raises `ValueError("No reference map provided...")` whenever `ref_map` is None, even when the document contains no `$ref`. `from_spec` sets `_ref_map` only when `"$defs" in spec`; `from_schema` defaults to `.get("$defs", {})` — an inconsistency between the two entry points.
- Evidence for each issue is recorded in the archived `baseline-existing-capabilities` design.md (known issues 1, 2 and 9).

## Goals / Non-Goals

**Goals:**

- Classify string `format` values `date`, `date-time`, `time`, `duration` and `path` to their dedicated input kinds instead of text.
- Treat a single constant value (`const`) as fixed: no widget offered, the constant returned.
- Allow resolving a `$defs`-less schema with no `$ref` without a reference map; keep failing for unknown, missing and circular references.
- No change to behavior when none of these edge cases apply.

**Non-Goals:**

- Adding a dedicated Streamlit widget for DURATION (pre-existing `TODO` in `_render_datetime_input`; classification alone does not add widget support).
- Disambiguating `path` into file vs. directory path (no signal in the schema alone).
- Required-field enforcement (known issue 8), object defaults, collection handling, other backends.

## Decisions

### 1. Map `const` to enum with the single constant option

A `const` node classifies as `ENUM` whose `enum` holds just the constant, so the Streamlit backend's existing single-option shortcut (`_render_enum_input` returns `options[0]` with no widget) applies unchanged.

Alternatives considered:

- *Add dedicated const handling in the mapper and backend* (rejected: more new surface than reusing the single-option shortcut, which already returns a fixed value without rendering a widget).
- *Classify const as text* (current behavior; rejected: it is the bug — discriminator fields become editable text).

### 2. Extend the string `format` match arm

Add `date`→DATE, `date-time`→DATETIME, `time`→TIME, `duration`→DURATION, `path`→FILE_PATH to the mapper's string `match`, leaving all other/missing formats as TEXT.

Alternatives considered:

- *Map `path` to DIRECTORY_PATH instead of FILE_PATH* (rejected: a schema `format: path` carries no file-versus-directory signal; file path is the more general choice and the distinction is out of scope).
- *Add a new `PATH` input kind* (rejected: FILE_PATH/DIRECTORY_PATH already exist; adding another kind widens the vocabulary for no benefit).

### 3. Make `resolve_refs` succeed for ref-less documents without a map

`resolve_refs` proceeds when the schema contains no `$ref`, even if `ref_map` is None. It still raises `ValueError` when a `$ref` needs resolving and no map is available, and `KeyError` for unknown/missing/circular references.

Alternatives considered:

- *Keep failing unconditionally when no map* (current behavior; rejected: it is issue 9 — blocks `$defs`-less documents with no references).
- *Default `_ref_map` to `{}` in `from_spec` to match `from_schema`* (rejected on its own: insufficient, since `resolve_refs` is also callable directly and the error should be conditional on actually needing a map).

## Risks / Trade-offs

- [Existing test `test_resolve_ref__no_ref_map__raises_value_error` asserts the old unconditional failure] → update that test to assert success for a ref-less document, and add a scenario where a `$ref` with no map still fails.
- [Streamlit DURATION widget has a pre-existing TODO] → classification succeeds but no dedicated widget yet; document as a known gap rather than blocking the change.
- [A `$ref` node carrying sibling keys such as `default`] → handled by the preceding `fix-streamlit-object-defaults` change; unrelated here, no interaction.

## Migration Plan

None: schemas are per-session, in-memory values; no persisted data.

## Open Questions

None — all three issues have a chosen approach above.
