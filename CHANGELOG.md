# Changelog

## v3

v2 + addendum(구 v2.1/v2.2)을 단일 버전으로 통합. 이후 addendum 버전 표기는 사용하지 않는다.

- 원칙 57~61을 00_MASTER_PROMPT에 통합 (SSOT 단일화)
- `scope.maturity`를 01 공통 Contract에 반영
- 13: type별 spec-schema 정의, spec 내 참조 금지, experimental type 공식화
- 14: promotion lifecycle + maturity × status 허용 조합 (promoted만 active 강제)
- 15: overlay 필드 허용표, relations add/remove만, overlay-abuse lint
- 16: Key Family, uniqueness 계층, resolver-hints를 Registry 소유로, bare target 금지
- 17: 증분 빌드, L3 전역 원칙, working tree fingerprint 기반 staleness
- 08/11/12에 위 검증 항목·파일·체크리스트 반영

## v2

주요 정정/추가:

- `previousKeys`를 권장 수준에서 공식 Contract 필드로 승격
- `aliases`와 `previousKeys` 의미 분리
- Resource Reference 용어 사용, URN 표현 제거
- Overlay precedence 추가
- same-scope overlay conflict 규칙 추가
- Resolved Resource를 transient derived view로 명시
- `resourceVersion` 증가 조건을 의미 변경으로 제한
- Requirement Resource 추가
- Decision Resource 추가
- Constraint Resource 추가
- lifecycle state machine 추가
- Relation hard/soft를 Registry 소유로 변경
- Relation cardinality 추가
- Resolver deterministic priority 추가
- Contract Release 개념 추가
- RFC 기반 Contract 변경 절차 강화
- Harness fixture/regression test 강화
