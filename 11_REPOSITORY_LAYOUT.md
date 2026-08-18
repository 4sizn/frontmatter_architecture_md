# Repository Layout

```text
/
├ contract/
│  ├ releases/
│  │  └ 1.0.0/
│  │     ├ schema.json
│  │     ├ resource-types.yaml        # experimental 플래그 포함 (13)
│  │     ├ relation-vocabulary.yaml
│  │     ├ relation-matrix.yaml
│  │     ├ lifecycle.yaml
│  │     ├ validation-policy.yaml
│  │     ├ key-family-policy.yaml     # (16)
│  │     ├ resolver-hints.yaml        # (16)
│  │     └ spec-schemas/              # type별 spec JSON Schema (13)
│  │
│  ├ migrations/
│  ├ rfcs/
│  └ fixtures/
│     ├ valid/
│     └ invalid/
│
├ resources/
│  └ identity/
│     ├ concepts/
│     ├ features/
│     ├ requirements/
│     ├ specs/
│     ├ decisions/
│     ├ constraints/
│     ├ flows/
│     ├ pages/
│     ├ designs/
│     ├ api/
│     ├ db/
│     └ tests/
│
├ solutions/
│  ├ solution-a/
│  │  └ overlays/
│  └ solution-b/
│     └ overlays/
│
├ tools/
│  └ sdlc-harness/
│
└ generated/
   ├ registry.json
   ├ graph.json
   ├ aliases.json
   └ coverage.json
```

`generated`는 derived data이며 직접 수정하지 않는다.
`.cache/`(파일별 IR + manifest)는 gitignore 대상이다 (17).
