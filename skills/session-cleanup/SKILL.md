---
name: session-cleanup
description: Claude Code 세션 정리 도구. 최근 N분 이내 생성된 세션 또는 N일 이상 지난 오래된 세션을 찾아 목록을 보여주고, 사용자 확인 후 제거한다. "/session-cleanup", "세션 정리", "세션 삭제", "오래된 세션", "최근 세션 삭제" 등의 요청 시 반드시 이 스킬을 사용할 것.
---

# Session Cleanup

Claude Code의 `~/.claude/projects/` 디렉토리에 쌓인 세션 파일(.jsonl)과 관련 디렉토리(subagents, tool-results)를 정리하는 스킬.

세션이 많이 쌓이면 디스크 공간을 상당히 차지할 수 있다(수백 MB ~ 수 GB). 이 스킬은 불필요한 세션을 안전하게 식별하고 제거하는 워크플로우를 제공한다.

## 세션 파일 구조

```
~/.claude/projects/
├── <project-name>/
│   ├── <uuid>.jsonl          ← 메인 세션 파일
│   ├── <uuid>/
│   │   ├── subagents/*.jsonl ← 서브에이전트 로그
│   │   └── tool-results/     ← 도구 실행 결과
│   └── memory/               ← 절대 삭제 금지!
```

## 워크플로우

### Step 1: 모드 선택

사용자에게 두 가지 모드 중 하나를 선택하게 한다:

1. **최근 세션 정리** (recent) — 최근 N분 이내에 생성/수정된 세션 제거 (실수로 만든 세션, 테스트 세션 등)
2. **오래된 세션 정리** (old) — N일 이상 지난 세션 제거 (더 이상 필요 없는 과거 세션)

사용자가 인자로 모드와 값을 함께 전달할 수 있다:
- `/session-cleanup recent 30` → 최근 30분 이내 세션
- `/session-cleanup old 30` → 30일 이상 지난 세션

### Step 2: 대상 세션 탐색

선택된 모드에 따라 `find` 명령으로 대상 파일을 탐색한다.

**최근 N분 이내 세션:**
```bash
find ~/.claude/projects -maxdepth 2 -type f -name '*.jsonl' \
  ! -path '*/memory/*' ! -path '*/subagents/*' -mmin -{N}
```

**N일 이상 지난 세션:**
```bash
find ~/.claude/projects -maxdepth 2 -type f -name '*.jsonl' \
  ! -path '*/memory/*' ! -path '*/subagents/*' -mtime +{N}
```

### Step 3: 탐색 결과 표시

사용자에게 다음 정보를 포함한 테이블을 보여준다:

| 항목 | 설명 |
|------|------|
| 프로젝트명 | 경로에서 추출 (예: `analytics-v2`) |
| 세션 ID | UUID 앞 8자리 |
| 수정일시 | 마지막 수정 시간 |
| 크기 | 파일 크기 (서브에이전트/tool-results 포함) |

하단에 총 파일 수와 총 크기를 요약한다.

아래 스크립트를 사용하여 정보를 수집한다:

```bash
# 예시: 30일 이상 지난 세션 목록 (프로젝트명, 세션ID, 날짜, 크기)
find ~/.claude/projects -maxdepth 2 -type f -name '*.jsonl' \
  ! -path '*/memory/*' ! -path '*/subagents/*' -mtime +30 \
  -exec stat -f '%Sm %z %N' -t '%Y-%m-%d %H:%M' {} \; | \
  sort -t' ' -k1,2 | \
  while read date time size path; do
    project=$(echo "$path" | sed 's|.*/projects/||; s|/.*||; s|-Users-[^-]*-Projects-||; s|-Users-[^-]*-||')
    uuid=$(basename "$path" .jsonl)
    short_uuid="${uuid:0:8}"
    dir_path="$(dirname "$path")/$uuid"
    if [ -d "$dir_path" ]; then
      total_size=$(du -sh "$dir_path" 2>/dev/null | cut -f1)
      echo "$project | $short_uuid | $date $time | ${size}B + dir:${total_size}"
    else
      echo "$project | $short_uuid | $date $time | ${size}B"
    fi
  done
```

### Step 4: 사용자 확인

**반드시** 삭제 전에 사용자에게 확인을 받는다. 다음 내용을 명확히 안내한다:

- 삭제될 세션 수
- 해제될 디스크 공간 (추정)
- 현재 실행 중인 세션은 제외됨을 안내 (recent 모드에서)
- `memory/` 디렉토리는 절대 영향받지 않음을 안내

### Step 5: 삭제 실행

사용자가 확인하면 삭제를 실행한다.

**최근 N분 이내 세션 삭제:**
```bash
# 1. 세션 디렉토리 삭제 (subagents, tool-results 포함)
find ~/.claude/projects -maxdepth 2 -type d \
  -regex '.*/[0-9a-f]+-[0-9a-f]+-[0-9a-f]+-[0-9a-f]+-[0-9a-f]+' \
  ! -path '*/memory/*' -mmin -{N} \
  -exec rm -rf {} +

# 2. 메인 세션 파일 삭제
find ~/.claude/projects -maxdepth 2 -type f -name '*.jsonl' \
  ! -path '*/memory/*' ! -path '*/subagents/*' -mmin -{N} -delete
```

**N일 이상 지난 세션 삭제:**
```bash
# 1. 세션 디렉토리 삭제
find ~/.claude/projects -maxdepth 2 -type d \
  -regex '.*/[0-9a-f]+-[0-9a-f]+-[0-9a-f]+-[0-9a-f]+-[0-9a-f]+' \
  ! -path '*/memory/*' -mtime +{N} \
  -exec rm -rf {} +

# 2. 메인 세션 파일 삭제
find ~/.claude/projects -maxdepth 2 -type f -name '*.jsonl' \
  ! -path '*/memory/*' ! -path '*/subagents/*' -mtime +{N} -delete
```

### Step 6: 결과 보고

삭제 완료 후 다음을 보고한다:
- 삭제된 세션 수
- 해제된 디스크 공간
- 남은 세션 수

## 안전 장치

1. **memory 디렉토리 보호**: 모든 `find` 명령에 `! -path '*/memory/*'` 조건 포함
2. **사용자 확인 필수**: 삭제 전 반드시 확인 받기
3. **현재 세션 보호**: 최근 모드에서는 현재 대화 세션이 포함될 수 있으므로 경고 표시
4. **Dry-run 우선**: 항상 목록을 먼저 보여주고, 확인 후에만 삭제 실행
5. **빈 프로젝트 디렉토리**: 세션 삭제 후 빈 프로젝트 디렉토리는 그대로 둔다

## 주의사항

- 세션 파일에는 대화 히스토리가 포함되어 있어, 삭제하면 `claude --resume`으로 복구 불가
- 디스크 공간이 급하지 않다면 오래된 세션부터 정리하는 것을 권장
- 특정 프로젝트의 세션만 정리하고 싶다면 사용자에게 프로젝트 필터링 옵션을 제안
