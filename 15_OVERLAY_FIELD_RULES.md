# Overlay Field Rules — 무엇을 patch할 수 있는가

05 문서가 spec patch만 예시로 보여 생긴 모호함을 제거한다.

## 필드별 overlay 가능 여부

| 필드 | Overlay | 근거 |
|---|---|---|
| `id` | ❌ | Identity |
| `type` | ❌ | Identity |
| `key` | ❌ | Identity. solution별 다른 key가 필요하면 그건 신규 Resource |
| `schemaVersion` / `resourceVersion` | ❌ | 버전은 각 문서가 자기 것만 소유 |
| `name` | ✅ | solution별 표시명 변경 허용 (`patch.name.replace`) |
| `aliases` | ✅ | add/remove/replace. 단, 추가된 alias도 전역 collision 검사 대상 |
| `previousKeys` | ❌ | 이력은 base가 소유. overlay가 역사를 바꾸면 resolver가 오염됨 |
| `parent` | ❌ | 구조 변경은 신규 Resource 사유 |
| `relations` | ✅ 제한적 | 아래 별도 규칙 |
| `status` | ✅ disable만 | 개별 status patch 대신 `mode: disable` 사용. base status 자체는 바꾸지 않음 |
| `spec` | ✅ | 주 patch 대상. type별 spec-schema 준수 |
| `ownership` / `source` / `metadata` | ✅ | 자유 |

## relations patch 규칙

relations는 Graph의 뼈대이므로 조건을 건다:

```yaml
patch:
  relations:
    add:
      - type: uses
        target: api:identity.otp
    remove:
      - type: uses
        target: api:identity.legacy-sso
```

1. **add/remove만 허용. replace 금지.** (base 관계 전체 갈아엎기 = 책임 변경 = 신규 Resource 신호)
2. remove 대상이 base에 없으면 → error (stale patch 감지)
3. add된 relation도 relation matrix / cardinality 검증을 동일하게 통과해야 함
4. **hard relation의 remove는 `needs-review`** — validation-policy로 error 승격 가능
5. Resolved view에서 inverse relation은 patch 결과 기준으로 재파생

## 신규 Resource로 가야 하는 신호 (overlay 남용 방지 lint)

다음이 감지되면 `overlay-abuse` warning:

- relations remove 수 ≥ base relations의 50%
- `mode: replace` + name replace 동시 사용
- capabilities 전체 replace

→ "동일 책임/계약 유지"(원칙 12)를 벗어난 overlay는 원칙 13(신규 Resource)으로 유도.
