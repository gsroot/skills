# skills

개인 업무 흐름에 맞춰 직접 만든 Claude Code agent skills 모음.
플러그인이나 마켓플레이스에서 가져온 것이 아닌, 프롬프트로 제작해 쓰고 있는 커스텀 스킬만 모아 둔다.

## 구성

```
skills/
├── README.md
└── skills/
    ├── daily-standup/
    ├── jira-issue/
    ├── portfolio-report/
    ├── predict/
    ├── session-cleanup/
    ├── weekly-report/
    ├── wiki/
    ├── worktree-cleanup/
    ├── worktree-rename/
    └── worktree-ship/
```

각 스킬 디렉토리는 표준 Claude Code 스킬 구조를 따른다.

```
<skill-name>/
├── SKILL.md          # frontmatter(name, description) + 본문
├── scripts/          # 선택 — 스킬이 실행하는 보조 스크립트
└── references/       # 선택 — 참고 문서, 템플릿
```

## 스킬 목록

### 업무 관리

| 스킬 | 용도 |
|---|---|
| [daily-standup](skills/daily-standup) | Jira 활성 스프린트 + git 로그로 데일리 스탠드업 대본을 만들어 Notion에 기록 |
| [weekly-report](skills/weekly-report) | 한 주 스탠드업과 커밋 로그를 그룹핑해 비개발자(실장·본부장)도 읽히는 주간보고 작성 |
| [jira-issue](skills/jira-issue) | Atlassian MCP로 Jira 이슈 생성·수정·상태 전환·댓글·검색 |

### Git 워크플로우

Claude Code가 자동 생성하는 `haikunator` 이름(예: `busy-pike-f7d9fd`) 워크트리를 의미 있는 이름으로 정리하고, 상황에 맞게 rename만 / rename+push+PR / cleanup 중 하나를 고른다.

| 스킬 | 용도 |
|---|---|
| [worktree-rename](skills/worktree-rename) | rename만 — 브랜치와 디렉토리 이름을 의미 있게 변경 |
| [worktree-ship](skills/worktree-ship) | rename + push + PR — 작업 완료 후 엔드-투-엔드 배포 |
| [worktree-cleanup](skills/worktree-cleanup) | PR 머지 완료 후 worktree·로컬 브랜치·metadata 정리 |

### 투자 분석

| 스킬 | 용도 |
|---|---|
| [predict](skills/predict) | 다중 팩터 앙상블 기반 주식 수익률 예측·순위 산정 (S&P 500, NASDAQ 100, KOSPI, KOSDAQ) |
| [portfolio-report](skills/portfolio-report) | predict 상위 종목을 investor-analysis로 심층 분석 후 xlsx 리포트 생성하는 오케스트레이터 |

### 지식·리서치

| 스킬 | 용도 |
|---|---|
| [wiki](skills/wiki) | 개인 LLM 위키(`${WIKI_PATH}`)를 먼저 조회하고, 없으면 일반 지식으로 답변 |

### 유틸리티

| 스킬 | 용도 |
|---|---|
| [session-cleanup](skills/session-cleanup) | Claude Code 세션 파일(최근 N분 이내 / N일 이상 지난 것)을 찾아 확인 후 제거 |

## 사용 방법

### 1. 로컬 Claude Code 설치로 복사

```bash
# 특정 스킬만
cp -R skills/daily-standup ~/.claude/skills/

# 전체
cp -R skills/* ~/.claude/skills/
```

### 2. 심링크로 연결 (수정 반영 원할 때)

```bash
for d in skills/*/; do
  name=$(basename "$d")
  ln -sfn "$(pwd)/$d" "$HOME/.claude/skills/$name"
done
```

## 새 스킬 추가

1. `skills/<새-스킬-이름>/SKILL.md` 생성
2. frontmatter에 `name`, `description` 명시 — description은 Claude가 언제 이 스킬을 쓸지 판단하는 단서이므로 **트리거 키워드와 사용 시점을 구체적으로** 적는다
3. 필요하면 `scripts/`, `references/` 서브디렉토리 추가
4. 본문에는 실행 절차·체크포인트·예외 처리 규칙을 쓴다
5. README 표의 해당 카테고리에 한 줄 추가

## 초기 설정

일부 스킬은 개인/조직 환경에 특화된 값(Atlassian 사이트, Jira 프로젝트 키, 로컬 경로 등)을 요구한다.
SKILL.md 본문에는 실제 값 대신 `${VAR_NAME}` 플레이스홀더가 들어 있으므로 사용 전에 한 번 설정해야 한다.

### 1. `.env` 만들기

```bash
cp .env.example .env
# 편집기에서 실제 값 입력
```

`.env`는 실제 조직·개인 값을 담으므로 **커밋 금지**(`.gitignore` 처리 권장).

### 2. 스킬에 값 전달

스킬은 `.env`를 직접 읽지 않는다. 다음 두 방법 중 하나를 쓴다.

- **A. 대화 초기에 값 공유** — 스킬 호출 전에 Claude에게 "내 환경값은 이렇다"라고 `.env` 내용을 한 번 전달. 이후 Claude가 `${VAR_NAME}`을 실제 값으로 치환해 실행.
- **B. SKILL.md 내 플레이스홀더 직접 치환** — 개인 용도로 고정된 값만 쓴다면 각 SKILL.md의 `${...}`를 에디터로 검색·치환해 정적으로 박아 둔다.

### 3. 변수 목록

| 변수 | 사용 스킬 | 예시 |
|---|---|---|
| `JIRA_CLOUD_ID` | jira-issue, daily-standup, weekly-report | `<your-org>.atlassian.net` |
| `JIRA_PROJECT_KEY` | jira-issue, daily-standup, weekly-report | `PROJ` |
| `JIRA_DEFAULT_ASSIGNEE_ID` | jira-issue | Atlassian account ID |
| `JIRA_ISSUE_TEMPLATE_KEY` | jira-issue | `TP-400` 같은 템플릿 이슈 키 |
| `WIKI_PATH` | wiki | `~/llm-wiki` |
| `NOTION_STANDUP_PAGE_ID` | daily-standup | Notion 페이지 ID (미설정 시 자동 생성) |
| `NOTION_WEEKLY_REPORT_PAGE_ID` | weekly-report | Notion 페이지 ID (미설정 시 자동 생성) |
| `WORKTREE_SHIP_TARGET_BRANCH` | worktree-ship | `staging` |

전체 목록은 [.env.example](.env.example) 참조.

## License

MIT — [LICENSE](./LICENSE) 참조.
