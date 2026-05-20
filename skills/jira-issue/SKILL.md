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
| 공통 fallback 템플릿 키 | `${JIRA_ISSUE_TEMPLATE_KEY}` | `JIRA_ISSUE_TEMPLATE_KEY` | 타입별 템플릿 키가 비어있을 때 fallback. 단일 양식만 쓰고 싶을 때 사용 |
| 에픽 템플릿 키 | `${JIRA_EPIC_TEMPLATE_KEY}` | `JIRA_EPIC_TEMPLATE_KEY` | 비워두면 SKILL.md 내장 에픽 양식 사용 |
| 스토리 템플릿 키 | `${JIRA_STORY_TEMPLATE_KEY}` | `JIRA_STORY_TEMPLATE_KEY` | 비워두면 SKILL.md 내장 스토리 양식 사용 |
| 작업 템플릿 키 | `${JIRA_TASK_TEMPLATE_KEY}` | `JIRA_TASK_TEMPLATE_KEY` | 작업·버그·하위 작업 공용. 비워두면 SKILL.md 내장 작업 양식 사용 |
| 제목 prefix | `${JIRA_TITLE_PREFIX}` | `JIRA_TITLE_PREFIX` | 예: `[Event Analytics] `. 비워두면 prefix 없이 생성 |

공통 설정:

| 항목 | 기본값 |
|------|--------|
| 이슈 타입 | `작업` (버그/하위 작업은 parent 필요) |
| 콘텐츠 형식 | `markdown` (contentFormat, responseContentFormat 모두) |

## 제목 규칙

이슈 제목은 기본적으로 `${JIRA_TITLE_PREFIX}{본문 제목}` 형식으로 생성한다.

- `${JIRA_TITLE_PREFIX}`가 비어있으면 prefix 없이 본문 제목만 사용한다
- 사용자가 "prefix를 `[XXX]`로 해서 만들어줘" 같이 다른 prefix를 명시하면 해당 문자열을 사용한다
- 사용자가 "prefix 없이 만들어줘"라고 하면 prefix 없이 본문 제목만 사용한다
- 사용자가 이미 prefix가 포함된 완전한 제목을 직접 제공하면 그 제목을 그대로 사용한다 (이중 prefix 방지)
- 한 번에 여러 이슈를 만들 때도 모든 이슈에 동일한 prefix 규칙을 적용한다

## 이슈 타입별 템플릿 매핑

이슈 타입에 따라 description 양식을 자동으로 선택한다. 우선순위:

1. 사용자가 대화에서 명시적으로 다른 템플릿 이슈 키를 지정 → `getJiraIssue`로 그 양식 사용
2. 해당 타입의 `.env` 템플릿 키 (`${JIRA_EPIC_TEMPLATE_KEY}` 등)가 채워져 있음 → `getJiraIssue`로 그 양식 사용
3. 공통 fallback `${JIRA_ISSUE_TEMPLATE_KEY}`가 채워져 있음 → `getJiraIssue`로 그 양식 사용
4. 위 모두 비어있음 → 아래 SKILL.md 내장 양식 사용

| 이슈 타입 (한글/영문) | 우선 사용 `.env` 키 | 내장 양식 섹션 구성 |
|--------------------|----------------------|---------------------|
| 에픽 / Epic | `${JIRA_EPIC_TEMPLATE_KEY}` | 배경 / 목표 / Scope / Out of Scope / 마일스톤 / 완료 기준 |
| 스토리 / Story | `${JIRA_STORY_TEMPLATE_KEY}` | 배경 / 목표 / Scope / Out of Scope / 완료 기준 / 다음 작업 |
| 작업 / Task | `${JIRA_TASK_TEMPLATE_KEY}` | 목적 / 작업 내용 / 세부 작업 / 완료 기준 |
| 버그 / Bug | `${JIRA_TASK_TEMPLATE_KEY}` (작업 양식 공용) | 목적 / 작업 내용 / 세부 작업 / 완료 기준 |
| 하위 작업 / Sub-task | `${JIRA_TASK_TEMPLATE_KEY}` (작업 양식 공용) | 목적 / 작업 내용 / 세부 작업 / 완료 기준 |

### 본문 작성 원칙 (CRITICAL)

이슈 description은 **누가 봐도 내용을 쉽게 이해할 수 있도록** 작성한다. 비기술자(기획자, QA, PO)가 읽어도 무엇을 왜 하는지 파악할 수 있어야 한다.

- 비즈니스 관점의 배경/목적/효과를 중심으로 서술한다
- 기술 용어는 꼭 필요한 경우에만 쓰고, 가능한 풀어서 설명한다 (예: "API 호출 캐싱" → "조회 결과를 일정 시간 저장해 두는 처리")
- "사용자가 무엇을 할 수 있는지", "어떤 화면/기능이 어떻게 바뀌는지"를 명확히 적는다
- **파일 경로, 함수명, 클래스명, SQL, 코드 스니펫, 라이브러리 버전, 커밋 해시, PR 링크, 브랜치명 등 개발자 전용 정보는 description에 절대 넣지 않는다** → 이슈 생성 직후 별도 댓글로 정형화하여 추가한다 (아래 "개발 참고 댓글" 섹션 참조)

### 에픽 내장 양식

```markdown
# 배경

{왜 이 에픽이 필요한지, 현재 어떤 문제/불편이 있는지. 운영·사용자 관점에서 서술}

# 목표

{이 에픽으로 만들어내려는 상태, 기대 효과. 측정 가능하면 더 좋음}

# Scope

{이번 에픽에서 실제 다루는 기능/화면/시스템 범위를 bullet로 정리}

# Out of Scope

{이번 단계에서 의도적으로 제외하는 범위. 스코프 확장 방지}

# 마일스톤

{사용 가능한 상태 기준으로 단계 나눔. 각 단계 완료 조건 함께 작성}

* M1. {단계 이름}
    * {완료 조건/포함 작업}
* M2. ...

# 완료 기준

{무엇이 되면 이 에픽이 완료인가. 가능하면 측정 가능한 형태로}
```

### 스토리 내장 양식

```markdown
# 배경

{이 스토리가 왜 필요한지, 사용자/운영의 어떤 불편을 해소하는지}

# 목표

{사용자가 무엇을 할 수 있게 되는지, 어떤 상태가 되어야 하는지}

# Scope

{이번 스토리에서 구현하는 범위. 화면/기능/데이터 영향을 비기술 언어로}

* Frontend
    * {추가/변경되는 화면, UI 동작}
* Backend
    * {새로 제공되는 기능, 처리 흐름}
* Data
    * {저장/조회 데이터의 변경 사항}

# Out of Scope

{이번 스토리에서 하지 않는 범위, 후속 스토리로 미루는 항목}

# 완료 기준

{기능 동작 조건, QA 통과 조건, 오류 처리 조건}

# 다음 작업

{이 스토리 완료 후 이어질 후속 스토리/작업/의존 작업}
```

### 작업 내장 양식

```markdown
# 목적

{이 작업이 어떤 Story/Epic에 속하고, 어떤 기능을 위한 작업인지}

# 작업 내용

{실제로 무엇을 해야 하는지. 비기술자도 이해할 수 있도록 동작 기준으로 서술. 코드/파일 경로는 댓글로 분리}

# 세부 작업

{작업을 더 작은 단위로 쪼갠 체크리스트. 개발 순서/테스트 포함}

* {세부 작업 1}
* {세부 작업 2}

# 완료 기준

{이 작업이 끝났다고 볼 수 있는 조건. 기능 동작, 테스트 통과 등}
```

## 이슈 생성 절차

1. 대화 맥락에서 summary(제목 본문)와 description 내용을 추출한다
2. 사용자가 프로젝트, 이슈 타입, 담당자, 템플릿, prefix를 별도 지정했는지 확인한다
3. 위 "이슈 타입별 템플릿 매핑"의 우선순위에 따라 description 양식을 결정한다 (사용자 명시 키 → 타입별 `.env` 키 → 공통 fallback `.env` 키 → 내장 양식)
4. 별도 담당자가 지정되었으면 `lookupJiraAccountId`로 account ID를 조회한다
5. 제목에 prefix를 적용한다 (기본 `${JIRA_TITLE_PREFIX}`)
6. description은 비기술자도 이해할 수 있는 비즈니스 언어로 작성하고, **개발자 전용 정보(파일 경로, 함수명, 코드, 커밋, PR 등)는 description에 넣지 않는다**
7. `createJiraIssue`로 이슈를 생성한다

```
createJiraIssue:
  cloudId: ${JIRA_CLOUD_ID}
  projectKey: {프로젝트 키, 기본 ${JIRA_PROJECT_KEY}}
  issueTypeName: {이슈 타입}
  summary: {prefix + 제목 본문}
  description: {타입에 맞는 양식을 채운 본문, 개발 정보 제외}
  assignee_account_id: {담당자 account ID, 기본 ${JIRA_DEFAULT_ASSIGNEE_ID}}
  contentFormat: markdown
  responseContentFormat: markdown
```

8. **이슈 생성 직후, 대화 맥락에 개발 참고 정보(코드베이스 관련 내용, 파일 경로, 함수, 라이브러리, 구현 메모 등)가 있으면 아래 "개발 참고 댓글" 양식으로 별도 댓글을 추가한다**
9. 생성 후 이슈 키와 URL, 추가한 댓글 여부를 사용자에게 보고한다

### 복수 이슈 생성

여러 커밋이나 작업 단위를 각각 이슈로 만들어달라는 요청 시, 각 이슈를 병렬로 생성한다. 각 이슈마다 동일한 prefix 규칙과 개발 참고 댓글 분리 원칙을 적용한다.

## 이슈 수정

`editJiraIssue`를 사용한다. 수정할 필드만 `fields` 객체에 포함한다.

description을 수정할 때도 위 본문 작성 원칙을 동일하게 적용한다 (비기술 언어 사용, 개발 정보는 댓글로 분리).

```
editJiraIssue:
  cloudId: ${JIRA_CLOUD_ID}
  issueIdOrKey: {이슈 키}
  fields:
    summary: {새 제목 (prefix 규칙 적용)}
    description: {새 본문, 개발 정보 제외}
    assignee:
      accountId: {account ID}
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

### 개발 참고 댓글 (정형화 양식, CRITICAL)

이슈를 생성하거나 수정할 때 개발자가 참고해야 하는 정보(코드베이스 정보, 파일 경로, 함수/클래스명, 구현 메모, 외부 의존성, 테스트 포인트 등)는 **본문(description)이 아니라 반드시 이 양식의 댓글로 분리**한다. 대화 맥락에서 해당 정보가 없으면 댓글을 생성하지 않는다.

```markdown
## 🛠 개발 참고 정보

### 관련 코드베이스

* 파일/경로: {파일 경로 리스트}
* 함수/컴포넌트/심볼: {수정/추가 대상 심볼 리스트}
* 영향 받는 모듈: {도메인/레이어/페이지 등}

### 구현 메모

* {기술적 접근 방식, 알고리즘 선택, 패턴}
* {주의사항, 엣지 케이스, 제약 조건}

### 의존성 및 참고 자료

* API: {호출하는 백엔드 API, 신규/기존 여부}
* 라이브러리: {사용/추가 라이브러리 및 버전}
* 외부 시스템: {OAuth, 외부 서비스 등}
* 참고 문서/링크: {Confluence, 디자인, 외부 문서}

### 테스트 포인트

* 단위 테스트: {대상/시나리오}
* E2E/QA 시나리오: {확인해야 할 사용자 흐름}
* 회귀 영향: {함께 검증해야 할 기존 기능}

### 산출물 (작성 가능 시)

* 브랜치: {브랜치명}
* 커밋: {커밋 해시 또는 비교 링크}
* PR: {PR 링크}
```

작성 규칙:
- 대화 맥락에서 채울 수 있는 항목만 작성하고, 정보가 없는 하위 bullet은 생략한다
- 카테고리(### 헤더) 자체에 채울 정보가 하나도 없으면 해당 카테고리를 통째로 생략한다
- 모든 카테고리에 채울 정보가 전혀 없으면 댓글 자체를 생성하지 않는다
- 한 이슈에 개발 참고 댓글은 1개만 작성한다 (추가 정보 발생 시 별도 댓글로 보강)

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
