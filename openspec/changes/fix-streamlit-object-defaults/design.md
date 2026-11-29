# Design

## Context

See proposal.md - Why for motivation. Current state:

- `SettingsSchema.resolve_refs()` in `config_wizard/schema.py` inlines a `$ref` target by returning the referenced definition alone, dropping sibling keys such as `default` on the referencing node. Scratch `AppTest` runs confirm the resolved object's `default` is `None` even when the schema document declares `{"$ref": "#/$defs/Db", "default": {"host": "example.org"}}`.
- `StreamlitSettingsWizard._render_object_properties` in `config_wizard/backends/streamlit.py` renders each field from its own schema default only; the object default is never distributed across fields. Scratch runs confirm `host` shows `localhost` instead of `example.org`.
- `_render_union_input` sets the chosen alternative's `.default` to the whole default dict, but the alternative's fields are not decomposed from it, so `Age` shows `0` instead of `7` for `variant: VariantA | VariantB = Field(VariantB(age=7), discriminator="type")`.
- Wizard state is per session and per wizard key; collection behavior (`fix-streamlit-collections`) and formless layout (`fix-streamlit-wizard-submission`) are already archived and unchanged.

## Goals / Non-Goals

**Goals:**

- An object's default fills each of its fields whose value has not been entered, overriding a field's own default when the object supplies one.
- A `$ref`-sourced object default survives resolution so the backend receives it.
- A union alternative preselected by a default shows that default's values in its fields.
- No change to existing behavior when no object default or union default is present; bare `$ref` resolution is unchanged.

**Non-Goals:**

- Object defaults for objects reached through additional properties or other indirect paths beyond what `_render_object_properties` already renders.
- Date, time, duration and path widgets (`fix-schema-edge-cases`).
- Required-field enforcement (known issue 8).
- Collection rendering, form layout, export/validation/CLI, other backends.

## Decisions

### 1. Object default wins over a field default

`Db(host="example.org")` with `host: str = "localhost"` shows `example.org` in `Host`, because the object default is the explicit user choice and a field default is only a fallback.

Alternatives considered:

- *Fill only fields that lack their own default* (rejected: leaves the issue's example unfixed, since `host` declares `default: "localhost"`; also surprising when a user deliberately supplies an object default).
- *Merge field default then object default (object wins)* (chosen).

### 2. Preserve `$ref` sibling keys during resolution

`resolve_refs` carries sibling keys (notably `default`) from a referencing node onto the inlined definition, so a `$ref`-sourced object default reaches the backend. Bare `$ref` nodes (no siblings) inline exactly as before, so existing resolution scenarios are unaffected.

Alternatives considered:

- *Keep resolution unchanged and handle only inline objects* (rejected: Pydantic models emit `$ref` for nested models, so the common case would stay broken).
- *Merge at render time by re-reading the raw schema document* (rejected: backends walk resolved schemas only, per the JSON-Schema-native architecture; reintroducing raw-document access breaks the contract).

### 3. Seed field values from the object default in `_render_object_properties`

Before rendering each field, if the object declares a default, the field schema's initial value is taken from `default[field_key]` when present, otherwise the field's own default. Union alternatives rendered as objects go through the same path, so a discriminated-union default decomposes into `Type=B`, `Age=7`.

Alternatives considered:

- *Seed inside `_render_property` per input kind* (rejected: object-default logic is specific to object rendering and would complicate every backend that adopts it).
- *Mutate the shared field schema objects* (rejected: deep-copy per field as the collection code already does, to avoid leaking defaults across reruns).

## Risks / Trade-offs

- [Object default conflicts with a per-field default] → object default wins; field default still applies to fields absent from the object default.
- [Stale widget state from an earlier generation] → existing generation-key cleanup removes old widget keys before new widgets render.
- [A `$ref` node carries non-default siblings] → siblings are carried onto the inlined node; callers that only need the definition read it as before, and resolution of unknown/missing/circular refs keeps its current errors.

## Migration Plan

None: wizard state is per session and per wizard key, so no persisted data needs migration.

## Open Questions

None.
