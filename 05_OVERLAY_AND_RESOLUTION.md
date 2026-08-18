# Overlay / Scoped Resolution

## Scope

```text
common
product
solution
customer
```

key에는 scope를 넣지 않는다.

## Overlay 적용 순서

```text
Common Base
  ↓
Product Overlay
  ↓
Solution Overlay
  ↓
Customer Overlay
```

specificity가 높은 Overlay가 나중에 적용된다.

동일 target + 동일 scope에서 여러 Overlay가 충돌하면 기본 ERROR.

## Mode

```text
inherit
extend
override
replace
disable
```

## Overlay 예

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 1

id: "UUID"
type: overlay
key: identity.session.concurrent-login
name: Solution A 중복 로그인 정책

scope:
  type: solution
  target: solution-a

relations:
  - type: overrides
    target: feature:identity.session.concurrent-login

spec:
  mode: override

  basedOn:
    resourceId: "BASE-UUID"
    resourceVersion: 7

  patch:
    policy:
      maxSessions:
        replace: 1
      strategy:
        replace: terminate-previous
---
```

## Collection Patch

암묵적 merge 금지.

```yaml
authMethods:
  add:
    - otp
```

```yaml
authMethods:
  remove:
    - google
```

```yaml
authMethods:
  replace:
    - otp
```

## Resolved Resource

Base + Overlay 적용 결과는 transient derived view.

별도 UUID를 갖는 Semantic Resource로 저장하지 않는다.

캐시 키가 필요하면 hash(base-version + overlays)를 사용할 수 있으나 Identity로 취급하지 않는다.
