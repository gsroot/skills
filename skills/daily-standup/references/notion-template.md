# Notion Daily Standup Template

## Page Structure

The Notion page serves as a running log of daily standups. Each invocation appends a new day's entry.

## Entry Format (Korean)

Each daily entry follows this format as a Notion block:

```
## 📅 2026-03-18 (화)

### ✅ 어제 한 일
- [PROJ-123] 사용자 인증 API 리팩토링 완료
- [PROJ-124] 코드 리뷰 피드백 반영
- README 문서 업데이트

### 📋 오늘 할 일
- [PROJ-125] 결제 모듈 연동 시작
- [PROJ-126] 단위 테스트 작성
- 팀 아키텍처 미팅 참석

### ⚠️ 이슈 / 블로커
- [PROJ-127] 외부 API 응답 지연으로 성능 테스트 보류 중
- 스테이징 환경 배포 파이프라인 불안정
```

## Notion API Notes

- Use `notion-update-page` to append blocks to the target page
- Use heading_2 for date headers
- Use heading_3 for section headers (어제 한 일 / 오늘 할 일 / 이슈)
- Use bulleted_list_item for each item
- Jira issue keys should be included in brackets where available
- If no issues/blockers exist, write "없음" under the section
