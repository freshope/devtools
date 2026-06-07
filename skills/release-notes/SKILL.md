---
name: release-notes
description: App Store Connect / Play Store Console 의 "이번 버전의 새로운 기능" 입력란에 그대로 붙여 넣을 수 있는 출시 노트를 작성한다. 이전 빌드 태그(`v{versionName}_{versionCode}`) 이후의 git 로그와 `docs/issue-history/` 를 근거 자료로 사용한다. "출시 노트 작성", "릴리즈 노트", "스토어 등록 문구", "What's New 문구", "Play/Apple 등록용 문구", "지난 버전 노트", "v1.0.x 노트 정리", "소급 출시 노트" 요청 시 사용.
---

# release-notes

이전 빌드 이후 사용자에게 가시적인 변경만 골라, 출시 노트로 작성한다. 코드는 변경하지 않는다.

## 기본 가정 (필수 전제)

본 스킬은 아래 가정이 **모두 성립**하는 프로젝트에서만 동작한다. 하나라도 어긋나면 사용자에게 한 줄 보고 후 중단.

1. **공용 Makefile** — 모노레포 루트에서 `~/workspace/devtools/Makefile.common` 을 include 하고, `make version` 으로 모든 버전 파일의 값을 출력한다.
2. **버전 표기** — Git 태그는 `v{versionName}_{versionCode}` (구버전은 `v{versionName}+{versionCode}` 허용). `versionName` 은 SemVer, `versionCode` 는 단조 증가 정수. BE 단독 배포 태그(`be-vYYYY.M.D`)는 본 스킬과 무관 — 이전 빌드 탐색에서 제외한다.
3. **버전 파일 3곳 동기화 (FE)** — `fe/package.json`, `fe/android/app/build.gradle`, `fe/ios/App/App.xcodeproj/project.pbxproj`. `be/pyproject.toml` 은 독립 버전(CalVer, `make bump-be`)으로 **동기화 대상이 아니다**.
4. **Git Flow** — `develop` → `release/v{name}_{code}` 브랜치를 컷해서 bump/태깅한다.
5. **docs 구조** — `docs/issue-history/` (완료된 spec), `docs/decisions.md`, `docs/release-notes/` (본 스킬의 산출물 — 최신 버전 폴더 1개만 최상위에 두고, 과거 버전은 `docs/release-notes/old/` 아래에 보관).
6. **디폴트 로케일** — `ko` (한국어). 별도 명시 없을 때 본문 언어는 한국어, 파일명은 `*-ko.md`.

위 가정을 만족하지 않는 프로젝트(다른 빌드 시스템, 단일 패키지, RN/Flutter, trunk-based 등)에서는 본 스킬을 직접 사용하지 말고, 프로젝트별로 fork 해서 가정을 갱신할 것.

## 호출 시점 (Git Flow 통합)

권장 시점은 **`release/v{새버전}_{새코드}` 브랜치에서 버전 bump 커밋이 끝난 직후**. 그 순간이 "이 빌드에 들어갈 내용 freeze + 폴더명에 쓸 버전 번호 확정"이 동시에 성립하는 유일한 시점이라, 노트 본문과 폴더명이 어긋날 가능성이 가장 낮다.

권장 흐름:

1. `develop` → `release/v{새버전}_{새코드}` 브랜치 컷
2. 버전 3곳 bump 후 커밋 — `fe/package.json` `version`, `fe/android/app/build.gradle` `versionCode`/`versionName`, `fe/ios/App/App.xcodeproj/project.pbxproj` `MARKETING_VERSION`/`CURRENT_PROJECT_VERSION`. `make version-check` 로 3곳 일치 확인 (be/pyproject.toml 은 독립 — 비교하지 않음).
3. **본 스킬 호출** — 가장 최근 태그(예: `v1.0.13_19`)를 "이전 빌드"로 잡고, 파일에서 읽은 새 버전으로 폴더 생성.
4. 생성된 노트 검토/문구 조정 후 release 브랜치에 commit.
5. 빌드·스토어 업로드 시 `app-store-ko.md` / `play-store-ko.md` 본문을 그대로 복붙.
6. `release/*` → `main` + `develop` 머지하면서 `v{새버전}_{새코드}` 태그 부여 — 노트도 동일 커밋에 포함되어 따라 들어감.

bump 이후에 hotfix 가 추가 commit 되면 같은 폴더에서 노트만 갱신하면 된다 (재호출 가능).

bump 전(현재 파일 버전 == 직전 태그 버전) 호출하면 비교 기준이 모호하므로 스킬은 사용자에게 확인을 요청하고 중단한다. 가급적 bump 를 먼저 마치고 호출.

## 입력 파라미터

스킬 호출 시 사용자가 버전을 함께 전달하면(예: "출시 노트 작성 v1.0.14_20", "/release-notes 1.0.14 build 20"), 그 값을 우선해서 사용한다. 파싱 규칙:

- 형식: `v{versionName}_{versionCode}` 또는 `{versionName} {versionCode}` 또는 단독 `{versionName}` (versionCode 생략 시 file 에서 읽음)
- versionName: SemVer 형태 (`1.0.14`)
- versionCode: 정수 (`20`)

입력된 버전은 **"이번 릴리즈 대상 버전"** 으로 해석하며, 다음 두 곳에 사용한다.

1. 폴더명: `docs/release-notes/v{입력 versionName}-b{입력 versionCode}-{YYYY-MM-DD}/`
2. summary.md 의 "대상 빌드" 메타데이터

**파일 값과 입력 값이 다르면 어떻게 처리하나**

| 상황 | 동작 |
|------|------|
| 입력 버전 == 파일 3곳 값 모두 일치 | 정상 진행 |
| 입력 버전이 파일 값보다 큼 (bump 예정인 경우) | 진행. summary.md 에 "파일은 아직 bump 안 됨. 본 노트는 `{입력 버전}` 기준 초안" 명시 |
| 입력 버전이 파일 값과 다른데 작거나 형식 어긋남 | 사용자에게 보고 후 중단 |
| 입력 버전 == 가장 최근 태그 | "이미 릴리즈된 버전입니다. 같은 폴더에 덮어쓸까요, 새 폴더를 만들까요?" 확인 |

**이전 빌드 베이스라인을 함께 지정하고 싶을 때**

`출시 노트 작성 v1.0.14_20 since v1.0.13_19` 형태로 두 버전을 주면, 후자를 비교 기준으로 사용. 미지정 시 가장 최근 태그를 자동 선택(기본 동작).

**입력이 아예 없으면**

기본 동작: 파일 3곳에서 현재 버전을 읽고, 가장 최근 태그를 비교 기준으로 사용. 이때 파일 값 == 최근 태그면 위의 "호출 시점" 규칙대로 사용자 확인 후 중단.

## 산출물 (필수)

`docs/release-notes/v{versionName}-b{versionCode}-{YYYY-MM-DD}/` 폴더를 만들고 아래 3개 파일을 작성한다.

폴더명의 `{YYYY-MM-DD}` 규칙:
- 대상 버전이 아직 태그되지 않음 → **작성일(오늘)**
- 대상 버전이 이미 태그됨 (소급 작성) → **그 태그의 commit 날짜** (`git log -1 --format=%cs v{ver}_{code}`)

### 폴더 보관 규칙 (최신 1개만 최상위)

**불변 조건**: `docs/release-notes/` 최상위에는 **최신 버전 폴더 1개**와 `old/` 디렉터리만 존재한다. 과거 버전 폴더는 모두 `docs/release-notes/old/` 아래에 둔다.

- **대상 버전 ≥ 기존 최상위 버전** (일반 케이스) → 새 폴더를 최상위에 작성하고, 작성 완료 후 **마지막 단계**에서 다른 최상위 `v*` 폴더를 모두 `old/` 로 이동한다 (`old/` 없으면 생성, tracked 폴더는 `git mv` 사용). 이동을 마지막에 하는 이유: 5단계 톤 참고 시 직전 노트가 아직 최상위에 있어야 한다.
- **대상 버전 < 기존 최상위 버전** (소급 작성) → 새 폴더를 **`docs/release-notes/old/` 에 직접 작성**하고, 이동(sweep)은 하지 않는다 — 최신 노트가 잘못 밀려나는 것을 방지.
- 같은 버전 폴더 재호출(in-place 수정)은 폴더 위치를 바꾸지 않는다.


1. **`app-store-ko.md`** — Apple App Store Connect "이번 버전의 새로운 기능" 입력용
   - 최대 4000자 (한국어 기준)
   - 평문(plain text). 마크다운 헤더/볼드 사용 금지. 항목은 `• ` 또는 `- ` 불릿만 허용
   - 첫 줄은 한 호흡으로 읽히는 한 줄 헤드라인(40자 내외 — 모바일 1줄에 안 잘리는 정도), 빈 줄, 그 다음 불릿 목록
2. **`play-store-ko.md`** — Google Play Console "변경 사항(What's new)" 입력용
   - **최대 500자** (필수 준수 — 초과 시 콘솔에서 거부됨)
   - 평문. 불릿 기호는 `- ` 또는 `· ` 권장
   - 가장 임팩트 있는 3~5개 항목만 남기고 압축
3. **`summary.md`** — 내부 정리용 (스토어에 올리지 않음). 아래 5개 섹션을 이 순서로 작성한다.

   ```markdown
   # 출시 노트 요약 — v{name}_{code}
   > 작성일: YYYY-MM-DD
   > 비교 기준: 직전 빌드 태그 (날짜)
   > 대상 빌드: v{name}_{code} (상태 — tagged / 준비 중 / dirty tree 포함 초안)

   ## Git 로그 ({이전 태그}..{상한}, --no-merges)
   | 해시 | 날짜 | 메시지 |

   ## 동기간 issue-history 항목
   - 파일명 — 한 줄 요약

   ## 분류표
   | 라벨 | 항목 | 출시 노트 반영 |

   ## 검증 결과
   - app-store-{locale}.md: NNN자 / 4000자 한도
   - play-store-{locale}.md: NNN자 / 500자 한도
   - INTERNAL/식별자/버전 일치 등 체크리스트 결과

   ## 배포 체크리스트 (출시 노트 외 운영 작업 — 6.5 단계)
   - DB 마이그레이션: 필요 / 불필요 (필요 시 신규 SQL 파일명 + "BE 배포 전 `supabase db push --linked` 선행")
   - BE 배포: 필요 / 불필요 (사유)
   - MIN_SUPPORTED_VERSION: 현재값 `{값 또는 빈 값(OFF)}` — 변경 검토 필요 / 불필요 (사유)
   - FE 스토어 제출: 필요 / 불필요(BE-only)
   - **실행 순서**: 마이그레이션 → BE 배포(+ env 변경) → 스토어 제출

   ## 다음 빌드를 위한 메모
   - (미해결, 누락 가능 항목, 다음 릴리즈로 미룬 작업)
   ```

### 파일명의 로케일 코드 규칙

- 디폴트는 `ko` — 본 스킬의 기본 가정 6에 따라 다른 명시가 없으면 한국어판 1개만 작성한다.
- 사용자가 추가 언어를 요청하면 ISO 639-1 2자리로 파일 추가: `app-store-en.md`, `play-store-ja.md` 등.
- 지역 변형이 꼭 필요한 경우(영국 영어 vs 미국 영어 구분)에만 `en-GB` 처럼 풀 로케일 사용. 일반적인 케이스는 2자리로 유지.

### 이 스킬이 다루지 않는 항목

다음은 스토어 등록 시 필요하지만 본 스킬 범위 밖이다 — 별도 작업으로 진행:

- App Store **Promotional Text** (170자, 심사 없이 수시 변경 가능)
- App Store **Description / Keywords / Subtitle** 등 메타데이터
- Play Console **앱 설명 / 짧은 설명 / 그래픽 자산**

요청 시 별도 호출에서 다룬다 — 자동 포함 금지.

## 워크플로

### 1. 사전 검사 + 버전 메타데이터 수집

**1-a. 기본 가정 충족 확인**

위 "기본 가정" 6개를 사전 점검한다. 가장 빠른 검사 — `make version` 이 동작하고 `docs/release-notes/` 경로 작성 가능 여부 확인. 가정 위반 시 어떤 가정이 깨졌는지 명시하고 중단.

**1-b. 작업 트리 청결 확인**

```sh
git status --porcelain
```

출력이 비어 있지 않다면 (untracked/unstaged 변경 존재) 사용자에게 보고 후 중단. `..HEAD` 비교가 누락된 변경을 포착하지 못해 노트가 실제와 어긋날 수 있다. 사용자가 "현재 작업 트리 포함" 명시 시 진행하되 summary.md 에 "dirty tree 포함 초안" 표시.

**1-c. 버전 메타데이터 수집 (FE 3곳)**

다음을 모두 읽어 현재 버전을 확정한다.

- `fe/package.json` → `version` (= versionName 후보)
- `fe/android/app/build.gradle` → `versionCode`, `versionName`
- `fe/ios/App/App.xcodeproj/project.pbxproj` → `MARKETING_VERSION`, `CURRENT_PROJECT_VERSION`

세 곳의 marketing version (= versionName) 이 모두 일치하고, Android `versionCode` 와 iOS `CURRENT_PROJECT_VERSION` 이 동일해야 한다. 어긋나면 사용자에게 보고 후 중단. `make version` 출력을 그대로 보고해도 됨. **`be/pyproject.toml` 의 버전은 독립(CalVer)이므로 비교하지 않는다 — FE 버전과 다른 것이 정상.**

### 2. 이전 빌드 식별

```sh
git tag --sort=-creatordate | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+[_+][0-9]+$' | head -10
```

기본은 가장 최근 태그(예: `v1.0.13_19`)를 "이전 빌드"로 잡는다. 단, hotfix 가 늦게 태깅돼 `creatordate` 순서가 의도와 어긋날 수 있으므로 다음을 검증:

- 상위 5개 후보를 사용자가 입력한 대상 버전과 비교 — 대상보다 작은 가장 큰 버전을 선택 (versionCode 정수 비교 우선)
- 후보 간 versionCode 순서와 `creatordate` 순서가 일치하지 않으면 사용자에게 한 줄 보고: "최근 태그 정렬에 의문 있음 — `vA_a` (날짜 X) vs `vB_b` (날짜 Y). `since v...` 로 명시 권장"

그 태그가 입력 버전과 같다면 → "이미 릴리즈된 버전입니다. 같은 폴더에 덮어쓸까요, 새 폴더를 만들까요?" (위 "입력 파라미터" 표 규칙).

태그가 전혀 없는 초도 출시면 `summary.md` 에 "초도 출시 (이전 빌드 없음)" 로 기록하고 `develop` 시작점부터 누적.

### 3. 변경 원문 수집

비교 상한(upper bound)을 결정한다.

- 대상 버전이 **아직 태그되지 않음** (현재 릴리즈 준비 중) → 상한 = `HEAD`
- 대상 버전이 **이미 태그됨** (과거 버전 소급 작성) → 상한 = 해당 태그 (`v{ver}_{code}`)

```sh
PREV={이전 태그}
UPPER={HEAD 또는 v{대상버전}_{대상코드}}
git log --no-merges --pretty=format:'%h%x09%ad%x09%s' --date=short ${PREV}..${UPPER}
git diff --stat ${PREV}..${UPPER} -- fe/ be/ supabase/ docs/
```

> **스코프 주의**: `supabase/` 를 반드시 포함한다 (마이그레이션이 리포 루트에 있어 `-- fe/ be/ docs/` 만으로는 항상 누락된다). 6.5 단계 배포 영향 분석이 이 출력에 의존한다.

추가로:
- `docs/issue-history/` 에서 `${PREV}` 태그 날짜 이후 ~ `${UPPER}` 의 커밋 날짜 사이에 작성된 파일 목록
- 각 spec 파일의 첫 문단(요약)만 발췌
- 신규 마이그레이션 파일 (6.5 단계용):
  ```sh
  git diff --name-status ${PREV}..${UPPER} -- supabase/migrations/
  ```

### 4. 분류 — 사용자 가시 vs 내부

각 커밋/spec 을 다음 4분류로 라벨링:

| 라벨 | 의미 | 출시 노트 포함? |
|------|------|--------------|
| **NEW** | 새 기능, 새 화면, 신규 사용자 액션 | ✓ |
| **IMPROVE** | 기존 기능의 사용성/시각/속도 개선 | ✓ |
| **FIX** | 사용자가 마주칠 수 있었던 버그 수정 | ✓ |
| **INTERNAL** | 리팩토링/테스트/문서/CI/번들 정리/디펜던시 | ✗ (요약에만) |

판별 휴리스틱 (도메인 중립):

- `refactor:`, `chore:`, `test:`, `docs:`, `ci:`, `build:` prefix → **INTERNAL**
- `feat(fe):`, `feat(be):` → 사용자 동선 영향 시 **NEW/IMPROVE**, 인프라성이면 **INTERNAL**
- `fix(fe):`, `fix(be):` → 사용자 가시 증상이면 **FIX**, 빌드/타입 오류면 **INTERNAL**
- 프로젝트의 **주요 화면/플로우 이름** (예: 로그인, 메인, 결제, 설정, 알림 등 — 이전 출시 노트나 `docs/issue-history/` 의 화면명에서 자동 수집)이 커밋 메시지에 언급되면 거의 항상 **NEW/IMPROVE/FIX**

백엔드(be/) 변경의 사용자 가시성 판단 — **핵심 질문 하나**:

> "이 변경 때문에 사용자가 받는 알림/메시지/응답/화면 결과가 달라지는가?"

- YES → **가시** (NEW/IMPROVE/FIX)
   - 주요 사용자 응답 동작(메시지 발송, 알림, 푸시) 의 시각·내용·동작 변경
   - 인증/로그인 흐름
   - 사용자 데이터 응답 형식 변화로 화면이 달라지는 경우
- NO → **내부** (INTERNAL)
   - 마이그레이션, 인덱스/성능 튜닝(사용자 체감 없는)
   - 테스트, 의존성 갱신, 모니터링/로깅
   - 스케줄러 내부 리팩토링, OpenAPI 스키마 정리만 한 경우

> **BE 변경의 배포 시점 주의**: BE 는 main push 시 Coolify 로 즉시 배포되므로, 이전 FE 태그 이후의 be/ 변경은 이번 앱 빌드가 스토어에 나가기 전에 이미 라이브일 수 있다. 그래도 BE 단독 배포는 스토어 노트가 없었으므로, 사용자 가시(NEW/IMPROVE/FIX) 판정이면 이번 노트에 포함한다. 단, 직전 FE 릴리즈 노트에 이미 실린 항목은 제외.

모호 처리:
- 모호 항목이 발생하면 **즉시 묻지 말고** 분류를 잠정 라벨(예: `IMPROVE?`)로 진행
- 모든 커밋 분류가 끝난 뒤 잠정 항목을 한 번에 묶어 사용자에게 일괄 확인 — 호출당 사용자 질문 1회로 제한
- 잠정 항목이 0개면 확인 없이 진행

### 5. 문구 작성 원칙

**톤 — 프로젝트 컨벤션 따르기**

- **우선순위 1**: 같은 프로젝트의 **이전 출시 노트** (`docs/release-notes/` 최상위의 직전 폴더 — 이동 전이므로 아직 최상위에 있음. 없으면 `docs/release-notes/old/` 의 최신 폴더) 가 있으면 그 톤·문장 길이·인사말 패턴을 그대로 따른다.
- **우선순위 2**: 이전 노트가 없으면 프로젝트의 **앱 내 사용자 텍스트** (예: 화면 안내 문구, 토스트 메시지) 톤을 참고한다.
- **우선순위 3**: 추정이 어려우면 **정중체** ("~했어요", "~해요") 를 기본값으로 사용한다 — 한국어 모바일 앱에서 가장 안전한 톤.

**공통 원칙**

- 과장 금지("완전히 새로워진", "혁신적인" 금지)
- 마케팅 카피보다는 변경 사항 안내. 단, 한 줄 헤드라인은 사용자가 받게 될 가치를 표현

**금지**

- 내부 식별자 노출 금지 (`F1`, `S2`, `feature/...`, 커밋 해시, PR 번호)
- 영문 약어 남발 금지. 부득이하면 한국어 병기 (예: "푸시 알림")
- "버그 수정 및 안정성 개선" 같은 무내용 한 줄로 끝내지 말 것. 최소 어떤 영역의 수정인지 명시

**구조 예시 (app-store-ko.md)**

```
{프로젝트의 핵심 가치를 짧게 — 한 호흡에 읽히는 한 줄 헤드라인}

새로워진 점
• (NEW 항목 1)
• (NEW 항목 2)

개선된 점
• (IMPROVE 항목 1)
• (IMPROVE 항목 2)

해결된 문제
• (FIX 항목 1)

소중한 의견을 보내주세요. 더 나은 앱으로 보답하겠습니다.
```

**Play 500자 제한 대응**

- 섹션 헤더("새로워진 점" 등) 빼고 평문 불릿만
- 동일 카테고리 항목은 한 줄로 묶기
- 마지막 인사말 1줄 정도까지 허용

### 6. 검증

작성 후 다음을 확인하고 본문 끝에 결과를 보고한다.

- [ ] `app-store-ko.md` ≤ 4000자 (헤드라인·인사말 포함 본문 전체 기준)
- [ ] `play-store-ko.md` ≤ 500자 (개행 포함 본문 전체 기준)
- [ ] 글자 수는 반드시 UTF-8 로케일에서 `wc -m` 으로 측정 — 멀티바이트 한글이 1글자로 세어져야 함. macOS 기본 `C` 로케일이면 한글 1자가 3으로 세어진다
- [ ] 초과 시 다시 줄이고 재측정
- [ ] 내부 식별자/커밋 해시/PR 번호 없음
- [ ] INTERNAL 항목이 본문에 섞이지 않았음
- [ ] 대상 버전(versionName/versionCode)이 폴더명·summary.md·양쪽 노트 본문에 모두 동일하게 반영됨

`wc -m` 측정 예 (로케일 강제):

```sh
LC_ALL=en_US.UTF-8 wc -m docs/release-notes/v{ver}-b{code}-{날짜}/play-store-ko.md
LC_ALL=en_US.UTF-8 wc -m docs/release-notes/v{ver}-b{code}-{날짜}/app-store-ko.md
```

(`ko_KR.UTF-8` 도 동일하게 동작. 핵심은 UTF-8 로케일을 명시하는 것.)

### 6.5. 배포 영향 분석 (출시 노트 외 — 사용자에게 반드시 보고)

출시 노트 본문과 별개로, **이번 빌드를 실제로 내보낼 때 필요한 운영 작업**을 3단계에서 수집한 diff 로 판정해 사용자에게 알린다. 코드/설정은 변경하지 않는다 — 판정과 안내만 한다.

세 항목은 독립적이지 않다. **실행 순서가 곧 의존 관계**이므로 아래 순서대로 판정·보고한다.

**(1) DB 마이그레이션 — 가장 위험한 선행 단계**

`git diff --name-status ${PREV}..${UPPER} -- supabase/migrations/` 결과로 판정:

- 신규(`A`)/수정(`M`) SQL 파일이 **있으면 → "마이그레이션 필요"**. 파일명을 나열하고, **BE 배포보다 먼저** 운영 DB 에 `supabase db push --linked` 로 적용해야 함을 강조한다 (신규 BE 코드가 새 스키마를 전제하므로, 순서가 뒤바뀌면 운영 500).
- 없으면 → "마이그레이션 불필요".

**(2) BE 배포**

`${PREV}..${UPPER}` diff 에 `be/` 변경이 있으면 판정:

- `be/app/`, `be/pyproject.toml`, `be/Dockerfile`, `be/.env.production` 등 런타임/의존성/설정 변경 → **"BE 재배포 필요"**.
- `be/tests/` 또는 `*.md` 만 변경 → 배포 불필요(요약에만 기록).
- 마이그레이션이 필요한 경우 **"마이그레이션 적용 후 BE 배포"** 로 순서를 함께 적는다.

**(3) MIN_SUPPORTED_VERSION (강제 업데이트 게이트) — 자동 판정하지 말고 판단을 요청**

`be/.env.production` 의 `MIN_SUPPORTED_VERSION` 현재 커밋된 값을 읽어 게이트 상태(빈 값 = OFF)를 먼저 보여준다. 그다음 breaking-change 신호 유무를 휴리스틱으로 제시하되 **자동으로 결론내지 않는다** — 최종 판단은 사용자가 한다.

- 신호 예: API 응답 필수 필드 추가/제거, 엔드포인트 제거·경로 변경, 구버전 클라이언트가 깨지는 스키마 변경.
- 신호가 보이면: "구버전 앱이 이번 빌드의 BE 와 호환되지 않으면 `MIN_SUPPORTED_VERSION` 을 `{새 versionName}` 으로 올릴지 검토하세요" 로 안내.
- **MIN 을 올리기로 하면 그 자체가 `be/.env.production` 변경 → BE 재배포를 수반**한다는 점을 연결해 적는다.
- 신호가 없으면: "MIN_SUPPORTED_VERSION 변경 불필요 (현재값 `{값 또는 빈 값(OFF)}` 유지)".

**(4) FE 스토어 제출**

`fe/` 변경 유무로 판정. FE 는 Capacitor 네이티브 앱이라 "배포" = 새 빌드 + App Store/Play 제출이고, 출시 노트를 쓰는 행위 자체와 거의 동치라 대부분 "필요"다. 따라서 유용한 출력은 **음성 케이스를 짚어주는 것**:

- `fe/` 변경 **없음** (BE-only 빌드) → **"스토어 제출 불필요 — BE 배포만으로 반영됨"** 을 명시.
- `fe/` 변경 있음 → "새 앱 빌드 + 스토어 제출 필요" (versionCode bump 가 이를 전제).

### 6.7. 이전 폴더 보관 처리

작성·검증이 모두 끝난 뒤, "폴더 보관 규칙"에 따라 기존 최상위 `v*` 폴더를 `docs/release-notes/old/` 로 이동한다 (소급 작성 모드면 생략). 이동한 폴더 목록은 7단계 보고에 포함.

### 7. 사용자 보고 + 검토 루프

**최초 작성 직후 보고 형식** — 대화창에 아래만 출력. 전체 본문은 파일로만 저장 (길어서 가독성 저해).

```
폴더: docs/release-notes/v{ver}-b{code}-{날짜}/
old/ 이동: (이동한 이전 버전 폴더 목록, 없으면 "없음")
글자 수: app-store-ko.md NNN / 4000, play-store-ko.md NNN / 500
분류: NEW n · IMPROVE n · FIX n · INTERNAL n (스토어 본문에서 제외)
잠정 분류 항목: (있으면 리스트, 없으면 "없음")

배포 체크리스트 (실행 순서대로):
1. DB 마이그레이션: 필요(신규 SQL N개 → BE 배포 전 `supabase db push --linked`) / 불필요
2. BE 배포: 필요(사유) / 불필요
3. MIN_SUPPORTED_VERSION: 현재 `{값 또는 OFF}` — 변경 검토 필요(사유) / 불필요
4. FE 스토어 제출: 필요 / 불필요(BE-only 빌드)

다음 작업:
- 표현/항목 조정이 필요하면 "이 부분을 ~로 바꿔줘" 형태로 알려주세요 → 같은 폴더 in-place 수정
- 그대로 OK 면 release 브랜치에 commit 후 PR 본문에도 첨부 권장 (아래 참고)
```

**PR 본문 첨부 권장 (Git Flow 6단계 보조)**

`release/*` → `main` PR 작성 시, PR description 에 다음 두 가지를 붙이면 코드 리뷰어가 변경 범위와 사용자 영향도를 한눈에 본다:

1. `summary.md` 의 "분류표" 섹션 (마크다운 표 그대로 복사)
2. `app-store-ko.md` 본문 (사용자에게 어떻게 전달되는지 미리 보기)

스킬은 PR 을 자동 생성하지 않는다 — 사용자가 직접 `gh pr create` 시 위 두 블록을 본문에 포함시키도록 안내만 한다.

## 재호출 시 행동

- 같은 버전 폴더가 이미 있고 사용자가 "다듬어줘", "문구 바꿔줘" 요청 → 같은 폴더의 파일을 in-place 수정
- "영문판도 만들어줘" 요청 → `app-store-en.md` / `play-store-en.md` 추가 작성 (한국어 원문 의미 유지, 평문 영문, 같은 글자 수 제한)
- "이전 버전 정리 누락" / "v1.0.x_y 노트 만들어줘" 요청 → 소급 작성 모드. 대상 태그를 입력 파라미터로 받고, 비교 기준은 그 직전 태그(자동 검색) 또는 `since v...` 로 명시. 비교 상한은 HEAD 가 아닌 대상 태그, 폴더 날짜는 대상 태그의 commit 날짜를 사용. 대상 버전이 현재 최상위 버전보다 오래됐으면 폴더는 `docs/release-notes/old/` 에 직접 작성 (위 "폴더 보관 규칙" 참고). 이미 출시되어 입력란이 닫힌 버전이라도 사후 정리 차원에서 의미 있음 — summary.md 의 분류표가 다음 릴리즈 변경 추적에 도움이 됨.

## 한계

- 본 스킬은 코드를 변경하거나 버전을 올리지 않는다. 버전 bump 와 태그 생성은 사용자가 직접 수행.
- "이번 빌드"의 정의가 모호하면(태그 없음, 작업 브랜치) 사용자에게 확인 후 진행.
- be/ 와 fe/ 가 같은 빌드 안에서 함께 변경됐어도 노트는 폴더 하나에 모은다 — 백엔드 단독 배포 노트가 필요하면 별도 호출.
- 노트 본문은 사실 정리 + 톤 가이드를 따른 초안. **디자인/마케팅/법무 검토를 대체하지 않음** — 캐치프레이즈·키워드·법적 표현이 들어가야 하는 빌드라면 별도 검토 필수.
- 한국어 외 다국어 노트는 별도 호출이 필요. 자동 번역하지 않음 (어색한 번역으로 심사 영향 가능).
- App Store Connect Promotional Text / Description / Keywords, Play Console 앱 설명 등 비-What's New 입력란은 본 스킬 범위 밖 (위 "이 스킬이 다루지 않는 항목" 참고).
- 본 스킬은 "기본 가정" 6개를 만족하는 프로젝트 전용이다. 다른 빌드 시스템·브랜치 전략·문서 구조의 프로젝트에서는 fork 후 가정을 갱신할 것.
