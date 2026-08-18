# Key Collision / Disambiguation Policy

원칙 7("동일 key라도 type이 다르면 존재 가능")이 만드는 모호성을 명시적으로 관리한다.

## Uniqueness 계층

| 대상 | 유일성 범위 | 위반 시 |
|---|---|---|
| `id` (UUID) | 전역 | error |
| `{type}:{key}` (Resource Reference) | 전역 | error |
| `key` 단독 | **유일하지 않음** — "Key Family" | — |
| `{type}:{key}` vs 타 Resource `previousKeys` | 전역 (type 포함 비교) | error |
| alias | type 내 유일 | 동일 type 내 중복 error, 타 type 간 중복 warning |

## Key Family

동일 key를 공유하는 type 집합을 **Key Family**라 부른다.

```text
identity.auth.login
├ concept:identity.auth.login
├ feature:identity.auth.login
├ page:identity.auth.login
└ flow:identity.auth.login
```

Family 규칙:

1. **Family는 의도적 응집이어야 한다.** 같은 key = 같은 도메인 개념의 다른 관점. 우연히 key가 겹치면 lint warning (`unrelated-key-family`: family 구성원 간 relation 경로가 3-hop 이내에 없으면 발동).
2. Family 허용 type 조합을 Registry에서 제한할 수 있다:

```yaml
# key-family-policy.yaml
allowedFamilies:
  default: [concept, feature, spec, page, flow, test]
  # spec:identity.auth.login처럼 동일 key의 관점 분리가 family의 전형
  # requirement는 관례상 suffix가 붙어(...login.single-session) 동일 key family가 잘 안 생김 → 제외
  # api/db는 자기 key 체계를 갖는 경향 → family 강제 안 함
forbiddenPairs:
  - [overlay, "*"]     # overlay는 target의 key를 쓰되 family 개념에서 제외
```

## Resolver 모호성 해소 (07 문서 보강)

bare key 질의(type 없음) 처리:

```text
질의: identity.auth.login
```

1. Family 전체를 후보로 반환. **단일 확정하지 않는다.**
2. 단, context hint가 있으면 type 가중치 적용:

```yaml
# resolver-hints.yaml (Registry 소유)
typeHints:
  - matchAny: [화면, 페이지, screen]
    prefer: [page, design.screen]
  - matchAny: [디자인]
    prefer: [design.screen, design.state, design.component]
  - matchAny: [API, 엔드포인트]
    prefer: [api]
  - matchAny: [테이블, 스키마, DB]
    prefer: [db]
  - matchAny: [플로우, 여정]
    prefer: [flow]
  - matchAny: [테스트, 검증]
    prefer: [test]
  - matchAny: [왜, 이유, 결정]
    prefer: [decision]
```

   - `matchAny`는 정규식이 아니라 **토큰 목록**이다.
   - 위 배열 순서대로 평가한다. 여러 규칙이 동시에 맞으면 먼저 매치된 규칙의 `prefer`만 적용한다 (deterministic).

3. hint 적용 후에도 후보 ≥ 2면 후보 목록 + type filter 반환 (원칙 50).
4. **AI Agent 규칙**: bare key로 relation target을 쓰는 것 자체를 금지. relations의 target은 항상 `{type}:{key}` 완전형. Harness L2에서 bare target → error.

## previousKeys 충돌 세부

- `feature:A`의 previousKeys에 `X`가 있고, 살아있는 `feature:X`가 존재 → error (죽지 않은 key를 이력으로 선점)
- 두 Resource가 동일 `{type}:{previousKey}`를 주장 → error
- 타 type의 previousKey와 겹침 → 허용 (type이 구분자이므로)
