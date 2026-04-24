---
name: worktree-ship
description: Finalize a completed Claude Code auto-generated git worktree by renaming the worktree directory and branch from the random haikunator name (e.g. "busy-pike-f7d9fd") to a meaningful name, pushing to origin, and creating a pull request. Use this skill when the user has finished work inside a Claude Code-generated worktree (cwd under .claude/worktrees/ with a random haikunator directory name and claude/ prefixed branch) and wants to ship it — triggers include "워크트리 작업 끝", "worktree 정리하고 PR 올려줘", "finish this worktree", "이 워크트리 마무리해줘", "create PR for this worktree". The user may optionally pass (1) a naming hint as free-form text (focus area, ticket ID, preferred kebab-case name, or descriptive phrase — e.g. "chart-date-xaxis", "fix duplicate handling", "PROJ-123") and (2) a PR target branch; if no target branch is specified, the PR targets `staging` by default.
---

# worktree-ship

Claude Code 데스크탑의 "Worktree" 체크박스가 자동 생성한 worktree(경로가 `*/.claude/worktrees/<haikunator>/`, 브랜치가 `claude/<haikunator>` 형태)의 작업을 마무리한다. 의미 있는 이름으로 rename → origin 푸시 → PR 생성까지 한 번에 처리.

## 사용자 입력 파싱

스킬이 invoke되면 사용자 메시지에서 다음 두 가지 선택 파라미터를 추출한다:

- **naming hint** (free-form): "chart-date-xaxis", "fix 중복 처리", "PROJ-123 버그픽스" 같이 이름 결정에 참고할 힌트. 없으면 작업 내역(commit log + diff)에서 유추. 힌트에 네이밍 규칙 자체(예: "우리 팀은 `task/` prefix 씁니다")가 들어 있으면 [references/naming-guide.md](references/naming-guide.md)의 기본 규칙보다 **우선 적용**한다.
- **target branch**: "main에 PR 올려줘", "target: develop", "--base main" 등 명시 문구. 없으면 **`staging`**.

## 실행 순서

### 1. 사전 체크

```bash
pwd                                              # cwd가 worktree인지 확인
git status --porcelain                           # uncommitted 있으면 중단
git rev-list @{u}..HEAD 2>/dev/null | wc -l      # unpushed commit 수
```

**중단 조건**:
- cwd가 `*/.claude/worktrees/<name>/` 패턴에 맞지 않음 → "Claude Code worktree가 아닙니다"
- uncommitted changes 존재 → "먼저 commit하거나 stash하세요"
- base(target) branch와 HEAD가 동일 → "PR에 포함될 변경이 없습니다"

### 2. 작업 내역 파악

```bash
git log --oneline <target>..HEAD       # PR에 포함될 커밋들
git diff --stat <target>..HEAD         # 파일 요약
```

이 정보로 naming hint 없을 때 이름을 유추하고 PR body 초안도 작성.

### 3. 새 이름 결정

**명명 규칙** (자세한 규칙은 [references/naming-guide.md](references/naming-guide.md) 참조):

- **브랜치**: `<type>/<kebab-slug>` — type은 conventional commit prefix(`feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `ci`) 중 하나. slug는 2~5 단어 kebab-case. 예: `fix/chart-date-xaxis`, `feat/user-invite-modal`.
- **worktree 디렉토리**: slug 부분만. 예: `chart-date-xaxis`.
- 티켓 ID 힌트 있으면: `<type>/<TICKET>-<slug>` 허용 — 예: `fix/PROJ-123-chart-axis`.

**유추 로직**:
- 힌트 `"chart-date-xaxis"` + commit 대부분 `fix:` → `fix/chart-date-xaxis` / `chart-date-xaxis`
- 힌트 없음, 최신 commit이 `"feat: 사용자 초대 모달 추가"` → `feat/user-invite-modal` / `user-invite-modal`

사용자가 힌트 대신 **네이밍 규칙**을 알려준 경우(예: "type prefix 없이 써줘"), 그 규칙을 적용.

### 4. 사용자 confirm

제안 이름과 target branch를 보여주고 진행 여부를 묻는다. 자동 진행 금지 — rename은 되돌릴 수 있지만 UI 트래킹·dev server 등 부작용이 있다.

표시 형식:
```
제안:
  old worktree:   .claude/worktrees/busy-pike-f7d9fd
  new worktree:   .claude/worktrees/chart-date-xaxis
  old branch:     claude/busy-pike-f7d9fd
  new branch:     fix/chart-date-xaxis
  PR target:      staging
  PR title:       fix: 모든 highchart 타입에 날짜 X축 피벗 적용
진행할까요?
```

auto mode가 활성이고 사용자가 이미 명시적으로 마무리를 요청했다면 한 줄 요약 후 바로 진행해도 된다.

### 5. Rename 실행

**순서 중요** — 브랜치 먼저, worktree 나중. `git worktree move`는 cwd가 해당 worktree 내부이면 실패하거나 cwd가 invalid해지므로 메인 repo 경로에서 수행.

```bash
# 브랜치 rename (HEAD 기준, cwd 무관)
git branch -m <old-branch> <new-branch>

# 메인 repo 경로 파악 후 이동
MAIN=$(git worktree list --porcelain | awk '/^worktree /{print $2; exit}')
cd "$MAIN"
git worktree move <old-absolute-path> <new-absolute-path>
```

### 6. Push & PR 생성

```bash
cd <new-absolute-path>
git push -u origin <new-branch>

# target branch 결정: 사용자 지정 > 'staging'
TARGET="${USER_PROVIDED_TARGET:-staging}"

# target이 원격에 존재하는지 먼저 검증
git ls-remote --exit-code --heads origin "$TARGET" >/dev/null || echo "target $TARGET not found on origin"

gh pr create \
  --base "$TARGET" \
  --head "<new-branch>" \
  --title "<PR title>" \
  --body "$(cat <<'EOF'
## Summary
<1-3 bullets from commit log>

## Test plan
- [ ] <테스트 포인트>
EOF
)"
```

PR title은 최신 commit subject 기본, 여러 commit이 하나의 테마면 naming hint를 제목에 반영.

### 7. 완료 보고

- 새 worktree 경로, 새 브랜치, PR URL 출력
- dev server가 돌고 있었다면 경로 변경으로 **재시작 필요** 안내
- Claude Code 데스크탑 UI가 old path를 tracking 중이라면 **세션 재접속 필요**할 수 있음
- worktree 정리(`git worktree remove`)는 PR이 머지된 **후** 별도 수행 — 스킬이 선제적으로 remove하지 않는다

## 에러 처리

| 상황 | 대처 |
|---|---|
| `git push` 실패 (권한/네트워크) | 에러 그대로 표시, PR 단계 skip |
| 동일 이름 브랜치/디렉토리 이미 존재 | 다른 이름 제안 요청 — 자동 suffix 금지 |
| `gh` CLI 미설치/미인증 | push까지만 수행, `gh auth login` 또는 수동 PR 링크 안내 |
| target branch가 원격에 없음 | 사용자에게 target 재확인 요청 |
| worktree가 `claude/...` prefix 브랜치가 아님 | 사용자가 이미 rename한 것일 수 있음 — 그대로 push & PR만 수행 |

## 호출 예시

- `/worktree-finish chart-date-xaxis` — 힌트만, target=staging
- `/worktree-finish "PROJ-123 duplicate fix" --base develop` — 힌트 + target
- `/worktree-finish` — 힌트 없음, commit log 유추, target=staging
- `/worktree-finish "prefix 생략, kebab slug만 써줘"` — 네이밍 규칙 override
