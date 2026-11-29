# Tasks

## 1. Classify string formats to dedicated input kinds

- [x] 1.1 Add `date`, `date-time`, `time`, `duration` and `path` cases to the mapper's string `format` match, mapping to DATE, DATETIME, TIME, DURATION and FILE_PATH respectively; verify with table-driven mapper tests that each format returns its dedicated kind and an unknown/missing format still returns TEXT

## 2. Treat a single constant value as fixed

- [x] 2.1 Make the mapper classify a property declaring `const` (no `enum`) as ENUM with the single constant as its only option, so the single-option shortcut returns it without a widget; verify with a mapper test that `type: string, const: "only"` maps to ENUM with option `"only"`

## 3. Resolve `$defs`-less documents without a reference map

- [x] 3.1 Make `resolve_refs` succeed when the schema contains no `$ref` even if no reference map is available, while keeping `ValueError` when a `$ref` needs a missing map and `KeyError` for unknown/missing/circular references; verify with schema tests that a `$defs`-less ref-less document resolves and that a `$ref` with no map still fails

## 4. Integration checks

- [x] 4.1 Run `make lint` and verify Ruff and ty pass
- [x] 4.2 Run `make test` and verify the full suite and coverage floor pass
- [x] 4.3 Run `openspec validate --all --strict` and verify the change validates

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Delete `fix-schema-edge-cases` from `ROADMAP.md` in the pull request that archives it.
- Verify the archived result.
