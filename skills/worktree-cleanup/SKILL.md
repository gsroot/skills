---
name: worktree-cleanup
description: Clean up a completed git worktree after its PR has been merged — removes the worktree directory, deletes the local branch, and prunes stale worktree metadata. Use this skill when the user finished a worktree's lifecycle (PR merged into target branch) and wants to reclaim disk space and tidy up git state — triggers include "이 워크트리 정리해줘", "worktree 지워줘", "clean up this worktree", "머지된 워크트리 치워줘", "완료된 브랜치 삭제해줘". The user may optionally specify a target worktree by path or branch name; if omitted, the skill targets the current cwd worktree. This skill verifies PR merge status and blocks destructive actions when unmerged commits exist — for the shipping flow (rename + push + PR) use worktree-ship instead; for the rename-only flow use worktree-rename.
---

# worktree-cleanup

머지 완료된 worktree 라이프사이클의 뒷정리. `git worktree remove` + `git branch -d` + `git worktree prune`를 순서대로 안전하게 수행. 머지되지 않은 변경을 **절대 자동으로 날리지 않는다** — 사용자의 명시적 확인을 통해서만 `--force` 또는 `-D` 사용.

## 대상 worktree 결정

1. 사용자가 경로 또는 브랜치명을 명시했으면 그걸 타겟
2. 명시 없으면 현재 `cwd`가 worktree인지 확인 → 그 worktree를 타겟
3. 어느 쪽도 해당 안 되면 `git worktree list` 보여주고 사용자에게 선택 요청

## 실행 순서

### 1. 현재 상태 파악

```bash
# 메인 repo 경로 (첫 번째 entry)
MAIN=$(git worktree list --porcelain | awk '/^worktree /{print $2; exit}')

# 타겟 worktree의 경로·브랜치 확정
git worktree list --porcelain    # worktree <path> / HEAD <sha> / branch refs/heads/<name>

# 타겟 worktree 디렉토리에서
git status --porcelain             # uncommitted 확인
git rev-list @{u}..HEAD 2>/dev/null | wc -l   # unpushed 확인
```

### 2. 안전 확인

| 체크 | 통과 조건 | 실패 시 처리 |
|---|---|---|
| **타겟이 메인 repo가 아닌 worktree** | `worktree list`에서 "(bare)"나 첫 번째 entry가 아님 | "메인 repo는 cleanup 대상이 아닙니다" 중단 |
| **uncommitted changes 없음** | `git status --porcelain` 빈 출력 | "커밋되지 않은 변경이 있습니다. 저장/폐기 방법 선택 필요" → 사용자 결정 |
| **PR 머지 여부** | `gh pr view <branch> --json state -q .state` = `"MERGED"` | PR이 없거나 머지 전이면 경고 → 사용자에게 "그래도 진행할지" 명시적 확인 |
| **unpushed commits 없음** | `rev-list @{u}..HEAD` 0건 | unpushed 있으면 경고. push 잊었는지 사용자 확인 |

**머지 확인 방법**:
```bash
gh pr view <branch-name> --json state,mergedAt,url 2>/dev/null
# state: OPEN | MERGED | CLOSED
# CLOSED(머지 없이 닫힘) 상태는 MERGED와 구분 — 사용자에게 별도 경고
```

### 3. 사용자 confirm (필수)

제안 행동을 명확히 나열하고 승인 대기:

```
정리 대상:
  worktree:  .claude/worktrees/chart-date-xaxis
  branch:    fix/chart-date-xaxis
  PR:        #123 (MERGED 2026-04-20)

수행할 동작:
  1. git worktree remove .claude/worktrees/chart-date-xaxis
  2. git branch -d fix/chart-date-xaxis
  3. git worktree prune

진행할까요?
```

PR이 머지 안 됐거나 unpushed가 있을 때는 **더 강한 경고** 포함:
```
경고: fix/chart-date-xaxis 는 아직 머지되지 않았습니다 (state=OPEN).
진행하면 이 브랜치의 커밋에 대한 로컬 참조가 사라집니다 (origin에는 남음).
정말 진행할까요?
```

### 4. 실행

**순서 중요** — worktree remove가 먼저, branch delete는 나중. `git worktree remove`는 cwd가 해당 worktree 내부이면 실패하므로 반드시 메인 repo로 이동.

```bash
cd "$MAIN"

# 1) worktree remove
git worktree remove "<target-abs-path>"
# 실패 시 (uncommitted/untracked): 사용자 재확인 받고 --force

# 2) branch delete
git branch -d "<target-branch>"
# 실패 시 (unmerged): 사용자 재확인 받고 -D (대문자)

# 3) prune (stale 메타데이터 정리)
git worktree prune
```

**주의**:
- `--force`/`-D`는 **사용자가 명시적으로 "강제로 진행"을 선택한 경우에만** 사용
- auto mode라도 이 결정은 절대 자동으로 내리지 않음 — 로컬 커밋 소실 위험

### 5. 완료 보고

- 제거된 worktree 경로, 삭제된 브랜치, prune 결과 출력
- 남은 worktree 목록 `git worktree list`로 확인 표시
- dev server가 제거된 worktree에서 돌고 있었다면 종료 안내
- 현재 session의 cwd가 방금 지운 worktree였다면 세션 경로가 invalid해졌음을 경고

## 에러 처리

| 상황 | 대처 |
|---|---|
| `git worktree remove` 실패 (locked/file in use) | `--force`는 마지막 수단. 먼저 lock 해제(`git worktree unlock`) 또는 파일 닫기 안내 |
| `git branch -d` 실패 (unmerged) | PR 머지 확인 재수행. 진짜 버려도 되는지 사용자에게 물어본 뒤 `-D` |
| `gh` 미설치/미인증 | PR 머지 자동 확인 불가 — 사용자에게 "수동으로 PR이 머지되었는지 확인했습니까?" 질문 후 진행 |
| 여러 worktree 중 어느 것인지 모호 | `git worktree list` 표시하고 사용자에게 선택 요청 |
| cwd가 타겟 worktree 내부 | 경고 후 메인 repo로 `cd $MAIN` 자동 이동하여 명령 실행. 이 경우 완료 후 세션 경로가 무효해진다고 안내 |
| worktree가 이미 prune된 상태 | `remove` skip하고 `branch -d`만 수행 |

## 안전 원칙

1. **PR 머지 확인 없이 자동 진행 금지** — 머지 안 됐으면 명시적 confirm 요구
2. **`--force`/`-D`는 사용자 opt-in** — 자동으로 사용하지 않음
3. **메인 repo 보호** — "(bare)" 또는 첫 번째 entry는 절대 대상 아님
4. **cwd 이동 후 실행** — worktree 내부에서 자신을 remove하면 실패하므로 메인 repo로 이동
5. **다중 worktree 환경에서 타겟 명확화** — `worktree list`의 어떤 경로인지 출력 후 진행

## 호출 예시

- `/worktree-cleanup` — 현재 cwd의 worktree 정리
- `/worktree-cleanup chart-date-xaxis` — 경로/브랜치명 지정
- `/worktree-cleanup .claude/worktrees/chart-date-xaxis` — 상대 경로 명시
- `/worktree-cleanup --force` — 머지 확인 없이 강제 진행 (위험, 사용자 의사 재확인 후)

## 관련 스킬

- **`worktree-rename`** — rename만 (worktree 생성 직후 이름 정리)
- **`worktree-ship`** — rename + push + PR (출시 준비). 이 스킬은 ship 이후 PR 머지가 끝난 뒤 사용.
