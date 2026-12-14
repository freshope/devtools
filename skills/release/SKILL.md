---
name: release
description: devtools Makefile.common 을 쓰는 모노레포(invest-note, today-alive 등 — 프로젝트 구성은 각 레포 Makefile 의 PROJECTS 선언, 예: fe Capacitor 앱 + be FastAPI)의 운영 릴리즈를 git flow 로 진행한다. make release-scope 로 프로젝트별 변경 범위를 판정해 변경된 프로젝트별 태그({프로젝트}-v{X.Y.Z}, 모바일은 빌드번호 포함)를 정하고, 버전 bump → 출시 노트(모바일 포함 시) → git flow release finish(-n) + 프로젝트별 태그 주입까지 실행한 뒤, push 는 실행하지 않고 명령만 안내한다. "릴리즈 진행", "릴리즈 시작", "release 진행", "운영 배포 준비", "릴리즈 마무리" 요청 시 사용.
---

# release

운영 릴리즈를 시작부터 finish 까지 진행한다. **push 는 절대 실행하지 않는다** — 마지막에 명령어만 안내하고 사용자가 직접 실행한다.

## 기본 가정 (필수 전제)

아래가 모두 성립하는 프로젝트에서만 동작한다. 하나라도 어긋나면 한 줄 보고 후 중단.

1. **공용 Makefile** — 루트 Makefile 에서 `PROJECTS` 와 프로젝트별 변수(`<p>_FRAMEWORK`, `<p>_MOBILE` 등)를 선언하고 `~/workspace/devtools/Makefile.common` 을 include. `release-scope`, `bump-{patch|minor|major|build}`, `version-check` 타깃 사용 가능. `bump-{patch|minor|major}` 는 임의 프로젝트명을 마지막 인자로 받고(생략 시 모바일 기본 대상), `bump-build` 는 모바일 전용. 모바일 빌드/아카이브 타깃도 프로젝트명을 인자로 받음. 프로젝트 폴더가 이름과 다르면(예: `apps/app`) `<p>_DIR` 로 지정 — 기본값은 프로젝트명(= 폴더명), 태그 접두어·인자는 계속 프로젝트명.
2. **Git Flow** — `develop`(통합) / `main`(운영) / `release/*`. release finish 는 `-n` 으로 자동 태깅을 끄고, 변경된 프로젝트별 태그를 main 머지 커밋에 수동 주입한다 (6단계).
3. **태그 규칙** — 변경된 각 프로젝트마다 태그 1개. `{프로젝트}-v{X.Y.Z}` (모바일은 `{프로젝트}-v{X.Y.Z}_{build}`). 예: `fe-v1.2.4_41` / `be-v0.5.1` / `admin-be-v2.0.1`. 모든 태그 SemVer. **대표 태그**(= 릴리즈 브랜치명) = 모바일 > 백엔드 > 기타(비모바일 nextjs) 순으로 변경된 첫 프로젝트의 태그. (OTA web-only 릴리즈는 빌드 번호가 직전과 동일 — 예: `fe-v1.2.4_40` 다음에 `fe-v1.2.5_40`. 마케팅 버전이 달라 태그는 고유하다.)
4. **버전 체계** — 모바일 프로젝트 3곳(package.json, Android gradle, iOS pbxproj) 동기화. 백엔드 `pyproject.toml` 은 독립 SemVer (`make bump-{patch|minor|major} <백엔드>` 로 갱신, 빌드 번호 없음).
5. **배포 트리거** — main push 시 Coolify 가 백엔드 프로젝트(예: `be/`) 변경을 감지해 자동 배포한다 (Watch Paths). 모바일 앱은 스토어 제출로만 배포.
6. **OTA (선택)** — 모바일 프로젝트에 `<p>_OTA := 1` 이면 OTA(web 번들 무선 배포) 사용. 이 경우 **네이티브(ios/android/capacitor.config) 변경 시에만** 빌드 번호를 올리고 스토어 재심사가 필요하다. web-only 변경은 OTA 번들로 배포 — 빌드 번호 유지, 스토어 재심사 불필요. `release-scope` 가 변경 내용을 보고 네이티브/web-only 를 판정해 태그 후보에 표시한다. (네이티브 버전 파일의 마케팅 버전 = "다음 네이티브 제출에 나갈 버전" 의도값이며, 현재 스토어 바이너리와 다를 수 있다. OTA-only 는 그 마케팅 버전의 JS 를 번들로 먼저 전달하는 것 — 이 프레이밍을 사용자에게 안내한다.)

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
make version-check          # 모바일 버전 3곳 일치 (모바일 프로젝트가 있을 때만 — 모바일 없는 레포면 _require-mobile 로 실패하므로 생략)
```

- `release/*` 브랜치에 이미 있으면 → "진행 중인 릴리즈 이어가기" 모드: 아래 단계 중 남은 것부터 재개.
- develop 이 아니거나 dirty tree 면 보고 후 중단.

### 1. 변경 범위 판정

```sh
make release-scope
```

출력을 그대로 사용자에게 보고한다 (프로젝트별 변경 파일 수 + scope + 프로젝트별 태그 후보). scope 별 분기 (노트/배포 작업의 차이일 뿐, 태그는 항상 변경된 프로젝트마다 주입):

| scope | 진행 |
|-------|------|
| 모바일 프로젝트 포함 (예: `fe+be`, `fe-only`) | 앱 릴리즈 — 2단계로 |
| 모바일 미포함 (예: `be-only`, `be+admin-be`) | 백엔드 릴리즈 — 2단계로 |
| `etc-only`, `none` | 릴리즈 불필요 보고 후 종료 |

### 2. 태그 확정

- bump 종류(patch/minor/major)를 사용자에게 1회 질문 — 이미 명시했으면 생략. `release-scope` 출력 후보는 patch 기준. (여러 프로젝트가 섞이면 보통 한 종류로 통일하되, 사용자가 프로젝트별로 다르게 지정하면 따른다.)
- 변경된 **각 프로젝트**의 태그를 확정한다:
  - 모바일: `{프로젝트}-v{bump 후 버전}_{빌드+1}` (예: `fe-v1.2.4_41`)
  - 모바일(OTA) — `release-scope` 판정을 그대로 따른다:
    - 네이티브 변경(`📱 앱 재심사 필요`): `{프로젝트}-v{bump 후 버전}_{빌드+1}` (일반 모바일과 동일)
    - web-only(`✅ 재심사 불필요`): `{프로젝트}-v{bump 후 버전}_{빌드 유지}` — 빌드 번호는 직전과 동일
  - 백엔드/기타: `{프로젝트}-v{bump 후 버전}` (예: `be-v0.5.1`)
- OTA 프로젝트면 `release-scope` 의 재심사 필요 유무를 사용자에게 함께 보고한다 (7단계 push 안내에서 다시 명시).
- **대표 태그** = 릴리즈 브랜치명. 모바일 > 백엔드 > 기타(비모바일 nextjs) 순으로 변경된 첫 프로젝트의 태그.
- 확정한 태그 목록 + 대표 태그를 사용자에게 보고하고 진행.

### 3. 릴리즈 브랜치 시작

```sh
git flow release start {대표 태그}
```

### 4. 버전 bump + 커밋

- 변경된 **각 프로젝트**에 bump (인자 생략 시 기본 모바일):
  - 모바일: `make bump-{type} <모바일> && make bump-build <모바일>` → `make version-check` 통과.
  - 모바일(OTA) + web-only: `make bump-{type} <모바일>` **만** 실행 — `bump-build` 는 생략(빌드 번호 유지). 마케팅 3곳은 함께 올라가므로 `make version-check` 는 그대로 통과한다.
  - 모바일(OTA) + 네이티브 변경: 일반 모바일과 동일 (`bump-{type}` + `bump-build`).
  - 백엔드/기타: `make bump-{type} <프로젝트>`.
- 각 결과 버전이 2단계에서 확정한 태그와 일치하는지 확인.
- 커밋: `chore: bump version {대표 태그}`

### 5. 출시 노트 / CHANGELOG

- **모바일 포함 · 스토어 제출 필요**(비-OTA 모바일, OTA 네이티브 변경 `📱 재심사 필요`): `release-notes` 스킬 호출 → 스토어 노트 2개 + summary.md 생성 (프로젝트에 해당 스킬 가정이 안 맞으면 CHANGELOG.md 정리만). 산출물 검토 후 커밋.
- **모바일 포함 · OTA web-only**(`✅ 재심사 불필요`): `release-notes` 스킬을 **`store-notes:skip`(스토어 노트 생략) 의도로 호출** → **summary.md 만 생성**. 스토어에 제출하지 않아 app-store/play-store 입력란에 붙여넣을 곳이 없기 때문. 단 summary.md(배포 체크리스트·분류표)는 여전히 필요 — OTA+BE 조합의 마이그레이션/BE 배포 판정과, 다음 네이티브 제출 시 누적 변경 추적에 쓰인다. 검토 후 커밋. (다음 네이티브 제출 때 `release-notes` 를 `since {마지막 네이티브 태그}` 로 돌려 그동안의 OTA-only 변경을 한꺼번에 묶어 스토어 노트를 작성한다 — 그래서 OTA 중간 버전마다 스토어 노트를 미리 만들 필요가 없다.)
- **백엔드-only**: CHANGELOG.md 정리만 (스토어 노트 없음). 커밋.
- **CHANGELOG 헤딩 표기**: `## [{프로젝트}-{X.Y.Z}] - YYYY-MM-DD` (빌드번호·`v` 제외, 예: `## [api-1.6.2] - 2026-11-11`). 여러 프로젝트가 함께 나간 릴리즈는 이번에 태그를 다는 프로젝트를 모두 `/` 로 나란히 적는다 (예: `## [app-1.8.1 / api-1.6.1] - 2026-11-08`). 헤딩 아래 머리줄에 실제 태그(`app-v1.8.1_34` 등)를 적는다.

### 6. 릴리즈 finish + 태그 주입

git flow 의 단일 자동 태깅을 끄고(`-n`) 머지만 수행한 뒤, 변경된 **모든 프로젝트**의 태그(대표 태그 포함)를 main 머지 커밋에 직접 단다.

```sh
GIT_MERGE_AUTOEDIT=no git flow release finish -n {대표 태그}
# 변경된 프로젝트마다 (대표 태그 포함) — main 머지 커밋에 주입:
git tag -a -m "{프로젝트}-v{...}" {프로젝트}-v{...} main
```

- `-n` 으로 git flow 의 단일 태그 생성을 끈다 — per-project 다중 태그를 수동 주입하기 위함.
- `GIT_MERGE_AUTOEDIT=no` 는 머지 커밋 에디터 진입 방지.
- main/develop 머지 + 태그 생성까지 **로컬에서만** 일어난다.
- 머지 충돌 시 보고 후 사용자 지시 대기.

### 7. push 안내 (실행하지 않음)

아래 형식으로 안내만 출력하고 종료한다. 백엔드 변경 포함 여부에 따라 경고를 붙인다.

```
✅ release finish 완료 (develop/main 머지 + 태그 {태그 목록} 생성 — 로컬)

다음 명령을 직접 실행하세요:
  git push origin develop
  git push origin main          ⚠️ 백엔드 변경 포함 — push 즉시 Coolify 가 운영 BE 를 자동 배포합니다
  git push origin {태그1} {태그2} ...     # 변경된 프로젝트 태그 전부

배포 작업 (필요 여부 — release-scope 판정대로):
  - 번들 배포(OTA): 필요 / 불필요 / 해당 없음
  - 스토어 제출: 필요 / 불필요

(스토어 제출 필요 시) 앱 빌드/제출 (대상 모바일 프로젝트명 명시 — 생략 시 기본 모바일):
  make build <모바일> && make archive ios <모바일> / make archive android <모바일>
```

- 백엔드 변경이 없으면(모바일-only) main push 경고 대신 `(백엔드 변경 없음 — BE 재배포 안 됨)` 을 표기.
- DB 마이그레이션이 release-notes 의 배포 체크리스트에 "필요" 로 잡혔으면, **main push 전에 마이그레이션 선행**을 함께 안내한다. 적용 명령은 그 판정을 그대로 따른다 (supabase 프로젝트면 `supabase db push --linked`, 아니면 프로젝트의 마이그레이션 명령). supabase 라고 단정하지 않는다. 체크리스트가 "불필요/해당 없음" 이면 마이그레이션 안내를 생략.
- **번들 배포 / 스토어 제출 필요 여부**는 release-scope 판정에 따라 정해 위 "배포 작업" 에 채운다:
  - OTA 모바일 · web-only(`✅ 재심사 불필요`): **번들 배포 필요 / 스토어 제출 불필요**. `make archive`/스토어 제출은 **안내하지 않고**, `✅ OTA 번들 배포로 전달 — 스토어 재심사 불필요 (번들 배포 명령은 본 스킬 범위 밖 / 프로젝트별 OTA 도구로 수행)` 을 표기.
  - OTA 모바일 · 네이티브 변경(`📱 재심사 필요`): **번들 배포 불필요(네이티브 빌드에 포함) / 스토어 제출 필요**. 일반 모바일과 동일하게 `make build/archive` 후 스토어 제출 안내. (네이티브+OTA 혼합도 네이티브로 취급.)
  - 비-OTA 모바일: **번들 배포 해당 없음 / 스토어 제출 필요**.
  - 모바일 미포함(백엔드-only): **번들 배포·스토어 제출 모두 해당 없음** — 위 "배포 작업" 줄 생략 가능.

## 시나리오 요약

| scope | 태그 (예) | bump | 노트 | 번들 배포 | 스토어 제출 | main push 효과 |
|-------|---------|------|------|---------|----------|---------------|
| 모바일-only | `fe-v{X.Y.Z}_{N}` | bump-{type} `<모바일>` + bump-build `<모바일>` | release-notes | 해당 없음 | 필요 | BE 재배포 없음 |
| 모바일(OTA) web-only | `fe-v{X.Y.Z}_{N}` (N 유지) | bump-{type} `<모바일>` (bump-build 생략) | release-notes (summary만, 스토어 노트 생략) | ✅ 필요 (OTA 번들) | 불필요 | BE 재배포 없음 · 스토어 재심사 불필요 |
| 모바일(OTA) 네이티브 | `fe-v{X.Y.Z}_{N+1}` | bump-{type} + bump-build `<모바일>` | release-notes | 불필요 (빌드에 포함) | 📱 필요 | BE 재배포 없음 · 스토어 재심사 필요 |
| 모바일+백엔드 | `fe-v{X.Y.Z}_{N}` + `be-v{X.Y.Z}` | bump-{type}+bump-build `<모바일>` & bump-{type} `<백엔드>` | release-notes | (모바일 판정대로) | (모바일 판정대로) | BE 자동 배포 (먼저 나감 — 하위호환 필수) |
| 백엔드-only | `be-v{X.Y.Z}` (변경된 백엔드마다) | bump-{type} `<백엔드>` | CHANGELOG 만 | 해당 없음 | 해당 없음 | BE 자동 배포 |

## 한계

- push / 원격 조작 / 운영 서버 명령은 수행하지 않는다.
- 스토어 제출(아카이브 업로드, 심사)은 범위 밖 — 명령 안내까지만.
- MIN_SUPPORTED_VERSION 인상은 자동 판단하지 않는다 — release-notes 의 체크리스트에 따라 사용자가 결정 (양 스토어 승인 후에만 인상).
