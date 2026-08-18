# Common Front Matter Contract

```yaml
---
schema: resource/v1
schemaVersion: 1.0.0
resourceVersion: 1

id: "UUID"
type: feature
key: identity.auth.login
name: 로그인

scope:
  type: common
  target: null
  # scope.type이 solution일 때만 maturity 사용 (local | candidate | promoted)
  # common에서는 필드 자체를 제거한다. 상세: 14_PROMOTION_LIFECYCLE

aliases: []
previousKeys: []

parent: null
relations: []

status: draft

ownership: {}
source: {}
spec: {}
metadata: {}
---
```

## 필드 책임

### id
영구 불변 UUID.

### schemaVersion
Front Matter Contract를 어떻게 읽을지 결정하는 버전.

### resourceVersion
Resource의 의미/계약 revision.

다음 변경 시 증가:
- requirement 변경
- relation 변경
- policy 변경
- capability 변경
- 외부 계약 영향

다음은 기본적으로 증가하지 않음:
- 오탈자
- 설명 문장 개선
- 주석
- 비의미적 포맷 변경

### key
Canonical Semantic Key.

예:
```text
identity.auth.login
identity.session.concurrent-login
```

### Resource Reference

```text
feature:identity.auth.login
page:identity.auth.login
db:identity.session
```

표준 URN이라고 부르지 않고 `Resource Reference` 또는 `Canonical Reference`라고 부른다.

### aliases
자연어/동의어.

### previousKeys
과거 Canonical Key.

```yaml
previousKeys:
  - member.auth.login
```

aliases와 previousKeys를 합치지 않는다.
