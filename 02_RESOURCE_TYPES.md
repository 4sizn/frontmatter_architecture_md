# Resource Types

## Core Semantic
- concept
- feature
- requirement
- spec
- decision
- constraint

## Experience
- flow
- page
- design.screen
- design.state
- design.component

## Implementation
- api
- db
- test

## Variation
- overlay

## Requirement

작은 프로젝트에서는 spec 내부로 넣을 수 있지만,
추적 가능성이 필요하면 독립 Resource 사용.

```yaml
type: requirement
key: identity.session.concurrent-login.single-session
```

## Decision

```yaml
type: decision
key: identity.session.concurrent-login.strategy
```

왜 특정 정책을 선택했는지 기록.

## Constraint

```yaml
type: constraint
key: security.session.single-active
```

AI/개발자가 변경하면 안 되는 경계 표현.
