---
name: spec-finish
description: 현재 feature 작업을 마무리한다. docs 검토·업데이트 → spec-current.md 완료 처리 후 spec-history 이동 → develop merge 및 브랜치 정리. "스펙 마무리", "작업 마무리", "spec-finish", "feature 마무리" 요청 시 사용.
---

# spec-finish

현재 feature 작업을 마무리합니다.
docs 파일 검토 및 업데이트 → spec-current.md 완료 처리 후 spec-history 이동 → develop으로 merge 후 브랜치 정리.

## 실행 단계

### 1단계 — 현재 상태 파악

다음을 동시에 실행합니다:

1. `git branch --show-current` — 현재 브랜치명 확인 (base 브랜치가 아닌지 확인)
2. `docs/spec-current.md` 읽기 — 기능명, 구현 체크리스트 파악
3. `git log develop..HEAD --oneline` — 완료된 커밋 목록 확인

현재 브랜치가 `main`, `develop`, `master` 중 하나이면 **중단**:
```
⚠️ 현재 브랜치가 <브랜치명>입니다.
spec-finish는 feature 브랜치에서 실행해야 합니다.
```

`spec-current.md`가 비어 있거나 플레이스홀더이면 **중단**:
```
⚠️ 진행 중인 작업이 없습니다.
```

---

### 2단계 — docs 파일 검토 및 업데이트

`docs/decisions.md`, `docs/roadmap.md`와 작업 후보 저장소를 읽고 이번 feature와 관련해 추가할 내용을 검토합니다.

**작업 후보 저장소 판별:** `docs/backlog.md`가 있으면 backlog 모드, 없으면 GitHub 이슈 모드(`gh issue list --state open --limit 200`)로 진행합니다.

**검토 기준:**

**backlog.md / GitHub 이슈**

- spec-current.md "우려사항/리스크", "TODO" 섹션에서 아직 미등록된 후속 작업이 있는지 확인
- 구현 중 발생한 기술 부채, 미완성 항목 중 기록이 필요한 것
- (이슈 모드) 이번 feature가 해결한 이슈 확인 — spec-current.md 의 `Issue: #N` 또는 `gh issue list --search <키워드>`

**decisions.md**

- 이번 feature에서 내린 주요 기술 결정이 기록되지 않은 게 있는지 확인
  - 예: 컴포넌트 API 설계 선택, 의도적으로 선택한 트레이드오프
  - 기준: "왜 이렇게 했지?"를 나중에 다시 물을 만한 결정
- 추가 시 형식:

  ```
  ## YYYY-MM-DD — 결정명

  **맥락:** ...
  **결정:** ...
  **이유:** ...
  **트레이드오프:** ...
  ```

**roadmap.md**

- 이번 feature 완료로 체크하거나 상태를 변경해야 할 항목이 있는지 확인

**검토 후 AskUserQuestion으로 사용자 확인을 받습니다:**

추가할 내용이 있는 파일마다 구체적인 변경 내용을 옵션에 포함합니다:

```
header: "문서 업데이트"
question: "이번 feature 완료 후 다음 문서 업데이트를 제안합니다. 적용할 항목을 선택하세요."
multiSelect: true
options:
  - label: "[backlog] <항목명>", description: "추가할 내용 한 줄 요약"  (backlog 모드, 추가할 내용이 있을 때만)
  - label: "[issue 생성] <제목>", description: "생성할 이슈 한 줄 요약 + 라벨"  (이슈 모드, 새 후속 작업이 있을 때만)
  - label: "[issue 닫기] #N <제목>", description: "이번 feature로 해결 — 완료 댓글 후 close"  (이슈 모드, 해결한 이슈가 있을 때만)
  - label: "[decisions] <결정명>", description: "추가할 내용 한 줄 요약"  (추가할 내용이 있을 때만)
  - label: "[roadmap] <항목명>", description: "변경할 내용 한 줄 요약"  (변경할 내용이 있을 때만)
  - label: "[스킵] 문서 변경 없음", description: "모든 docs 파일 수정 건너뜀"
```

추가할 내용이 없는 파일은 옵션에 포함하지 않습니다.
추가할 내용이 아무것도 없으면 AskUserQuestion 없이 "docs 파일에 추가할 내용 없음"을 출력하고 3단계로 넘어갑니다.

**사용자가 선택한 항목만 수정합니다.** 수정이 발생한 파일이 있으면 한 번에 커밋합니다:

```bash
git add docs/decisions.md docs/roadmap.md
[ -f docs/backlog.md ] && git add docs/backlog.md
git commit -m "docs: feature 완료 후 문서 업데이트"
```

이슈 모드에서 선택된 이슈 항목은 `gh issue create --title ... --body-file ... --label ...` / `gh issue close <N> --comment "<브랜치·spec-history 파일명> 로 완료"` 로 처리합니다(커밋 대상 아님).

(선택 항목 없거나 "[스킵]" 선택 시 커밋 건너뜀)

---

### 3단계 — spec-current.md 업데이트

`docs/spec-current.md`를 편집합니다:

1. 구현 체크리스트의 모든 `- [ ]` 항목을 `- [x]`로 변경
2. QA 체크리스트가 있으면 완료된 항목 `- [x]`로 변경 (미완료 항목은 그대로 유지)
3. 파일 맨 위에 완료 날짜 한 줄 추가:
   ```
   > 완료: YYYY-MM-DD
   ```

---

### 4단계 — spec-current.md → spec-history 이동

1. `date +%Y-%m-%d` 로 오늘 날짜 확인
2. spec-current.md 제목(H1)에서 기능명 추출 → kebab-case로 변환
   - 예: "탭 타이틀 영역 통일 (Page Header Unification)" → `unify-page-header`
   - 영문이 있으면 영문 우선, 한글만 있으면 의미 기반 영문 약어 사용
3. `docs/spec-history/` 디렉터리가 없으면 생성:
   ```bash
   mkdir -p docs/spec-history
   ```
4. `git mv docs/spec-current.md docs/spec-history/YYYY-MM-DD-기능명.md` 실행
5. `docs/spec-current.md` 를 빈 플레이스홀더로 재생성:

   ```markdown
   # 현재 작업 사양

   다음 작업이 시작되면 이 파일을 업데이트합니다.
   ```

6. 커밋:
   ```bash
   git add docs/spec-history/ docs/spec-current.md
   git commit -m "docs: spec-current → spec-history/YYYY-MM-DD-기능명.md 이동"
   ```

---

### 5단계 — feature 종료

AskUserQuestion으로 브랜치 처리 방식을 묻습니다:

```
header: "브랜치 처리"
question: "feature 브랜치를 develop에 merge하고 삭제하시겠습니까?"
options:
  A) develop에 merge 후 브랜치 삭제
  B) 브랜치 유지 — 나중에 직접 처리
```

#### 5-A: 환경 감지

먼저 현재 위치가 메인 repo인지 worktree인지 판별하고, worktree이면 spec-start에서 저장한 시작 브랜치를 읽어옵니다.

```bash
BRANCH=$(git branch --show-current)
GIT_DIR=$(git rev-parse --git-dir)
COMMON_DIR=$(git rev-parse --git-common-dir)
ORIGIN_BRANCH=""
IS_WORKTREE=0
if [ "$GIT_DIR" != "$COMMON_DIR" ]; then
  IS_WORKTREE=1
  if [ -f "$GIT_DIR/spec-start-origin-branch" ]; then
    ORIGIN_BRANCH=$(cat "$GIT_DIR/spec-start-origin-branch")
  fi
fi
```

- `IS_WORKTREE=0` → 메인 repo. **5-B (메인 repo 흐름)** 으로 진행 (기존 동작 그대로).
- `IS_WORKTREE=1` 그리고 `ORIGIN_BRANCH` 있음 → **5-C (worktree 흐름)** 으로 진행.
- `IS_WORKTREE=1` 그리고 `ORIGIN_BRANCH` 비어 있음 → spec-start 이전에 시작된 진행 중 작업으로 간주. **5-B (기존 흐름)** 로 fallback (기존과 동일하게 동작).

---

#### 5-B: 메인 repo 흐름 (기존 동작 그대로)

**A 선택 시 — merge + 브랜치 삭제:**

```bash
git checkout develop
git merge --no-ff "$BRANCH" -m "feat: merge $BRANCH into develop"
git branch -d "$BRANCH"
```

`git checkout develop` 실패 시 (다른 worktree가 `develop`을 점유 중인 경우 등):

```
⚠️ develop을 체크아웃할 수 없습니다.
develop이 다른 worktree에서 점유 중일 수 있습니다.
develop을 체크아웃할 수 있는 위치(보통 메인 repo)에서 다시 실행하세요.
```

출력 후 중단합니다.

**B 선택 시 — 브랜치 유지:**

```bash
git checkout develop
```

```
feature 브랜치를 유지합니다.
  브랜치: <BRANCH>

나중에 직접 merge로 종료하세요.
```

---

#### 5-C: worktree 흐름 (시작 브랜치로 복귀)

worktree에서는 `develop`을 직접 체크아웃할 수 없습니다 (메인 repo에서 점유 중일 가능성). 따라서 **자동 fast-forward merge를 시도**하고, 실패하면 안내 메시지를 출력한 뒤 시작 브랜치로 복귀합니다. 어느 경우든 worktree 디렉토리 자체는 유지됩니다.

**참고 — 메인 repo 흐름과의 차이:**
- 메인 repo(5-B)는 `git merge --no-ff`로 **merge commit을 생성**합니다.
- worktree(5-C)는 `git fetch . X:develop`으로 **fast-forward**만 가능합니다 (develop이 어디에도 체크아웃되지 않은 경우에 한해 성공). 메인 repo가 develop을 점유 중이면 자동 merge가 거부되며, 일반적인 워크플로우에서는 이 케이스가 자주 발생합니다. 이때는 fallback 안내 메시지가 출력되고 사용자가 메인 repo에서 `--no-ff` merge를 직접 실행하면 됩니다.

**A 선택 시 — merge 시도 후 시작 브랜치로 복귀:**

```bash
# 1) develop으로 fast-forward merge 시도 (develop이 어디에도 체크아웃 안 된 경우에만 성공)
if git fetch . "$BRANCH:develop" 2>/dev/null; then
  # 성공: develop ref가 갱신됨 (= feature가 develop에 fast-forward로 포함됨)
  git checkout "$ORIGIN_BRANCH"
  # 시작 브랜치를 최신 develop과 동기화 (worktree 시작 브랜치 = 최신 develop 원칙)
  git merge --ff-only develop 2>/dev/null || echo "⚠️ 시작 브랜치를 develop으로 fast-forward할 수 없습니다."
  # 시작 브랜치는 feature 커밋을 포함하지 않으므로 `-d`는 "not fully merged"로 거부됨.
  # 직전 fetch 성공으로 develop에 안전하게 들어간 것이 보장되므로 `-D`로 삭제한다.
  git branch -D "$BRANCH"
  rm -f "$GIT_DIR/spec-start-origin-branch"
  MERGE_RESULT="merged"
else
  # 실패: develop이 다른 worktree에서 점유 중이거나 fast-forward 불가
  git checkout "$ORIGIN_BRANCH"
  # 시작 브랜치를 최신 develop과 동기화 (메인 worktree에서 develop이 진행됐다면 따라잡음)
  git merge --ff-only develop 2>/dev/null || echo "⚠️ 시작 브랜치를 develop으로 fast-forward할 수 없습니다."
  rm -f "$GIT_DIR/spec-start-origin-branch"
  MERGE_RESULT="pending"
fi
```

`git checkout "$ORIGIN_BRANCH"` 실패 시 (시작 브랜치도 다른 곳에서 점유 등 비정상 상황):

```
⚠️ 시작 브랜치 <ORIGIN_BRANCH>로 복귀할 수 없습니다.
현재 브랜치: <BRANCH>
수동으로 정리해주세요.
```

출력 후 중단합니다 (feature 브랜치와 origin-branch 파일은 보존).

**`MERGE_RESULT="merged"` 출력:**

```
✅ <BRANCH>를 develop에 merge하고 삭제했습니다.
   현재 worktree 브랜치: <ORIGIN_BRANCH>
```

**`MERGE_RESULT="pending"` 출력:**

```
⚠️ develop이 다른 worktree에서 점유 중이거나 fast-forward 불가하여 자동 merge가 불가능합니다.
   feature 브랜치 <BRANCH>는 보존되었습니다.
   현재 worktree 브랜치: <ORIGIN_BRANCH>

   develop을 체크아웃할 수 있는 위치(보통 메인 repo)에서 다음을 실행하세요:
     git checkout develop
     git merge --no-ff <BRANCH> -m "feat: merge <BRANCH> into develop"
     git branch -d <BRANCH>
```

**B 선택 시 — 브랜치 유지 + 시작 브랜치로 복귀:**

```bash
git checkout "$ORIGIN_BRANCH"
# 시작 브랜치를 최신 develop과 동기화
git merge --ff-only develop 2>/dev/null || echo "⚠️ 시작 브랜치를 develop으로 fast-forward할 수 없습니다."
rm -f "$GIT_DIR/spec-start-origin-branch"
```

```
feature 브랜치를 유지합니다.
  브랜치: <BRANCH>
  현재 worktree 브랜치: <ORIGIN_BRANCH>

나중에 직접 merge로 종료하세요.
```

---

## 주의 사항

- docs 파일 수정은 "추가할 내용이 있을 때만" 합니다. 없으면 수정 없이 넘어갑니다.
- spec-history 이동 시 `git mv`를 사용해 git 히스토리를 보존합니다.
- 커밋은 수정이 있는 단계에서만 실행합니다 (빈 커밋 금지).
- decisions.md에 기록할 결정이 없으면 파일을 수정하지 않습니다.
- 메인 repo에서 종료한 경우 최종 위치는 `develop` 브랜치입니다.
- worktree에서 종료한 경우 최종 위치는 spec-start 시점의 **시작 브랜치**(예: `worktree-session-1`)이며, worktree 디렉토리는 유지됩니다.
- worktree의 시작 브랜치는 종료 직전에 **최신 `develop`과 fast-forward 동기화**됩니다 (모든 분기 — A 성공/실패, B 모두). 시작 브랜치에 develop과 분기된 커밋이 있어 FF가 불가능한 경우에만 동기화를 건너뛰고 경고를 출력합니다.
- worktree 모드는 `<git-dir>/spec-start-origin-branch` 파일의 존재 여부로 판별합니다. 파일이 없으면 메인 repo 흐름(5-B)으로 fallback하므로, 이전 버전에서 시작된 진행 중 작업도 깨지지 않습니다.
