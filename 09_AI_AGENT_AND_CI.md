# AI Agent / CI 운영 규칙

## Agent Workflow

```text
1. 현재 Contract Release 읽기
2. Schema Registry 읽기
3. Resource Resolver/Graph 조회
4. 변경 계획
5. Resource 생성/수정
6. Harness validate
7. 오류 수정
8. 재검증
9. 성공 결과만 commit 후보
```

Prompt가 Contract SSOT가 되어서는 안 된다.

## CI Gate

```text
Human / AI Edit
      ↓
Local Harness
      ↓
Commit
      ↓
CI Harness
      ↓
PASS -> merge
FAIL -> merge blocked
```

## Harness Regression Fixture

```text
fixtures/
├ valid/
└ invalid/
```

invalid 예:
- invalid relation
- duplicate key
- duplicate previousKey
- stale overlay
- wrong scope
- unsupported type
- missing UUID
- bad lifecycle transition
- invalid resourceVersion
