# Promotion Lifecycle: local → candidate → promoted → common

Master Prompt 원칙 14의 실행 규칙.

## 상태 정의

status(lifecycle)와 별개의 축이지만, 허용 조합은 제한된다. `scope.maturity` 필드로 표현한다.

```yaml
scope:
  type: solution
  target: solution-a
  maturity: local          # local | candidate | promoted
```

- **local**: 특정 solution에서만 존재. 기본값.
- **candidate**: 2개 이상 solution에서 유사 Resource가 감지됨. 통합 검토 대상.
- **promoted**: 공통화 승인됨. common으로 이관 진행 중 (과도기 상태).
- (common 도달 시 `scope.type: common`이 되고 `maturity` 필드 제거)

## status 조합 규칙

maturity는 status(lifecycle)를 대체하지 않는다. 허용 조합만 제한한다:

| maturity | 허용 status |
|---|---|
| `local` | 전체 (draft ~ retired) — 일반 lifecycle 그대로 |
| `candidate` | 전체. 단 `retired`면 candidate 지정 무의미 → warning |
| `promoted` | `active`만 — 승격 이관 중인 Resource가 draft/deprecated인 것은 모순 |

1. local/candidate는 06의 state machine을 그대로 따른다. 신규 solution Resource를 draft로 작성하는 것은 정상 경로다.
2. `retired`로의 전이는 일반 lifecycle 규칙을 따르되, **승격에 의한 retire**는 common 대체 Resource가 존재할 때만 허용한다 (아래 Harness 검증).
3. `mode: disable` overlay는 **해당 solution의 Resolved View만 숨긴다.** base Resource의 `status`를 바꾸지 않는다.
4. `scope.type: common` Resource는 `maturity` 필드를 갖지 않는다 (status는 당연히 유지 — maturity만 제거).

## 감지 (자동)

Harness가 candidate를 자동 제안한다:

```bash
sdlc promotion scan
```

감지 신호 (하나 이상):
- 서로 다른 solution의 Resource가 동일 key suffix 사용
- aliases 교집합 존재
- 동일 target에 대한 동일 relation 패턴 (예: 둘 다 `governs concept:identity.session`)

출력은 제안일 뿐, maturity 변경은 사람이 한다. (자동 승격 금지)

## 승격 절차

```text
local (solution-a) + local (solution-b)
        ↓  sdlc promotion scan → 후보 리포트
candidate 지정 (양쪽 모두 maturity: candidate + related-to 상호 연결)
        ↓  통합 spec 합의 (Decision Resource로 기록 — 필수)
promoted: common에 신규 Resource 생성 (새 UUID)
        ↓
각 solution Resource 처리:
  - 차이 없음 → retired + common의 previousKeys에 기존 key 등록
  - 차이 있음 → solution overlay로 변환 (base = 신규 common)
```

## 규칙

1. **승격 시 UUID는 새로 발급한다.** 어느 한쪽 solution의 UUID를 승계하지 않는다 (편향 방지).
2. 기존 solution key들은 common Resource의 `previousKeys`로 흡수 → resolver 호환 유지.
3. 승격 결정은 반드시 `decision` Resource로 남긴다 (`decides` relation).
4. 차이점은 base에 조건 분기로 넣지 않는다. 무조건 overlay로.
5. **강등 없음.** common → solution 회귀는 없다. common이 특정 solution에서 불필요하면 해당 solution에 `mode: disable` overlay.

## Harness 검증 추가

- `maturity: promoted`인데 대응 common Resource 없음 → error (승격 미완료 방치)
- candidate 상태 90일 초과 → warning (validation-policy에서 기간 설정 가능)
- 서로 다른 solution에 동일 key + 동일 type + maturity: local → warning (candidate 지정 유도)
- `maturity: promoted` + `status != active` → error
- `maturity: candidate` + `status: retired` → warning
- 승격에 의한 `retired`인데 previousKeys를 흡수한 common Resource 없음 → error
- `scope.type: common` + `maturity` 존재 → error
