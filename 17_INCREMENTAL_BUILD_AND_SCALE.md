# Incremental Build / Scale Strategy

`generated/` 재생성 비용과 대규모 저장소 대응.

## 파이프라인 구조

```text
*.md (front matter)
   ↓ parse            ← 파일 단위, 병렬, 캐시 가능
per-file IR (.cache/ir/<uuid>.json)
   ↓ index            ← 전역 병합
registry.json / aliases.json
   ↓ graph build      ← relation 해소 + inverse 파생
graph.json
   ↓ analyze
coverage.json
```

핵심: **parse는 로컬, index 이후는 전역.** 검증도 이 경계로 나뉜다.
- L1/L2 = 파일 단위 → 증분 가능
- L3 = 전역 → 증분 불가하지만 입력(IR)이 캐시되므로 빠름

## 증분 캐시

```text
.cache/
├ ir/<uuid>.json          # 파일별 파싱 결과
└ manifest.json           # path → { contentHash, uuid, contractRelease }
```

무효화 규칙:

1. 파일 contentHash 변경 → 해당 IR만 재파싱
2. **Contract Release 변경 → 전체 캐시 무효화** (스키마가 바뀌면 모든 IR이 의심 대상)
3. spec-schema 하나만 변경 → 해당 type의 IR만 무효화 (최적화, 선택)

```bash
sdlc build              # 증분 (기본)
sdlc build --full       # 캐시 무시 전체 재생성
```

CI에서는 `--full`을 기본으로 한다. 캐시 버그가 merge gate를 뚫는 것 방지. (규모가 커져 CI가 느려지면 `--full`을 nightly로 옮기고 PR CI는 증분 + manifest 무결성 검사로 완화)

## 규모 기준선

목표: **Resource 1만 개 기준 full build < 30초, 증분 < 2초.**

- parse: rayon/worker pool 병렬. front matter만 읽고 body는 lazy (validator가 body를 안 보므로)
- graph: 인접 리스트 + `{type}:{key}` → uuid 해시맵. 1만 노드 수준에서는 자료구조 고민 불필요, DB 불필요
- cycle 검출: relation type별 DAG 요구가 있는 것만 (contains, parent 등). 전체 그래프 SCC 아님

## generated/ 취급

1. **git에 커밋하지 않는다** (원칙: derived data). 단, `registry.json`의 스냅샷을 Contract Release에 포함시켜 릴리즈 시점 상태는 박제 가능.
2. AI Agent는 generated/를 직접 읽되, 없거나 stale이면 `sdlc build` 먼저. staleness 판정은 `manifest`의 source fingerprint와 현재 workspace fingerprint를 비교한다.
   - 최소 구성: `HEAD commit` + tracked changed files hash + untracked front matter 파일 hash
   - 즉, HEAD가 같아도 working tree가 dirty면 stale로 본다.
3. 대화형 조회(`sdlc resolve`)는 build 부산물을 읽기만 함 → ms 단위 응답.

## PR 단위 검증 최적화

```bash
sdlc validate --changed   # git diff 기반: 변경 파일 L1/L2 + 전역 L3
```

L3는 항상 전역으로 돈다 — 변경 파일이 참조하는/참조되는 범위만 검사하는 "부분 L3"는 만들지 않는다. unresolved relation, alias collision은 본질적으로 전역 속성이고, 부분 검사는 놓치는 케이스(멀리 있는 문서가 내 key를 previousKey로 선점하는 등)를 만든다.
