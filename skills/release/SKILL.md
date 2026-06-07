---
name: release
description: devtools Makefile.common 을 쓰는 모노레포(invest-note, today-alive 등 — 프로젝트 구성은 각 레포 Makefile 의 PROJECTS 선언, 예: fe Capacitor 앱 + be FastAPI)의 운영 릴리즈를 git flow 로 진행한다. make release-scope 로 프로젝트별 변경 범위를 판정해 릴리즈명을 정하고, 버전 bump → 출시 노트(모바일 포함 시) → git flow release finish 까지 실행한 뒤, push 는 실행하지 않고 명령만 안내한다. "릴리즈 진행", "릴리즈 시작", "release 진행", "운영 배포 준비", "릴리즈 마무리" 요청 시 사용.
---

# release

운영 릴리즈를 시작부터 finish 까지 진행한다. **push 는 절대 실행하지 않는다** — 마지막에 명령어만 안내하고 사용자가 직접 실행한다.

## 기본 가정 (필수 전제)

아래가 모두 성립하는 프로젝트에서만 동작한다. 하나라도 어긋나면 한 줄 보고 후 중단.

1. **공용 Makefile** — 루트 Makefile 에서 `PROJECTS` 와 프로젝트별 변수(`<p>_FRAMEWORK`, `<p>_MOBILE` 등)를 선언하고 `~/workspace/devtools/Makefile.common` 을 include. `release-scope`, `bump-{patch|minor|major|build|be}`, `version-check` 타깃 사용 가능. 모바일/백엔드 타깃은 프로젝트명을 마지막 인자로 받음 (생략 시 기본 대상).
2. **Git Flow** — `develop`(통합) / `main`(운영) / `release/*`. `gitflow.prefix.versiontag` 는 빈 값 (릴리즈명 == 태그명).
3. **태그 규칙** — 앱 릴리즈 `v{versionName}_{versionCode}` (모바일 프로젝트 변경 포함 시), 백엔드 단독 배포 `be-v{YYYY.M.D}` (제로패딩 없음, 당일 중복 시 `.1`, `.2` …).
4. **버전 체계** — 모바일 프로젝트 3곳(package.json, Android gradle, iOS pbxproj) 동기화. 백엔드 `pyproject.toml` 은 독립 CalVer (`make bump-be [프로젝트]` 로만 갱신).
5. **배포 트리거** — main push 시 Coolify 가 백엔드 프로젝트(예: `be/`) 변경을 감지해 자동 배포한다 (Watch Paths). 모바일 앱은 스토어 제출로만 배포.

## 철칙

- **`git push` 일체 실행 금지.** finish 까지만 수행하고 push 명령은 안내만 한다. 원격 브랜치/태그 삭제도 금지.
- main push 가 곧 운영 BE 배포 트리거임을 안내문에 항상 명시한다 (백엔드 변경 포함 시).
- BE 변경은 구버전 앱(스토어에 깔린 모바일 앱)과 하위호환이어야 한다. breaking 이 의심되면 진행 전에 사용자에게 확인한다.
- hotfix 는 본 스킬 범위 밖 (`git flow hotfix` 별도 진행).

## 워크플로

### 0. 사전 점검

```sh
git branch --show-current   # develop 이어야 함
git status --porcelain      # 비어 있어야 함
make version-check          # 모바일 버전 3곳 일치
```

- `release/*` 브랜치에 이미 있으면 → "진행 중인 릴리즈 이어가기" 모드: 아래 단계 중 남은 것부터 재개.
- develop 이 아니거나 dirty tree 면 보고 후 중단.

### 1. 변경 범위 판정

```sh
make release-scope
```

출력을 그대로 사용자에게 보고한다 (프로젝트별 변경 파일 수 + scope + 릴리즈명 후보). scope 별 분기:

| scope | 진행 |
|-------|------|
| 모바일 프로젝트 포함 (예: `fe+be`, `fe-only`) | 앱 릴리즈 — 2단계로 |
| 모바일 미포함 (예: `be-only`, `be+admin-be`) | 백엔드 단독 릴리즈 — 2단계로 |
| `etc-only`, `none` | 릴리즈 불필요 보고 후 종료 |

### 2. 릴리즈명 확정

**모바일 포함:**
- bump 종류(patch/minor/major)를 사용자에게 1회 질문 — 사용자가 이미 명시했으면 생략. `release-scope` 출력의 후보는 patch 기준.
- 릴리즈명 = `v{bump 후 버전}_{빌드+1}` (예: `v1.1.21_26`).

**모바일 미포함 (백엔드만):**
- 릴리즈명 = `be-v{오늘 YYYY.M.D}`. 당일 `be-v*` 태그가 이미 있으면 `.1`, `.2` … 로 증가 (`git tag -l "be-v{오늘}*"` 확인).

확정한 릴리즈명을 사용자에게 보고하고 진행.

### 3. 릴리즈 브랜치 시작

```sh
git flow release start {릴리즈명}
```

### 4. 버전 bump + 커밋

- **모바일 포함**: `make bump-{type} && make bump-build` → `make version-check` 통과 + 결과가 릴리즈명과 일치하는지 확인.
- **백엔드 변경 포함**: 변경된 각 백엔드에 `make bump-be [프로젝트]` (기본 대상이면 생략 가능) → 백엔드-only 릴리즈면 결과 버전이 릴리즈명과 일치하는지 확인 (모바일 포함 릴리즈에서는 BE 버전 마커용 — 릴리즈명과 무관).
- 커밋: `chore: bump version {릴리즈명}`

### 5. 출시 노트 / CHANGELOG

- **모바일 포함**: `release-notes` 스킬 호출 (프로젝트에 해당 스킬 가정이 안 맞으면 CHANGELOG.md 정리만). 산출물 검토 후 커밋.
- **백엔드-only**: CHANGELOG.md 정리만 (스토어 노트 없음). 커밋.

### 6. 릴리즈 finish

```sh
GIT_MERGE_AUTOEDIT=no git flow release finish -m "{릴리즈명}" {릴리즈명}
```

- `-m` 은 태그 메시지(AVH Edition), `GIT_MERGE_AUTOEDIT=no` 는 머지 커밋 에디터 진입 방지 — 둘을 함께 써야 완전 비대화식.
- main/develop 머지 + 태그 생성까지 **로컬에서만** 일어난다.
- 머지 충돌 시 보고 후 사용자 지시 대기.
- 태그를 만들지 않을 특수한 경우는 `-n` 옵션 (기본은 태그 생성).

### 7. push 안내 (실행하지 않음)

아래 형식으로 안내만 출력하고 종료한다. 백엔드 변경 포함 여부에 따라 경고를 붙인다.

```
✅ release finish 완료 (develop/main 머지 + 태그 {릴리즈명} 생성 — 로컬)

다음 명령을 직접 실행하세요:
  git push origin develop
  git push origin main          ⚠️ 백엔드 변경 포함 — push 즉시 Coolify 가 운영 BE 를 자동 배포합니다
  git push origin {릴리즈명}

(모바일 포함 시) 이후 앱 빌드/제출:
  make build && make archive ios / make archive android
```

- 백엔드 변경이 없으면(모바일-only) main push 경고 대신 `(백엔드 변경 없음 — BE 재배포 안 됨)` 을 표기.
- DB 마이그레이션이 release-notes 의 배포 체크리스트에 잡혔으면, **main push 전에 `supabase db push --linked` 선행**을 함께 안내.

## 시나리오 요약

| scope | 릴리즈명 | bump | 노트 | main push 효과 |
|-------|---------|------|------|---------------|
| 모바일-only | `v{X.Y.Z}_{N}` | bump-{type} + bump-build | release-notes | BE 재배포 없음 |
| 모바일+백엔드 | `v{X.Y.Z}_{N}` | bump-{type} + bump-build + bump-be | release-notes | BE 자동 배포 (먼저 나감 — 하위호환 필수) |
| 백엔드-only | `be-v{YYYY.M.D}` | bump-be | CHANGELOG 만 | BE 자동 배포 |

## 한계

- push / 원격 조작 / 운영 서버 명령은 수행하지 않는다.
- 스토어 제출(아카이브 업로드, 심사)은 범위 밖 — 명령 안내까지만.
- MIN_SUPPORTED_VERSION 인상은 자동 판단하지 않는다 — release-notes 의 체크리스트에 따라 사용자가 결정 (양 스토어 승인 후에만 인상).
