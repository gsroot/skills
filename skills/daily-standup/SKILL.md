---
name: daily-standup
description: "Jira 활성 스프린트 담당 이슈와 git 로그를 분석하여 데일리 스탠드업 대본(어제 한 일, 오늘 할 일, 이슈)을 생성하고 Notion 페이지에 작성하는 스킬. 사용 시점 - 데일리 미팅 준비해줘, 스탠드업 대본 만들어줘, 데일리 작성해줘, /daily-standup, 매일 아침 미팅 준비가 필요할 때. 선택적 파라미터로 오늘 할 일과 추가 이슈를 전달받을 수 있음."
---

# Daily Standup

Jira 활성 스프린트 이슈, git 커밋 로그를 종합 분석하여 데일리 스탠드업 3항목(어제 한 일, 오늘 할 일, 이슈/블로커)을 생성하고 Notion 페이지에 기록한다.

## Prerequisites

- **Atlassian MCP**: Jira 이슈 조회를 위해 연결 필요
- **Notion MCP**: 대본 작성을 위해 연결 필요
- **Git**: 메모리의 `daily_standup_config.md`에 저장된 저장소 경로 사용

## Parameters

스킬 호출 시 선택적으로 전달 가능:
- `today_tasks`: 오늘 할 일 목록 (미전달 시 Jira 이슈 기반 자동 선정)
- `extra_issues`: 추가 이슈/블로커 (자동 감지된 이슈에 병합)

## Workflow

### Step 1: 설정 확인

메모리에서 `daily_standup_config.md`를 읽어 설정을 로드한다. 첫 사용 시 사용자에게 다음을 확인:
1. **Jira 이메일** — `lookupJiraAccountId`로 계정 ID 조회
2. **Git 저장소 경로** — 커밋 로그 조회 대상

설정을 메모리에 저장하여 이후 호출에서 재사용한다.

**Notion 페이지**: 메모리에 페이지 ID가 없으면 `notion-create-pages`로 "Daily Standup" 페이지를 자동 생성하고, 생성된 페이지 ID를 메모리에 업데이트한다.

### Step 2: 어제 한 일 수집

두 소스를 병렬로 조회:

**Git 로그:**
```bash
git -C <repo_path> log --author="<user>" --since="yesterday 00:00" --until="today 00:00" --oneline --no-merges
```
- `repo_path`는 메모리의 설정값 사용

**Jira 이슈 (활성 스프린트, 하위 작업만):**
- `searchJiraIssuesUsingJql` 사용
- JQL: `assignee = "<accountId>" AND sprint in openSprints() AND issuetype in subTaskIssueTypes() AND updated >= -1d`
- `subTaskIssueTypes()` JQL 함수를 사용하여 하위 작업만 조회 (문자열 매칭 대신 함수 사용 — Jira 인스턴스 간 이름 차이 방지)

두 소스를 병합하여 중복 제거 (커밋 메시지에 이슈 키가 포함된 경우).

**결과가 없는 경우 — 최근 작업일 탐색:**

어제(또는 월요일의 경우 지난 금요일) 기준으로 Git/Jira 양쪽 모두 결과가 없으면, 주말·공휴일·연차 등으로 작업이 없었을 수 있다. 이 경우 사용자에게 묻지 말고 자동으로 이전 날짜를 탐색한다:

1. 탐색 범위: 최대 **14일** 전까지 하루씩 거슬러 올라간다
2. 각 날짜마다 Git 로그와 Jira 업데이트를 동일한 방법으로 조회
   - Git: `--since="<날짜> 00:00" --until="<날짜+1> 00:00"`
   - Jira JQL: `updated >= "<날짜>" AND updated < "<날짜+1>"`
3. 결과가 있는 가장 최근 날짜를 **실제 작업일**로 확정
4. "어제 한 일" 항목 앞에 `(실제 작업일: MM월 DD일)` 을 명시하여 오늘 날짜와 구분
5. 14일 내에도 결과가 없으면 사용자에게 직접 입력 요청

### Step 3: 오늘 할 일 결정

**파라미터로 `today_tasks`가 전달된 경우:** 그대로 사용

**미전달 시 자동 선정:**
- `searchJiraIssuesUsingJql` 사용
- JQL: `assignee = "<accountId>" AND sprint in openSprints() AND issuetype in subTaskIssueTypes() AND status not in ("완료", "Done", "QA") ORDER BY status ASC, priority DESC, updated DESC`
- 완료/QA 상태만 제외하고 진행 중, 할 일, Backlog 등 모든 미완료 하위 작업을 후보로 조회
- **7시간 기준 워크로드 조절 (부분 진행 허용):**
  1. 각 하위 작업의 Jira 예상 소요 시간(timetracking.originalEstimate)을 확인
  2. 예상 시간이 없는 작업은 기본 2시간으로 간주
  3. 진행 중(In Progress) 상태 작업을 우선 포함 (전체 시간 반영)
  4. 나머지 작업을 우선순위순으로 추가:
     - 작업을 추가했을 때 합계가 8시간 이하이면 전체 포함
     - 합계가 8시간을 초과하지만 현재 합계가 4시간 미만이면, 해당 작업을 **부분 진행**으로 포함하고 오늘 투입 시간을 `7h - 현재 합계`로 설정 (예: 현재 합계 5h + 12h 작업 → "2h 부분 진행"으로 포함)
     - 현재 합계가 이미 6시간 이상이면 추가 중단
  5. 부분 진행 작업은 표기 시 `(Xh/Yh 부분 진행)` 형식으로 표시 (X: 오늘 투입, Y: 전체 예상)
  6. 최종 합계가 5~8시간 범위에 들도록 조절
  7. 선정 결과와 예상 합계 시간을 사용자에게 보여주고 확인 요청

### Step 4: 이슈/블로커 파악

자동 감지:
- Jira에서 활성 스프린트 내 Blocked 상태 또는 Blocker 우선순위 이슈 조회
- JQL: `assignee = "<accountId>" AND sprint in openSprints() AND (status = "Blocked" OR priority = Blocker)`

`extra_issues` 파라미터가 있으면 자동 감지 결과에 추가한다.
이슈가 없으면 "없음"으로 표시.

### Step 5: 대본 생성 및 Notion 작성

[references/notion-template.md](references/notion-template.md)의 양식에 따라 대본을 구성한다.

Notion MCP로 작성:
1. 메모리에서 Notion 페이지 ID를 읽는다. 없으면 `notion-create-pages`로 새 페이지를 생성한다.
2. `notion-update-page`로 해당 날짜의 블록을 페이지 **최상단**에 추가 (최신 날짜가 위로)
3. 이미 같은 날짜 항목이 있으면 사용자에게 "오늘 날짜의 항목이 이미 존재합니다. 덮어쓸까요?"라고 확인

### Step 6: 사용자 확인

작성 완료 후:
1. 생성된 대본을 터미널에 출력
2. "Notion에 작성 완료했습니다. 수정할 부분이 있으면 알려주세요."

## Interactive Mode

다음 상황에서는 반드시 사용자에게 질문:
- 최근 14일 내 작업 내용을 전혀 찾지 못한 경우
- 오늘 할 일을 자동 선정한 경우 (확인 요청)
- 동일 날짜 항목이 이미 존재하는 경우
- MCP 연결 오류 발생 시

## Error Handling

- **Jira MCP 미연결**: "Jira MCP가 연결되어 있지 않습니다. git 로그만으로 진행할까요, 아니면 직접 어제 한 일을 알려주시겠어요?"
- **Notion MCP 미연결**: 대본을 터미널에 출력하고 "Notion MCP가 연결되어 있지 않아 터미널에만 출력합니다."
- **Git 저장소 없음**: Jira와 사용자 입력만으로 진행
- **빈 결과**: 해당 섹션에 대해 사용자에게 직접 입력 요청
