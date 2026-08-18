# Front Matter Architecture Prompt Pack v3

이 패키지는 Markdown + YAML Front Matter를 기반으로
기획 / 디자인 / 개발 / 테스트 / 솔루션 파생 구조를 하나의 Semantic Resource Graph로 관리하기 위한 설계 자료입니다.

v3는 v2 본문(00~12)과 addendum(13~17)을 단일 버전으로 통합한 판입니다. 주요 추가:

- 원칙 57~61을 Master Prompt에 통합 (SSOT 단일화)
- Type별 spec-schema 정의 + spec 내 참조 금지 (13)
- Promotion lifecycle과 `scope.maturity` × status 허용 조합 (14)
- Overlay 필드 허용표, relations는 add/remove만 (15)
- Key Family / uniqueness 계층 / Registry 소유 resolver hint / bare target 금지 (16)
- 증분 빌드와 staleness fingerprint 전략 (17)
- 08/11/12에 위 검증 항목·파일·체크리스트 반영

v1 → v2 변경 이력은 CHANGELOG 참조.

추천 사용 순서:

1. `00_MASTER_PROMPT.md`를 다른 AI에 전달
2. 01~17 문서를 참조 컨텍스트로 함께 제공
3. Schema Registry를 실제 SSOT로 구현
4. Harness + CI를 통해 규칙을 강제
