# Relation Matrix / Cardinality

예:

```yaml
invokes:
  from: [feature, flow]
  to: [feature, api]

creates:
  from: [feature, api]
  to: [concept, db]

governs:
  from: [feature, spec]
  to: [concept, feature]

uses:
  from: [feature, page, design.screen]
  to: [api, db, design.component]

verified-by:
  from: [requirement, feature]
  to: [test]

constrained-by:
  from: [feature, requirement, api, page]
  to: [constraint]
```

## Cardinality 예

```yaml
overrides:
  from: overlay
  to: [feature, page, design.screen, api, db]
  cardinality:
    min: 1
    max: 1
```

필요한 Relation에만 cardinality를 강제한다.
