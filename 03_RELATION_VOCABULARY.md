# Relation Vocabulary

중앙 Registry에서만 추가/수정한다.

권장 기본 Relation:

```text
contains
depends-on
invokes
triggers
creates
reads
writes
governs
implements
uses
supports
extends
replaces
related-to
overrides
satisfies
constrained-by
decides
verified-by
```

## Inverse 예

```yaml
invokes:
  inverse: invoked-by
  strength: hard

triggers:
  inverse: triggered-by
  strength: hard

uses:
  inverse: used-by
  strength: hard

related-to:
  inverse: related-to
  strength: soft

verified-by:
  inverse: verifies
  strength: hard
```

`strength`는 개별 문서에서 변경하지 않는다.

## 관계 자유 텍스트 남발 금지

Graph relation에 자유 텍스트 `reason`, `purpose`를 남발하지 않는다.
설명은 Decision 또는 metadata notes로 이동한다.
