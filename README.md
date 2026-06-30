# Yunjae Research ver1

웹 + 구글 드라이브를 함께 검색해 교차검증하고, **요약 → 상세 → 출처(링크)** 3단 보고서로 정리하는 Claude Code 자료서칭 스킬.

## 설치

이 폴더(`yunjae-research-ver1`)를 아래 위치에 두면 됩니다.

```
~/.claude/skills/yunjae-research-ver1/SKILL.md
```

- macOS / Linux: `~/.claude/skills/`
- Windows: `C:\Users\<사용자>\.claude\skills\`

### git으로 받기

```bash
cd ~/.claude/skills
git clone <이 저장소 주소> yunjae-research-ver1
```

이미 있으면 업데이트는:

```bash
cd ~/.claude/skills/yunjae-research-ver1
git pull
```

## 사용

Claude Code에서:

```
/yunjae-research-ver1 2026년 반도체 보조금 정책 비교
```

또는 자연어로 — "삼성전자 배당정책 자료 찾아줘", "구글드라이브에서 작년 인사평가 자료 찾아줘".

## 구글 드라이브 검색 (선택)

드라이브 검색을 쓰려면 **각자 본인 계정으로 한 번 인증**해야 합니다.

```
/mcp  →  Google Drive 선택  →  로그인  →  권한 허용
```

> 이 스킬은 "드라이브를 검색한다"는 기능 정의만 담고 있습니다. 실제 접근 권한·데이터는 인증한 본인 계정의 것입니다.
