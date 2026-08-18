# Type-Specific Spec Schemas

L2 "type-specific spec validation"의 실체.
각 type의 `spec` 필드 구조를 Contract Release의 `spec-schemas/` 디렉토리에서 소유한다.
아래 목록은 v2.1 시점의 대표 세트이며, Release가 추가 type을 등록했다면 같은 Release 안에 해당 type의 spec-schema도 함께 있어야 한다.

```text
contract/releases/1.1.0/
├ schema.json              # 공통 front matter
└ spec-schemas/
   ├ feature.spec.json
   ├ concept.spec.json
   ├ requirement.spec.json
   ├ api.spec.json
   ├ db.spec.json
   ├ page.spec.json
   ├ design.screen.spec.json
   ├ design.state.spec.json
   ├ design.component.spec.json
   ├ flow.spec.json
   ├ test.spec.json
   ├ decision.spec.json
   ├ constraint.spec.json
   └ overlay.spec.json
```

## 원칙

1. `spec`은 type별 JSON Schema로 검증한다. Registry에 등록된 type은 release 안에 대응 spec-schema가 있어야 한다.
   - 예외는 `resource-types.yaml`에서 `experimental: true`로 명시 등록된 type뿐이며, 이 경우에만 `spec: {}` (빈 spec 강제)를 허용한다. Registry에 없는 type은 여전히 L2 type enum error다.
   - experimental type은 MINOR release 2회 이내에 정식 spec-schema를 갖거나 제거되어야 한다 (lint: `stale-experimental-type`).
2. `additionalProperties: false` 기본. 확장 실험은 `metadata`에서 하고, 굳어지면 RFC로 spec에 승격.
3. spec 내부에는 **Resource Reference를 넣지 않는다.** 참조는 전부 `relations`로. (Graph가 spec을 파싱하지 않아도 완전해야 함)
   - 예외: overlay의 `basedOn`(identity 추적)과 patch 내부 값.

## feature.spec

```yaml
spec:
  capabilities: [string]        # required, 최소 1개
  policy: object                # 자유 key-value, overlay patch 대상
  readiness:                    # optional, coverage 계산 입력
    requiresSpec: boolean
    requiresDesign: boolean
    requiresTest: boolean
```

## concept.spec

```yaml
spec:
  definition: string            # required. 개념의 한 줄 정의
  invariants: [string]          # optional. 항상 성립해야 하는 성질
```

## requirement.spec

```yaml
spec:
  statement: string             # required. "~해야 한다" 단문
  rationale: string             # optional
  acceptance:                   # required, 최소 1개
    - given: string
      when: string
      then: string
  priority: enum[must, should, could]
```

## api.spec

```yaml
spec:
  protocol: enum[http, grpc, ws, event]
  contractRef:                  # 외부 계약 파일 포인터 (source metadata, identity 아님)
    format: enum[openapi, proto, asyncapi]
    path: string
  operations:                   # required
    - name: string              # e.g. createSession
      idempotent: boolean
      breaking-sensitive: boolean   # true면 변경 시 resourceVersion 증가 강제
```

## db.spec

```yaml
spec:
  kind: enum[table, collection, cache, index]
  entity: string                # 논리 엔티티명 (물리 테이블명은 source metadata)
  fields:                       # 논리 필드만. 물리 DDL은 소유하지 않음
    - name: string
      semantic: string          # e.g. "세션 만료 시각"
      contract: boolean         # true = 외부 계약 노출 필드, 변경 시 resourceVersion 증가
  retention: string             # optional
```

## page.spec / design.*.spec

```yaml
# page
spec:
  route: string                 # 논리 route. 실제 URL은 solution overlay 대상
  entryOf: string               # flow 내 진입점 설명 (참조는 relations로)

# design.screen
spec:
  states: [string]              # design.state key suffix 나열 아님, 상태명만
# design.state
spec:
  screen-context: string        # 어떤 화면 상태인지 설명
  trigger: string
# design.component
spec:
  variants: [string]
  tokens: [string]              # design token 이름
```

## test.spec

```yaml
spec:
  level: enum[unit, integration, e2e]
  automated: boolean
  procedure: string             # 수동 테스트 시 절차 요약
```

## decision.spec

```yaml
spec:
  context: string               # required
  options:                      # required, 최소 2개 (1개면 decision이 아님 → lint error)
    - name: string
      rejected-because: string  # 선택안은 생략
  chosen: string                # options 중 하나와 일치해야 함 (L2 검증)
  consequences: string
```

## constraint.spec

```yaml
spec:
  rule: string                  # required. 기계가 아니라 사람/AI가 읽는 불변 규칙
  severity: enum[blocking, strong, advisory]
  verification: string          # 어떻게 위반을 감지하는지
```

## overlay.spec

기존 05 문서의 구조를 스키마화:

```yaml
spec:
  mode: enum[inherit, extend, override, replace, disable]   # required
  basedOn:
    resourceId: uuid            # required
    resourceVersion: integer    # required (stale 감지 근거)
  patch: object                 # mode=disable이면 금지, replace면 전체 spec 형태 요구
```

L2 규칙 추가:
- `mode: disable` + `patch` 존재 → error
- `mode: replace` 시 patch는 target type의 spec-schema 전체를 만족해야 함
- `mode: override/extend` 시 patch 말단은 add/remove/replace 중 하나의 연산 키를 가져야 함
