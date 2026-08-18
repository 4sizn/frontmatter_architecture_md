# Master Prompt — Versioned Semantic Resource Graph / Front Matter Contract

다음 요구사항을 만족하는 **버전 관리형 Semantic Resource Graph + Markdown/YAML Front Matter Contract**를 처음부터 일관된 하나의 시스템으로 설계하라.

핵심 목표는 사람이든 AI Agent든 동일한 규칙으로 기획·디자인·개발·테스트 산출물을 생성/수정/탐색할 수 있게 하고,
프롬프트 기억이나 관습에 의존하지 않고 **Schema Registry + Validation Harness + CI Gate**가 규칙을 강제하도록 하는 것이다.

## 핵심 원칙

1. 모든 Resource는 변경 불가능한 UUID `id`를 가진다.
2. 사람이 이해하고 AI가 검색할 수 있는 Canonical Semantic Key를 별도로 가진다.
3. 전역 논리 참조 형식은 `{type}:{key}` 형식의 **Resource Reference**를 사용한다.
4. `key`는 `domain.context.resource` 계층을 기본으로 하되 파일 경로나 특정 솔루션 이름에 종속되지 않는다.
5. 자연어 검색을 위해 `name`, `aliases`, `previousKeys`를 구분한다.
   - `aliases`: 자연어/동의어
   - `previousKeys`: 과거 Canonical Key 호환
6. Resolver 우선순위는 기본적으로:
   UUID → canonical Resource Reference → previousKeys → aliases/name → semantic inference
7. 동일 key라도 type이 다르면 존재 가능하다.
8. 파일 경로는 Identity가 아니다.
9. 다음 Resource Type을 하나의 Contract에서 다룰 수 있어야 한다:
   - concept
   - feature
   - requirement
   - spec
   - decision
   - constraint
   - flow
   - page
   - design.screen
   - design.state
   - design.component
   - api
   - db
   - test
   - overlay
10. `로그인` 같은 자연어를 Concept/Feature/Page/Flow/Spec/API/DB/Design 등으로 Graph 탐색할 수 있어야 한다.
11. 신규 기능은 기존 Resource를 무작정 복제하지 않는다.
12. 동일 책임/계약 유지 + 일부 차이 → Overlay
13. 책임 자체가 바뀜 → 신규 Resource
14. 신규 Solution Local Feature가 반복되면:
   local → candidate → promoted → common
15. `로그인`과 `중복 로그인`은 단순 parent-child가 아니라 명시적 관계로 표현한다:
   - login --creates--> session
   - login --invokes--> concurrent-login
   - concurrent-login --governs--> session
16. Page/DB/Design은 Feature와 1:1 생성하지 않고 필요 Resource를 reuse/extend한다.
17. 디자인은 동일 Semantic Graph 안에서 관리한다.
18. 디자인 산출물은 screen/state/component를 구분한다.
19. Figma Node ID, Git path, Jira issue 등은 Identity가 아니라 `source` metadata다.
20. Scope는 key와 분리한다:
   - common
   - product
   - solution
   - customer
21. Overlay는 Base 복사가 아니라 Scoped Overlay 방식으로 관리한다.
22. Overlay mode:
   - inherit
   - extend
   - override
   - replace
   - disable
23. Overlay 적용 우선순위는 기본적으로:
   Common Base → Product Overlay → Solution Overlay → Customer Overlay
24. 동일 scope/target에서 둘 이상의 충돌 Overlay가 있으면 기본 error 처리한다.
25. Overlay와 Base는 각각 UUID를 가진다.
26. Overlay는 `basedOn.resourceVersion`으로 기준 Base revision을 추적한다.
27. Resolved Resource는 별도 Semantic Resource로 저장하지 않는다.
   - transient/derived view로 본다.
28. Collection merge는 암묵적으로 하지 않는다.
   - add/remove/replace 등의 명시적 Patch Semantics 사용
29. `schemaVersion`과 `resourceVersion`을 분리한다.
   - schemaVersion = Contract 문법 버전
   - resourceVersion = 해당 Resource 의미/계약 revision
30. `resourceVersion`은 의미적 변경에서만 증가시킨다.
   - requirement
   - relation
   - policy
   - capability
   - API/DB 계약 영향
   단순 오탈자/문장 정리는 증가시키지 않는다.
31. 별도 `specVersion`은 현재 도입하지 않는다.
32. Schema Version은 SemVer 정책 사용.
33. Schema Registry가 Contract의 SSOT다.
34. Schema Release는 다음을 하나의 버전으로 묶는다:
   - schema.json
   - resource-types.yaml
   - relation-vocabulary.yaml
   - relation-matrix.yaml
   - lifecycle.yaml
   - validation-policy.yaml
35. Markdown + YAML Front Matter는 Resource Instance이고 Graph/Registry는 derived data다.
36. Relation Type은 중앙 Vocabulary에서만 정의한다.
37. Relation inverse는 중앙 Registry에서 자동 파생 가능해야 한다.
38. Relation hard/soft 속성도 문서가 아니라 Vocabulary가 소유한다.
39. Relation마다 from/to type Matrix를 정의한다.
40. 필요 시 Relation cardinality도 Registry에서 정의한다.
41. Validation:
   - L1 Syntax
   - L2 Contract
   - L3 Semantic/Graph
42. Harness 검증 항목:
   - YAML/front matter parse
   - schema validation
   - UUID validation
   - naming/key lint
   - duplicate resource detection
   - alias collision
   - previousKeys collision
   - unresolved relation
   - relation matrix
   - invalid cycles
   - parent validation
   - overlay target
   - overlay precedence/conflict
   - stale overlay
   - schema compatibility
   - lifecycle transition
   - deprecated field/resource
43. CLI:
   - `sdlc parse`
   - `sdlc validate`
   - `sdlc lint`
   - `sdlc graph check`
   - `sdlc resolve`
   - `sdlc migrate`
44. AI Agent는 작업 전 Schema Registry를 읽고 작업 후 Validator를 반드시 통과한다.
45. CI에서는 Harness 실패 시 merge를 차단한다.
46. Deprecated/Migration 정책을 제공한다.
47. Contract 자체의 변경은 일반 Resource 수정과 분리하여 RFC 절차를 둔다.
48. Validator 자체의 regression 방지를 위해 valid/invalid fixture를 둔다.
49. Resolver는 동일 Registry 상태에서 가능한 한 deterministic해야 한다.
50. 낮은 confidence에서는 LLM이 임의 확정하지 않고 후보/필터를 제시한다.
51. `Requirement`는 추적 가능 요구사항 단위로 쓸 수 있어야 한다.
52. `Decision`은 왜 그렇게 설계했는지 기록한다.
53. `Constraint`는 깨뜨리면 안 되는 경계를 표현한다.
54. `Test`는 Requirement와 `verified-by` 계열 Relation으로 연결 가능해야 한다.
55. lifecycle status는 단순 enum이 아니라 허용 전이를 Registry에서 관리한다.
56. Feature별 Spec/Flow/Page/Design/API/DB/Test coverage/readiness 계산이 가능해야 한다.
57. type별 spec은 Contract Release의 `spec-schemas/`가 소유하며, spec 내부에 Resource Reference를 넣지 않는다 (overlay `basedOn` 예외). 등록된 type은 대응 spec-schema가 필수이고, `experimental: true`로 명시된 type만 빈 spec을 허용한다.
58. Common promotion(local → candidate → promoted → common)은 자동 감지 + 수동 승격이다. 승격 시 새 UUID를 발급하고, 기존 solution key는 common의 `previousKeys`로 흡수하며, 승격 결정은 Decision Resource로 기록한다. `promoted` 상태의 Resource는 `status: active`만 허용한다.
59. Overlay는 id/type/key/parent/previousKeys/버전 필드를 patch할 수 없다. relations patch는 add/remove만 허용하고 replace는 금지한다. base status는 overlay가 바꾸지 않는다 (`mode: disable`은 Resolved View만 숨긴다).
60. relations의 target에 bare key를 금지한다. target은 항상 `{type}:{key}` 완전형이다. 동일 key를 공유하는 type 집합(Key Family)의 허용 조합과 resolver type hint는 Registry가 소유한다.
61. L1/L2 검증은 파일 단위 증분이 가능해야 하고, L3는 항상 전역으로 수행한다. `generated/`는 derived data로 커밋하지 않으며, staleness 판정은 HEAD commit + working tree fingerprint로 한다.

## 반드시 산출할 것

- 핵심 설계 원칙
- 공통 YAML Front Matter Schema
- Resource Type 정의
- UUID / key / Resource Reference 규칙
- aliases / previousKeys 정책
- Scope 규칙
- Relation Vocabulary
- Inverse Relation
- Hard/Soft Relation 규칙
- Relation Matrix
- Cardinality 규칙
- Overlay/Patch 규칙
- Overlay precedence
- Versioning 정책
- Lifecycle state machine
- Deprecation/Migration 정책
- Alias/Semantic Resolver
- Resource Registry/Graph Index
- JSON Schema 예시
- CLI Harness
- CI Validation Pipeline
- Contract RFC 절차
- Harness fixture 전략
- AI Agent 작업 절차
- 권장 Repository Layout
- Login / Concurrent Login / Page / Design / DB / Requirement / Decision / Constraint / Overlay 예제
- 잘못된 예와 Validator 거부 사유
- 장기 확장 호환성 규칙

과도한 추상화보다 실제 저장소에 적용 가능한 Contract를 우선하라.
프롬프트를 규칙의 SSOT로 만들지 말고, 반드시 기계적으로 검증 가능한 Registry/Schema/Harness 구조를 설계하라.
