# Spec Delta

## MODIFIED Requirements

### Requirement: Object fields

The Streamlit wizard SHALL render an object property as a titled group containing each of its properties in declaration order, followed by an additional-properties section when the object allows them. When the object declares a default, each property whose value has not been entered starts from the matching entry of that default, overriding the property's own default.

#### Scenario: Nested group

- **WHEN** an object property `db` with fields `host` and `port` is rendered
- **THEN** a `Db` heading followed by `Host` and `Port` fields is shown

#### Scenario: Object default fills fields

- **WHEN** an object property `db` with fields `host` and `port` has default `{"host": "example.org"}`
- **THEN** the `Host` field shows `example.org` and the `Port` field shows its own default

### Requirement: Union fields

The Streamlit wizard SHALL render a union as a selector of its alternatives, labelled by alternative title or else type and format, and render the selected alternative below. A default preselects the alternative whose discriminator value matches it, or for plain unions the first alternative the default validates against.

#### Scenario: Discriminated default

- **WHEN** a discriminated union on `type` has a default whose `type` is `B`
- **THEN** the alternative whose `type` is `B` is preselected and its `type` field shows `B`

#### Scenario: Discriminated default fills fields

- **WHEN** a discriminated union on `type` has a default whose `type` is `B` and `age` is `7`
- **THEN** the alternative whose `type` is `B` is preselected and its fields show `Type=B` and `Age=7`

#### Scenario: Optional integer

- **WHEN** a property is `anyOf` integer and null
- **THEN** a selector offers `integer` and `null`
