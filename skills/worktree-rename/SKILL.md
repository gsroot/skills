---
name: worktree-rename
description: Rename a Claude Code auto-generated git worktree from its random haikunator name (e.g. "busy-pike-f7d9fd") to a meaningful name — branch rename + worktree directory move only, without push or PR. Use this skill when the user wants to make the worktree name descriptive before (or independent of) shipping — triggers include "워크트리 이름 바꿔줘", "이 워크트리 이름 의미있게 정리해줘", "rename this worktree", "worktree directory 이름 다시 지어줘". The user may optionally pass a naming hint as free-form text (focus area, ticket ID, preferred kebab-case name, or descriptive phrase — e.g. "chart-date-xaxis", "fix duplicate handling", "PROJ-123"). This skill does NOT push to origin or create a PR — for that end-to-end shipping flow use the worktree-ship skill instead.
---

# worktree-rename

Claude Code 데스크탑의 "Worktree" 체크박스가 자동 생성한 worktree(경로가 `*/.claude/worktrees/<haikunator>/`, 브랜치가 `claude/<haikunator>` 형태)의 이름을 의미 있는 이름으로 변경한다. **rename 단계만 수행**하며 push나 PR 생성은 하지 않는다. push+PR까지 필요하면 `worktree-ship` 스킬을 사용.

## 사용자 입력 파싱

스킬이 invoke되면 사용자 메시지에서 다음 선택 파라미터를 추출:

- **naming hint** (free-form): "chart-date-xaxis", "fix 중복 처리", "PROJ-123 버그픽스" 같이 이름 결정에 참고할 힌트. 없으면 작업 내역(commit log + diff)에서 유추. 힌트에 네이밍 규칙 자체(예: "우리 팀은 `task/` prefix 씁니다")가 들어 있으면 [references/naming-guide.md](references/naming-guide.md)의 기본 규칙보다 **우선 적용**한다.

target branch 파라미터는 이 스킬에서 사용하지 않음 (push/PR 흐름이 아니므로).

## 실행 순서

### 1. 사전 체크

```bash
pwd                                # cwd가 worktree인지 확인
git worktree list --porcelain      # 현재 worktree 등록 상태 파악
git branch --show-current          # 현재 브랜치명 확인
```

**중단 조건**:
- cwd가 `*/.claude/worktrees/<name>/` 패턴에 맞지 않음 → "Claude Code worktree가 아닙니다"
- 브랜치가 이미 `claude/` prefix가 아님 → "이미 rename된 worktree로 보입니다. 다시 rename하려면 새 이름을 명시적으로 알려주세요"

**주의**: push/PR을 하지 않으므로 uncommitted changes는 rename을 막지 않는다. 다만 rename 후 commit 작업을 이어갈 수 있도록 경로 변경만 안내한다.

### 2. 작업 내역 파악 (naming hint가 없을 때)

```bash
git log --oneline -10                      # 최근 commit들
git diff --stat $(git merge-base HEAD origin/staging 2>/dev/null || echo HEAD)..HEAD
```

이 정보로 이름을 유추. 사용자 hint가 이미 있으면 이 단계는 건너뛰어도 된다.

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

제안 이름을 보여주고 진행 여부를 묻는다. 자동 진행 금지 — rename은 되돌릴 수 있지만 UI 트래킹·dev server 등 부작용이 있다.

표시 형식:
```
제안:
  old worktree:   .claude/worktrees/busy-pike-f7d9fd
  new worktree:   .claude/worktrees/chart-date-xaxis
  old branch:     claude/busy-pike-f7d9fd
  new branch:     fix/chart-date-xaxis
진행할까요?
```

auto mode가 활성이고 사용자가 이미 명시적으로 rename을 요청했다면 한 줄 요약 후 바로 진행해도 된다.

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

### 6. 완료 보고

- 새 worktree 경로, 새 브랜치명 출력
- dev server가 돌고 있었다면 경로 변경으로 **재시작 필요** 안내
- Claude Code 데스크탑 UI가 old path를 tracking 중이라면 **세션 재접속 필요**할 수 있음
- 사용자가 push+PR까지 원하면 `worktree-ship` 스킬을 언급 (단, rename은 이미 끝났으므로 ship 호출 시 중복 rename 단계는 skip됨)

## 에러 처리

| 상황 | 대처 |
|---|---|
| 동일 이름 브랜치/디렉토리 이미 존재 | 다른 이름 제안 요청 — 자동 suffix 금지 |
| worktree가 `claude/...` prefix 브랜치가 아님 | 이미 rename된 것일 수 있음 — 사용자에게 새 이름을 받아 진행할지 확인 |
| `git worktree move` 중 I/O 에러 | 브랜치는 이미 rename 완료된 상태일 수 있으니 현재 상태를 표시하고 사용자와 다음 단계 상의 |

## 호출 예시

- `/worktree-rename chart-date-xaxis` — 힌트 적용
- `/worktree-rename "PROJ-123 duplicate fix"` — 티켓 ID + 자연어 힌트
- `/worktree-rename` — 힌트 없음, commit log에서 유추
- `/worktree-rename "prefix 생략, kebab slug만 써줘"` — 네이밍 규칙 override

## 관련 스킬

- **`worktree-ship`** — rename + push + PR까지 일괄 처리. 출시 준비 시 사용.
- **`worktree-cleanup`** (예정) — PR 머지 후 worktree 제거 + 브랜치 삭제 + prune.
