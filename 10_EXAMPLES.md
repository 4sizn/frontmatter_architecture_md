# Examples

## Login Feature

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 3

id: "11111111-1111-4111-8111-111111111111"
type: feature
key: identity.auth.login
name: 로그인

scope:
  type: common
  target: null

aliases:
  - 로그인
  - 로그인하기
  - sign-in

previousKeys:
  - member.auth.login

relations:
  - type: creates
    target: concept:identity.session

  - type: invokes
    target: feature:identity.session.concurrent-login

status: active

spec:
  capabilities:
    - credential-authentication
    - session-creation
---
```

## Concurrent Login Feature

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 1

id: "22222222-2222-4222-8222-222222222222"
type: feature
key: identity.session.concurrent-login
name: 중복 로그인 제어

scope:
  type: common
  target: null

aliases:
  - 중복로그인
  - 동시 로그인
  - concurrent login

previousKeys: []

relations:
  - type: governs
    target: concept:identity.session

  - type: uses
    target: db:identity.session

status: active
---
```

## Requirement

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 1

id: "55555555-5555-4555-8555-555555555555"
type: requirement
key: identity.session.concurrent-login.single-session
name: 단일 활성 세션 제한

scope:
  type: common
  target: null

relations:
  - type: constrained-by
    target: constraint:security.session.single-active

  - type: verified-by
    target: test:identity.session.concurrent-login.single-session

status: approved
---
```

## Decision

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 1

id: "66666666-6666-4666-8666-666666666666"
type: decision
key: identity.session.concurrent-login.strategy
name: 중복 로그인 충돌 전략 결정

relations:
  - type: decides
    target: feature:identity.session.concurrent-login

status: approved
---
```

## Constraint

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 1

id: "77777777-7777-4777-8777-777777777777"
type: constraint
key: security.session.single-active
name: 단일 활성 세션 보안 제약

status: active
---
```
