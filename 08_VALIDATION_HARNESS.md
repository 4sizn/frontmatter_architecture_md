# Validation Harness

## L1 Syntax

- Front Matter 존재
- YAML parse
- duplicate YAML key
- malformed document

## L2 Contract

- required fields
- UUID format
- type enum
- scope enum
- schema compatibility
- resourceVersion >= 1
- key format
- unknown fields
- type-specific spec validation (13: 등록 type은 spec-schema 필수)
- bare relation target 금지 — target은 `{type}:{key}` 완전형 (16)
- overlay patch 필드 허용표 위반 (15)

## L3 Semantic / Graph

- duplicate Resource Reference
- UUID collision
- unresolved target
- relation vocabulary
- relation matrix
- cardinality
- invalid cycle
- invalid parent
- alias collision
- previousKeys collision
- overlay target
- overlay precedence conflict
- stale overlay
- lifecycle transition
- maturity × status 조합 (14: promoted는 active만)
- 승격 retire인데 대체 common 부재 (14)
- key family 허용 조합 / unrelated-key-family (16)
- overlay-abuse (relations remove 과다 등, 15)
- stale-experimental-type (13)
- deprecated resource/field
- orphan resource

## CLI

```bash
sdlc parse
sdlc validate
sdlc validate path/to/resource.md
sdlc lint
sdlc graph check
sdlc resolve "로그인"
sdlc migrate --to 2.0.0
```

## Validation Policy

```yaml
validation:
  unknownFields: error
  unresolvedRelations: error
  invalidRelation: error
  staleOverlay: needs-review
  duplicateAlias: warning
  previousKeyCollision: error
  deprecatedSchema: error
  invalidLifecycleTransition: error
  orphanResource: warning
```
