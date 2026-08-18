# Versioning / Lifecycle / Migration

## schemaVersion

Contract 버전.

SemVer:

- PATCH: 호환 가능한 validator 수정/정의 명확화
- MINOR: non-breaking optional 기능
- MAJOR: breaking change

## resourceVersion

Resource 의미/계약 revision.

Git commit이 세부 revision/history 역할을 하므로
별도 revision/updatedAt 필드는 기본 도입하지 않는다.

## Contract Release

예:

```text
Contract Release 1.3.0
├ schema.json
├ resource-types.yaml
├ relation-vocabulary.yaml
├ relation-matrix.yaml
├ lifecycle.yaml
└ validation-policy.yaml
```

## Lifecycle

예:

```text
draft
  ↓
review
  ↓
approved
  ↓
active
  ↓
deprecated
  ↓
retired
```

실제 허용 전이는 `lifecycle.yaml`에서 관리한다.

예:

```yaml
transitions:
  draft: [review]
  review: [draft, approved]
  approved: [active]
  active: [deprecated]
  deprecated: [active, retired]
```

## Deprecated

```yaml
deprecated:
  fields:
    owner:
      since: 1.3.0
      removeIn: 2.0.0
      replacement: ownership.owner
```

## Migration

```bash
sdlc migrate --to 2.0.0
```

breaking migration은 자동 수정 후 review를 요구할 수 있다.
