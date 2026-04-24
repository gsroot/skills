---
name: jira-issue
description: Jira 이슈 생성, 수정, 상태 전환, 댓글 추가, 검색을 수행하는 스킬. 커밋 내용을 정리해서 Jira 이슈로 만들어달라거나, 이슈 상태를 변경하거나, 배포 이력을 댓글로 남기거나, Jira 이슈를 검색하거나 조회할 때 사용한다. "jira", "이슈 만들어", "이슈 생성", "이슈 수정", "이슈 상태", "완료 처리", "진행 중", "배포 댓글", "머지 요청", "프로젝트 키" 등의 키워드가 나오면 이 스킬을 사용한다.
---

# Jira Issue Management

Atlassian MCP 도구를 사용하여 Jira 이슈를 생성, 수정, 전환, 댓글 추가, 검색하는 스킬.

## 설정

아래 플레이스홀더는 저장소 루트의 `.env.example`에 정의된 변수와 대응된다. 실제 값은
로컬 `.env`(커밋 금지)에 두거나, Claude에게 "내 환경은 이런 값이야"라고 초기 대화에서
공유한다. 이 SKILL.md의 플레이스홀더를 직접 실제 값으로 치환해두는 방법도 가능하다.

| 항목 | 플레이스홀더 | `.env` 변수 | 비고 |
|------|------|------|------|
| Cloud ID | `${JIRA_CLOUD_ID}` | `JIRA_CLOUD_ID` | `<your-org>.atlassian.net` 형태 |
| 기본 프로젝트 키 | `${JIRA_PROJECT_KEY}` | `JIRA_PROJECT_KEY` | 사용자가 다른 프로젝트를 지정하면 그것을 사용 |
| 기본 담당자 account ID | `${JIRA_DEFAULT_ASSIGNEE_ID}` | `JIRA_DEFAULT_ASSIGNEE_ID` | 사용자가 다른 담당자를 지정하면 `lookupJiraAccountId`로 조회 후 할당 |
| 기본 이슈 템플릿 키 | `${JIRA_ISSUE_TEMPLATE_KEY}` | `JIRA_ISSUE_TEMPLATE_KEY` | 사용자가 다른 템플릿 이슈 키를 지정하면 `getJiraIssue`로 조회하여 해당 양식 사용 |

공통 설정:

| 항목 | 기본값 |
|------|--------|
| 이슈 타입 | `작업` (버그/하위 작업은 parent 필요) |
| 콘텐츠 형식 | `markdown` (contentFormat, responseContentFormat 모두) |

## 이슈 생성

### 템플릿 양식 (`${JIRA_ISSUE_TEMPLATE_KEY}` 기본)

이슈 description을 작성할 때 아래 양식을 따른다. 각 섹션의 내용을 대화 맥락(커밋 내용, 사용자 설명 등)에서 추출하여 채운다.

```markdown
**개요**

 * 배경 : {변경이 필요했던 이유나 발견된 문제}
 * 목적 : {이 작업으로 달성하려는 목표}

**내용**

 * {구체적인 변경 사항을 bullet point로 정리}

**일정**

 * 예상 MD : {실제 투입 맨데이, 알 수 없으면 대화에서 추론}
 * 시작일 : {YYYY-MM-DD 형식, 기본값은 오늘 날짜}

**결과**

 * {커밋 해시, 브랜치명, PR 링크 등 산출물. 없으면 "추후 업데이트"}
```

### 생성 절차

1. 대화 맥락에서 summary(제목)와 description(본문) 내용을 추출한다
2. 사용자가 프로젝트, 이슈 타입, 담당자, 템플릿을 별도 지정했는지 확인한다
3. 별도 템플릿 이슈 키가 지정되었으면 `getJiraIssue`로 해당 이슈의 description을 조회하여 양식으로 사용한다
4. 별도 담당자가 지정되었으면 `lookupJiraAccountId`로 account ID를 조회한다
5. `createJiraIssue`로 이슈를 생성한다

```
createJiraIssue:
  cloudId: ${JIRA_CLOUD_ID}
  projectKey: {프로젝트 키, 기본 ${JIRA_PROJECT_KEY}}
  issueTypeName: {이슈 타입}
  summary: {제목}
  description: {템플릿에 맞춘 본문}
  assignee_account_id: {담당자 account ID, 기본 ${JIRA_DEFAULT_ASSIGNEE_ID}}
  contentFormat: markdown
  responseContentFormat: markdown
```

6. 생성 후 이슈 키와 URL을 사용자에게 보고한다

### 복수 이슈 생성

여러 커밋이나 작업 단위를 각각 이슈로 만들어달라는 요청 시, 각 이슈를 병렬로 생성한다.

## 이슈 수정

`editJiraIssue`를 사용한다. 수정할 필드만 `fields` 객체에 포함한다.

```
editJiraIssue:
  cloudId: ${JIRA_CLOUD_ID}
  issueIdOrKey: {이슈 키}
  fields:
    summary: {새 제목}        # 제목 수정 시
    description: {새 본문}     # 본문 수정 시
    assignee:
      accountId: {account ID}  # 담당자 변경 시
  contentFormat: markdown
  responseContentFormat: markdown
```

## 이슈 상태 전환

프로젝트 워크플로우 전환 ID는 프로젝트마다 다르다. `${JIRA_PROJECT_KEY}` 프로젝트의 전환 ID를
사용자가 제공하거나, 메모리에 저장한 참고표가 있다면 그것을 사용한다. 참고표 예시 포맷:

| 전환 이름 | ID | 대상 상태 | 카테고리 |
|-----------|-----|-----------|----------|
| Backlog | {id} | Backlog | 해야 할 일 |
| 계획 | {id} | 계획 | 해야 할 일 |
| Selected for Development | {id} | 재 검토 | 진행 중 |
| In Progress | {id} | 진행 중 | 진행 중 |
| QA | {id} | QA | 진행 중 |
| 회고 | {id} | 회고 | 진행 중 |
| Done | {id} | 완료 | 완료 |

사용자가 "진행 중으로 바꿔줘", "완료 처리해줘" 등의 요청을 하면 참고표에서 매칭되는 전환 ID를 사용한다.

전환 ID는 프로젝트 전용이며 상태별로 가능한 전환이 제한된다. 확실하지 않으면
먼저 `getTransitionsForJiraIssue`로 해당 이슈의 사용 가능한 전환 목록을 조회한 뒤 적절한 전환을 선택한다.

```
transitionJiraIssue:
  cloudId: ${JIRA_CLOUD_ID}
  issueIdOrKey: {이슈 키}
  transition:
    id: {전환 ID}
```

## 댓글 추가

`addCommentToJiraIssue`를 사용한다.

### 상용 머지/배포 댓글 템플릿

사용자가 "머지 요청 댓글", "배포 댓글", "긴급 배포 댓글"을 요청하면 아래 템플릿을 사용한다. 요청자/승인자 역할을 사용자가 지정하지 않으면 기본적으로 요청자 양식을 사용한다.

**Master 브랜치 머지 요청:**
```
요청자: Master 브랜치 머지 요청드립니다.
```
승인자 응답: `승인자: Master 브랜치 머지 승인과 조치하였습니다.`

**Master 브랜치 배포:**
```
요청자: Master 브랜치 배포하겠습니다. 배포 내용: {git commit URL}
```
승인자 응답: `승인자: 배포 진행되는 부분 확인하였습니다. 배포를 승인합니다.`

**긴급 배포:**
```
요청자: {사유} 사유로 Master 브랜치 긴급 배포하였습니다. 배포 내용: {git commit URL}
```
승인자 응답: `승인자: 긴급 배포 사유 확인하였습니다. 사후 승인합니다.`

일반 댓글은 사용자가 지정한 내용을 그대로 사용한다.

```
addCommentToJiraIssue:
  cloudId: ${JIRA_CLOUD_ID}
  issueIdOrKey: {이슈 키}
  commentBody: {댓글 내용}
  contentFormat: markdown
```

## 이슈 검색/조회

### 단일 이슈 조회

이슈 키를 알고 있으면 `getJiraIssue`를 사용한다.

### JQL 검색

`searchJiraIssuesUsingJql`을 사용한다. 자주 쓰는 패턴:

| 요청 | JQL |
|------|-----|
| 내 이슈 | `project = ${JIRA_PROJECT_KEY} AND assignee = currentUser() ORDER BY created DESC` |
| 진행 중인 이슈 | `project = ${JIRA_PROJECT_KEY} AND status = "진행 중" ORDER BY updated DESC` |
| 최근 생성된 이슈 | `project = ${JIRA_PROJECT_KEY} ORDER BY created DESC` |
| 키워드 검색 | `project = ${JIRA_PROJECT_KEY} AND text ~ "{검색어}" ORDER BY created DESC` |

## 사용자 조회

담당자를 이름이나 이메일로 지정한 경우 `lookupJiraAccountId`로 account ID를 조회한다.

```
lookupJiraAccountId:
  cloudId: ${JIRA_CLOUD_ID}
  searchString: {이름 또는 이메일}
```
