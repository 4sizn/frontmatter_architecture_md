# Deterministic Resolver

## 우선순위

1. UUID exact
2. Resource Reference exact
3. Canonical key exact
4. previousKeys exact
5. alias/name exact
6. token/context matching
7. graph traversal
8. semantic/LLM inference

LLM은 마지막 수단이다.

## 예

질의:
```text
로그인
```

후보:
```text
concept:identity.auth.login
feature:identity.auth.login
page:identity.auth.login
flow:identity.auth.login
```

질의:
```text
로그인 화면
```

`화면` context 때문에 page/design 우선.

질의:
```text
A 솔루션 중복로그인 디자인
```

해석:
- alias: 중복로그인
- resource type hint: design
- scope: solution-a
- base feature graph
- matching overlay 적용

## Low Confidence

Resolver 결과가 불명확하면:
- 후보 목록
- type filter
- scope filter

를 제공하고 AI가 임의로 단일 Resource를 확정하지 않는다.
