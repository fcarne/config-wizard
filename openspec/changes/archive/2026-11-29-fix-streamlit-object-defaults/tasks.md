# Tasks

## 1. Preserve `$ref` sibling keys during schema resolution

- [x] 1.1 Make `resolve_refs` carry sibling keys (notably `default`) from a `$ref` node onto the inlined definition, leaving bare refs unchanged; verify with a unit test that a `$ref` with `default: {"host": "example.org"}` keeps that default after resolution

## 2. Apply an object's default to its fields in the Streamlit backend

- [x] 2.1 Seed each field's initial value from the object default when the object declares one, with the object default winning over a field's own default; verify with an AppTest scenario that `db` default `{"host": "example.org"}` shows `Host=example.org` and `Port=its own default`
- [x] 2.2 Add a unit-style check that fields absent from the object default still use their own default; verify the `Port` field keeps `5432` when only `host` is in the default

## 3. Pre-fill a union alternative's fields from its default

- [x] 3.1 Let `_render_object_properties` distribute a union alternative's default across its fields when the alternative is preselected by a union default; verify by extending the discriminated-default scenario so `Age` shows `7` next to `Type=B`

## 4. Integration checks

- [x] 4.1 Run `make lint` and verify Ruff and ty pass
- [x] 4.2 Run `make test` and verify the full suite and coverage floor pass
- [x] 4.3 Run `openspec validate --all --strict` and verify the change validates

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Delete `fix-streamlit-object-defaults` from `ROADMAP.md` in the pull request that archives it.
- Verify the archived result.
