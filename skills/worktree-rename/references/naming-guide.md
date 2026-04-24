# Worktree & Branch Naming Guide

SKILL.md의 기본 명명 규칙 상세 설명. 사용자가 호출 시 네이밍 규칙을 커스텀 hint로 넘기면 이 파일 내용보다 **그 hint가 우선**이다.

## 목차

- [브랜치 이름 규칙](#브랜치-이름-규칙)
- [Worktree 디렉토리 이름 규칙](#worktree-디렉토리-이름-규칙)
- [Slug 생성 가이드](#slug-생성-가이드)
- [티켓 ID 포함 규칙](#티켓-id-포함-규칙)
- [Type prefix 선택 표](#type-prefix-선택-표)
- [금지 패턴](#금지-패턴)
- [예시](#예시)

## 브랜치 이름 규칙

```
<type>/<slug>
<type>/<TICKET-ID>-<slug>     # 티켓 ID가 있을 때
```

**규칙**:
- 모두 kebab-case(소문자·하이픈)
- `<type>`: conventional commit 계열의 prefix 하나
- `<slug>`: 변경 주제를 2~5 단어로 압축
- 전체 길이 50자 이내 권장 (git ref 제한·UI 잘림 방지)

## Worktree 디렉토리 이름 규칙

디렉토리는 브랜치의 slug 부분만 사용 — type prefix, `/` 제외.

```
.claude/worktrees/<slug>
.claude/worktrees/<TICKET-ID>-<slug>
```

이유:
- 디렉토리에 `/` 포함 불가 (중첩 디렉토리로 해석됨)
- `fix-`, `feat-` 같은 type-as-prefix는 파일시스템에서 정보량 대비 노이즈
- 티켓 ID는 고유성 있어 디렉토리 이름에 남기는 것이 유용

## Slug 생성 가이드

**입력 소스 우선순위**:
1. 사용자 힌트에 명시된 slug (이미 kebab-case면 그대로)
2. 티켓 제목에서 핵심 명사구 추출
3. 브랜치에 포함된 commit의 subject 요약 (최근 1~3개)
4. `git diff --stat`에서 대표 모듈/기능명

**단어 선택 원칙**:
- **주제**를 담고, 행위는 type prefix에 맡긴다 — 중복 제거
  - `fix/chart-date-xaxis` (O)
  - `fix/fix-chart-date-xaxis` (X — "fix" 중복)
- 약어보다 **완전한 단어** 선호. 단 업계 표준 약어(`api`, `db`, `ui`, `sdk`, `cdn`, `csv`)는 허용
- 파일명이나 심볼이 아니라 **사용자/제품 관점 주제**
  - `feat/user-invite-modal` (O — 사용자 시나리오)
  - `feat/InviteModalJsx` (X — 파일명)
- 2~5 단어가 적정 — 1단어는 정보 부족, 6단어 이상은 commit 메시지로 옮겨야 함

**변환 규칙**:
- 공백·언더스코어 → 하이픈
- 대문자 → 소문자
- 특수문자(`,`, `.`, `:`, `(`, `)`, `/`, `\`, `!`, `?`) 제거
- 한글 힌트는 음역·번역 중 더 간결한 쪽 (사용자 힌트가 한글이면 그 의도를 영어로 요약)

## 티켓 ID 포함 규칙

티켓 ID가 힌트에 있으면 slug 앞에 배치:

```
fix/PROJ-123-chart-date-xaxis
feat/JIRA-456-user-invite-modal
```

- 티켓 ID는 **대문자-숫자** 유지 (Jira/Linear 관례)
- 티켓 ID가 없으면 생략 — 억지로 붙이지 않는다

## Type prefix 선택 표

| type | 언제 | 예 |
|---|---|---|
| `feat` | 새 기능·엔드포인트·UI 컴포넌트 추가 | `feat/user-invite-modal` |
| `fix` | 버그·회귀·오작동 수정 | `fix/chart-date-xaxis` |
| `refactor` | 동작 변경 없는 내부 구조 개선 | `refactor/extract-auth-service` |
| `chore` | 설정·의존성·스크립트 등 잡일 | `chore/bump-react-19` |
| `docs` | 문서 추가/수정만 | `docs/api-authentication` |
| `test` | 테스트만 추가/수정 | `test/chart-data-pivot-coverage` |
| `perf` | 성능 개선 (동작 동일, 측정 가능한 개선) | `perf/dashboard-query-cache` |
| `ci` | CI/CD 파이프라인 변경 | `ci/github-actions-node-24` |
| `style` | 포맷팅·린트만 (로직 무변경) | `style/prettier-reformat` |

**판정 팁**:
- 커밋이 여러 type에 걸치면 가장 **영향 큰** type을 선택
- 사용자 힌트가 type을 암시하면 우선 적용 ("버그 고침" → `fix`, "기능 추가" → `feat`)

## 금지 패턴

| 패턴 | 이유 |
|---|---|
| `claude/busy-pike-...` 계열 | 원래 자동 생성 이름 — 의미 없음 |
| `feature/username-...` 개인 이름 prefix | 팀 관점에서 주제 식별 불가 |
| `wip-...`, `temp-...`, `test-...` | 임시 뉘앙스가 PR까지 이어짐 |
| 한글 slug (`기능/사용자-초대`) | Git hosting tool 일부에서 URL 깨짐 |
| 100자 초과 | UI 잘림·터미널 가독성 저하 |
| 트레일링 하이픈 (`feat/-user`, `feat/user-`) | 파싱 오류 |

## 예시

### 힌트에서 slug 그대로 사용 가능한 경우

| 힌트 | commit 주 type | 결과 브랜치 | Worktree |
|---|---|---|---|
| `chart-date-xaxis` | fix | `fix/chart-date-xaxis` | `chart-date-xaxis` |
| `user-invite-modal` | feat | `feat/user-invite-modal` | `user-invite-modal` |

### 자연어 힌트를 slug로 변환

| 힌트 | commit 주 type | 결과 브랜치 | Worktree |
|---|---|---|---|
| `"중복 처리 버그 수정"` | fix | `fix/duplicate-handling` | `duplicate-handling` |
| `"사용자 초대 모달 추가"` | feat | `feat/user-invite-modal` | `user-invite-modal` |
| `"PROJ-123 AUTH 리팩터"` | refactor | `refactor/PROJ-123-auth` | `PROJ-123-auth` |

### 힌트 없이 commit log에서 유추

| commit subjects | 결과 브랜치 | Worktree |
|---|---|---|
| `feat: 사용자 초대 모달 추가` + 2개 후속 커밋 | `feat/user-invite-modal` | `user-invite-modal` |
| `fix: AU 차트 축 불일치` | `fix/chart-axis-mismatch` | `chart-axis-mismatch` |

### 사용자 규칙 override 사례

| 사용자 지시 | 결과 |
|---|---|
| `"type prefix 없이 slug만"` | 브랜치·디렉토리 모두 `chart-date-xaxis` (prefix 생략) |
| `"우리 팀은 task/ prefix 사용"` | `task/chart-date-xaxis` / `chart-date-xaxis` |
| `"브랜치에도 티켓 ID 필수"` | `fix/PROJ-123-chart-date-xaxis` / `PROJ-123-chart-date-xaxis` |

이렇게 사용자의 팀 컨벤션을 받으면 이 파일의 기본 규칙보다 우선한다.
