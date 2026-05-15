# tech-brief-plugin

글로벌(Hacker News · GitHub Trending · Product Hunt) + 한국(GeekNews · 테크 매체) hot 신호를 cross-reference해 SW 엔지니어용 한국어 일일 브리핑을 생성하는 Claude Code 플러그인입니다.

## 구성 skill

### 1. `tech-brief` — 매일 호출
- Tier-1 6 sources 병렬 수집 + 조건부 Tier-2 4 sources
- URL canonical dedupe, cross-validated / global_only / korean_only 등급
- 도메인 분류 (AI / Backend / Infra / DevTools / Web / Security / Korea / Misc) + tilt 가중치
- TL;DR + Top stories + 도메인 섹션 + Trending repos + Korea-only + 메타 하단 구조
- vault 자동 저장 + chat 전체 본문 출력

### 2. `tech-weekly-digest` — 주간/월간 롤업
- vault frontmatter 파싱 기반 (재수집 X — 호출당 비용 매우 낮음)
- recurring stories, WoW 도메인 트렌드, 누적 trending repos, 주간 테마, 한국 시점 하이라이트

## 트리거 표현

### tech-brief (일일)
- 직접: `tech-brief`, "테크 브리핑", "테크 브리프"
- 데일리: "오늘의 SW 뉴스", "오늘의 개발자 뉴스", "오늘의 테크"
- "지금" 계열: "지금 SW 트렌드", "지금 핫한 깃허브", "지금 SWE 뜨는 거"
- Source-기반: "GeekNews 요약", "긱뉴스 요약", "Hacker News 핫한 거"
- 간접: "개발자 뉴스 브리핑", "최근 핫한 SW", "오늘 SWE 핫이슈"

### tech-weekly-digest (주간/월간)
- 주간: "주간 테크 정리", "이번 주 SW 다이제스트", "주간 개발자 뉴스 롤업"
- 회고: "지난 주 테크 뉴스 요약", "지난 주 SW 정리"
- 월간: "월간 테크 다이제스트", "지난 한 달 SW 트렌드"

## 설치

`wooksang-marketplace`에 등록되어 있어 다음 명령으로 설치:

```
/plugin marketplace add today8934/wooksang-marketplace
/plugin install tech-brief-plugin@wooksang-marketplace
```

## 요구사항

- **Tavily MCP** (필수): hot 신호 collection 및 GitHub Trending / Product Hunt extract에 사용.
  ```bash
  claude mcp add tavily ...
  ```
- WebFetch / WebSearch 도구 (Claude Code 기본 제공)

## 설정

`~/.claude/tech-brief.local.md` (선택, 별도 위치로 오버라이드할 때만):

```yaml
---
vault_path: ~/workspace/wooksang-marketplace-documents
include_tier2: true
weekly_anchor_day: monday
---
```

기본값: `vault_path: ~/workspace/wooksang-marketplace-documents`, `include_tier2: true`, `weekly_anchor_day: monday`.

## Vault 구조

```
<vault_path>/tech-brief/
├── daily/
│   └── YYYY-MM-DD.md       # KST 날짜
└── weekly/
    └── YYYY-Www.md          # ISO week
```

wooksang-marketplace 플러그인들은 모두 `~/workspace/wooksang-marketplace-documents/<plugin>/` 하위에 산출물을 저장하므로 `overnight-market-report-plugin`·`backend-jobs-brief-plugin`·`musinsa-brief-plugin`·`kr-market-report-plugin`과 같은 vault를 자연스럽게 공유합니다 (각 플러그인이 자기 하위 디렉토리만 사용해 충돌 없음).

## 출력 예시

`tech-brief` 호출 시:
1. Tier-1 6 source 병렬 수집 (chat에 progress 표시)
2. 조건부 Tier-2 trigger 평가 + 추가 fan-out
3. dedupe → cross-validation → score → section 할당
4. vault에 markdown 파일 저장
5. chat에 전체 보고서 본문 + 마지막 줄 file path footer 출력

## 비용 프로필

- `tech-brief`: 호출당 7-9 tool calls (Tier-1 6 + 조건부 Tier-2 1-3)
- `tech-weekly-digest`: vault 파일 read만 — 매우 낮음

## 라이선스

MIT
