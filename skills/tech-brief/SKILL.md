---
name: tech-brief
description: 글로벌(Hacker News·GitHub Trending·Product Hunt) + 한국(GeekNews·테크 매체) hot 신호를 Tavily·WebSearch·WebFetch로 병렬 수집·cross-reference해 SW 엔지니어용 한국어 일일 브리핑을 만듭니다. 사용자가 "테크 브리핑", "tech-brief", "오늘의 SW 뉴스", "오늘의 개발자 뉴스", "지금 핫한 깃허브", "지금 SW 트렌드", "GeekNews 요약", "긱뉴스 요약", "Hacker News 핫한 거", "오늘 SWE 핫이슈", "오늘의 GitHub Trending", "오늘 핫한 repo", "오늘의 테크", "개발자 뉴스 브리핑", "최근 핫한 SW", "지금 SWE 뜨는 거", "지금 핫한 SW" 같은 직·간접 표현을 쓸 때 반드시 이 skill을 실행하세요. 단순 URL 조회가 아니라 글로벌+한국 신호를 cross-reference해 TL;DR + cross-validated top stories + 도메인 섹션(AI/Backend·Infra·DevTools/Web/Security) + Trending repos + 한국 헤드라인 구조의 종합 브리핑이 필요한 모든 상황에서 트리거합니다. 매일 vault에 markdown 파일로 저장 + chat에 전체 본문 출력.
---

# Tech Brief — Daily

글로벌 + 한국 SW 핫이슈를 cross-reference해 SW 엔지니어용 한국어 일일 브리핑을 vault에 저장하고 chat에 전체 본문 출력합니다.

## 핵심 원리
- **2-tier source**: Tier-1 6 always-on (6 parallel) + Tier-2 4 conditional
- **Cross-validation**: 글로벌+한국 양쪽에서 뜬 이슈를 최고 신호로 부각
- **Domain tilt**: AI/backend/devtools 1.20× / infra 1.15× / security/korea 1.10× / web 0.85× (사용자: generalist with light tilt)
- **시계열 carryover**: 어제·그제 cross_validated였던 이슈는 오늘 짧게 처리 (3일 연속 동일 헤드라인 방지)

## 출력 위치

vault에 markdown 파일 저장 + chat에 전체 본문 출력 (frontmatter 제외).

---

## Step 0. Preflight

### 0.1 Tavily MCP 도구 로드

`ToolSearch` 도구로 Tavily MCP 도구 2개 로드 시도:

```
ToolSearch(query="select:mcp__tavily__tavily_search,mcp__tavily__tavily_extract", max_results=2)
```

- 성공 (2개 도구 스키마 반환) → 0.2로 진행
- 실패 → 다음 메시지를 출력하고 즉시 halt:

  > Tavily MCP가 등록되지 않아 tech-brief를 실행할 수 없습니다.
  > 아래 명령으로 Tavily MCP를 설치해 주세요:
  > ```bash
  > claude mcp add tavily <Tavily API key 방법 참조>
  > ```
  > 설치 후 세션을 재시작하고 다시 실행해 주세요.

### 0.2 Vault path 결정

wooksang-marketplace 플러그인들이 생성한 모든 문서는 `~/workspace/wooksang-marketplace-documents/<plugin>/` 하위로 모입니다. 이 skill은 `tech-brief` 하위에 daily/weekly 디렉토리를 사용합니다.

1. `Read(~/.claude/tech-brief.local.md)` 시도. 존재하고 YAML frontmatter `vault_path` 있으면 사용 (사용자가 명시적으로 별도 위치를 원하는 경우만). 없으면 default `~/workspace/wooksang-marketplace-documents`
2. Target 디렉토리: `<vault_path>/tech-brief/daily/` 와 `<vault_path>/tech-brief/weekly/`
3. `Bash(mkdir -p <vault_path>/tech-brief/daily <vault_path>/tech-brief/weekly)` 실행
4. 쓰기 권한 없으면 (`mkdir` 실패) `~/Documents/tech-brief-fallback/`로 fallback + chat에 경고

### 0.3 시간 컨텍스트

오늘 KST 날짜·요일·ISO week 결정. 예: `date_kst="2026-04-25"`, `day_of_week_ko="토요일"`, `week_iso="2026-W17"`.

### 0.4 시계열 carryover 후보 수집

vault에서 어제·그제 daily 파일 읽기 (있는 경우만):
```
Read(<vault_path>/tech-brief/daily/<yesterday>.md, limit=80)  # frontmatter만
Read(<vault_path>/tech-brief/daily/<2-days-ago>.md, limit=80)
```

각 frontmatter `top_stories[]`에서 `tier == cross_validated`인 항목의 `url`을 `prev_carryover_urls` set에 누적. 파일 미존재면 빈 set.

---

## Step 1. Tier-1 Fan-out — 6 parallel calls (한 메시지에 동시 호출)

**반드시 한 메시지 안에 병렬로 6개 도구 호출**. 순차 호출 금지.

| # | 도구 | 파라미터 |
|---|---|---|
| 1 | `WebFetch` | url=`https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30`, prompt="Return JSON: list of top stories with title, url, points, num_comments, created_at" |
| 2 | `mcp__tavily__tavily_extract` | urls=`["https://github.com/trending?since=daily"]`, extract_depth=`"basic"` |
| 3 | `WebFetch` | url=`https://news.hada.io/`, prompt="Return list of top items: Korean title, url, score, comment count, posting time" |
| 4 | `mcp__tavily__tavily_search` | query=`"trending software developer news"`, time_range=`"day"`, topic=`"news"`, max_results=12 |
| 5 | `mcp__tavily__tavily_search` | query=`"한국 개발자 IT 테크 뉴스"`, time_range=`"day"`, max_results=10 |
| 6 | `mcp__tavily__tavily_extract` | urls=`["https://www.producthunt.com/leaderboard/daily"]`, extract_depth=`"basic"` |

각 호출 timeout 15s 가정. 실패한 호출은 `sources_unavailable` 배열에 source label 누적.

---

## Step 2. 결과 Normalize

각 source 결과를 표준 항목으로 변환:

```yaml
title: "원문 제목"
ko_title: "한국어 의역"     # English source인 경우만 (한국어 source는 그대로)
url: "canonical URL"
source: "HN" | "GH-Trending" | "GeekNews" | "Tavily-Global" | "Tavily-Korea" | "ProductHunt" | ...
signal:
  hn_points: 234
  hn_comments: 89
  gh_stars_today: 1240
  gh_total_stars: 15000
  ph_upvotes: 320
  geeknews_score: 18
  lobsters_score: 32
collected_at: "2026-04-25T07:30:00+09:00"
```

`canonical_url` = lower → strip query params(`utm_*`, `ref`, `ref_src`, `fbclid`) → remove `www.` prefix → strip trailing slash.

---

## Step 3. Tier-2 Trigger 평가

Tier-1 결과를 스캔해 다음 4개 trigger 조건 평가:

| Trigger 키 | 조건 | 추가 호출 |
|---|---|---|
| `openai_release` | 제목/excerpt에 `OpenAI`, `Anthropic`, `Google` 신규 모델·기능 언급 ≥1 | `WebFetch`로 해당사 official blog (예: `https://openai.com/blog`, `https://www.anthropic.com/news`, `https://blog.google/technology/`) |
| `launch_pattern` | `Show HN:`, `Launch HN:`, `launches`, `releases` 패턴 ≥3 | `mcp__tavily__tavily_extract` urls=`["https://www.producthunt.com/categories/artificial-intelligence", "https://www.producthunt.com/categories/productivity"]` |
| `signal_thin` | dedupe 후 unique items < 15 | `WebFetch` url=`https://lobste.rs/hottest.json`, prompt="Return JSON list: title, url, score" |
| `korean_policy` | 한국 source(GeekNews, Tavily-Korea)에서 `AI 기본법`, `개인정보보호위`, `방송통신위`, `과기정통부` 정책 키워드 검출 | `mcp__tavily__tavily_search` query=`"한국 AI 정책 IT 규제"`, time_range=`"7d"`, max_results=8 |

발동된 trigger들을 한 메시지에 병렬 호출. 발동된 키 목록을 `themes` 변수에 보관 (frontmatter `themes`에 기록).

---

## Step 4. Dedupe + Cross-validation 등급

### 4.1 URL Dedupe

같은 `canonical_url`은 1개 항목으로 합치고 `appeared_in: [source_label, ...]` 누적. signal은 source별로 모두 보존.

### 4.2 Title Jaccard Merge (URL 다른 동일 이슈)

URL이 다른 항목들 사이에서:
- 두 항목의 title을 lowercase + tokenize (whitespace split)
- Jaccard similarity = `|A ∩ B| / |A ∪ B|` ≥ 0.6
- 같은 day(±1일)
- → 동일 이슈로 merge

애매하면 별도(false-merge보다 false-split이 안전).

### 4.3 Cross-validation 등급

```python
GLOBAL_SOURCES = {"HN", "GH-Trending", "ProductHunt", "Tavily-Global", "Lobsters"}
KOREAN_SOURCES = {"GeekNews", "Tavily-Korea"}

global_hit = bool(item.appeared_in ∩ GLOBAL_SOURCES)
korean_hit = bool(item.appeared_in ∩ KOREAN_SOURCES)

if global_hit and korean_hit:  tier = "cross_validated"
elif global_hit:               tier = "global_only"
elif korean_hit:               tier = "korean_only"
```

---

## Step 5. Domain 분류

각 항목의 title + excerpt를 키워드 매칭(대소문자 무관)해 8개 도메인 중 1개 할당.

| Domain | 키워드 |
|---|---|
| `ai` | LLM, GPT, Claude, Anthropic, OpenAI, Gemini, model, embedding, RAG, agent, ML, transformer, fine-tun, Cursor, Copilot, Claude Code, AGI, multimodal, vision-language |
| `backend` | Java, Kotlin, Spring, JVM, Python, Go, Rust, FastAPI, Django, gRPC, GraphQL, queue, Kafka, Postgres, MySQL, Redis, ORM, microservice, distributed |
| `infra` | Kubernetes, K8s, Docker, AWS, GCP, Azure, Terraform, observability, OpenTelemetry, Grafana, Prometheus, SRE, IaC, CI/CD |
| `devtools` | IDE, VSCode, JetBrains, IntelliJ, compiler, linter, formatter, CLI, debugger, build tool, package manager, npm, pnpm, cargo |
| `web` | React, Vue, Svelte, Solid, Next.js, Astro, Nuxt, Tailwind, CSS, HTML, browser, frontend, DOM, WebGL, WASM |
| `security` | CVE, exploit, vulnerability, zero-day, breach, supply-chain, RCE, XSS, encryption, OAuth, JWT, MFA, ransomware |
| `korea` | 한국 회사·정책·규제·문화 컨텍스트 (Tavily-Korea + GeekNews local items) |
| `misc` | 위 카테고리 매칭 안 됨 |

다중 매칭 우선순위: `ai > security > backend > infra > devtools > web > korea > misc`.

---

## Step 6. Score 계산

```python
def signal_score(item):
    s = 0.0
    if "HN" in item.appeared_in:           s += log1p(item.hn_points + item.hn_comments * 1.5)
    if "GH-Trending" in item.appeared_in:  s += log1p(item.gh_stars_today) * 1.2
    if "ProductHunt" in item.appeared_in:  s += log1p(item.ph_upvotes) * 0.8
    if "GeekNews" in item.appeared_in:     s += log1p(item.geeknews_score) * 1.5
    if "Lobsters" in item.appeared_in:     s += log1p(item.lobsters_score) * 0.6
    return s

cv_bonus = 2.0 if tier == "cross_validated" else 1.0

tilt = {
    "ai":       1.20,
    "backend":  1.20,
    "infra":    1.15,
    "devtools": 1.20,
    "security": 1.10,
    "korea":    1.10,
    "web":      0.85,
    "misc":     1.00,
}[item.domain]

final_score = signal_score * cv_bonus * tilt
```

---

## Step 7. Section 할당 (위→아래 우선)

```
1. 🚀 TL;DR             — final_score top 3-5의 한 줄 헤드라인
2. 🔥 Top stories       — tier == cross_validated, top 1-3 (deep, 3-5문장)
3. 🤖 AI / ML           — domain == ai (Top stories 제외), top 3-5
4. 💻 Backend·Infra·DevTools — domain ∈ {backend, infra, devtools}, top 3-5
5. 🌐 Web · Mobile      — domain == web, top 1-3 (light)
6. 🔐 Security          — domain == security, top 1-3
7. 🆕 New releases & launches — Product Hunt + "Show HN:" + 공식 release, top 3-5
8. 📦 GitHub Trending   — source == GH-Trending top 5-10
9. 🇰🇷 Korea-only        — tier == korean_only, top 3-5
──────────
10. 📚 출처 / 데이터 품질 / 수집 도구
```

중복 방지: 한 항목이 여러 섹션 후보면 위쪽 섹션이 우선. 예: AI repo가 GH-Trending에도 있으면 🤖 AI에 본문 두고 📦에선 한 줄 cross-link.

빈 섹션 collapse:
- items == 0 → 섹션 헤더·본문 모두 omit
- 1 ≤ items < min_threshold (ai/backend/devtools 2, security/web 1) → 섹션 출력하되 "이 시점 큰 이슈 없음, [item 제목] 1건만 언급" 한 줄

`prev_carryover_urls`에 있는 url은 섹션 안에서 short-form 처리 (1줄 + "(어제 진행 사항)" suffix).

---

## Step 8. 한국어 의역

영어 source 항목은 `ko_title` 의역. 보고서 본문 헤드라인은 `ko_title` 사용, 원제는 괄호로 병기:
```
**Cursor 2.0 출시 — multi-agent 편집 모드 추가** (원제: "Cursor 2.0: introducing multi-agent editing")
```

---

## Step 9. Markdown 생성 + vault 저장

### 9.1 Frontmatter 작성

```yaml
---
skill: tech-brief
version: 0.1.0
generated_at: <ISO8601 KST>
date_kst: <YYYY-MM-DD>
day_of_week_ko: "토요일"
period: daily

sources_used: [HN, GH-Trending, GeekNews, Tavily-Global, Tavily-Korea, ProductHunt]
sources_unavailable: []
tier2_triggered: []

total_items_collected: N
items_after_dedupe: N
items_in_report: N

tl_dr:
  - "..."

top_stories:
  - title: "..."
    ko_title: "..."
    url: "..."
    tier: cross_validated
    domain: ai
    score: 12.4
    appeared_in: [HN, GeekNews, ...]

domain_breakdown:
  ai: N
  backend: N
  infra: N
  devtools: N
  web: N
  security: N
  korea: N
  misc: N
  trending_repos: N

trending_repos:
  - full_name: "owner/repo"
    url: "..."
    stars_today: N
    total_stars: N
    description_ko: "..."
    domain: ai

themes: [...]

prev_day_carryover:
  - url: "..."
    handling: "오늘은 진행사항만 1줄"

tilt_applied:
  ai: 1.20
  backend: 1.20
  infra: 1.15
  devtools: 1.20
  security: 1.10
  korea: 1.10
  web: 0.85
  misc: 1.00

tools_invoked:
  mcp__tavily__tavily_search: N
  mcp__tavily__tavily_extract: N
  WebFetch: N
---
```

### 9.2 Body 작성

```markdown
# 🚀 Tech Brief — <date_kst> (<day_of_week_ko>)

> **TL;DR**
> 1. ...
> 2. ...

---

## 🔥 Top stories — 글로벌+한국 cross-validated

### 1. **<ko_title>** (원제: <original>)
- 🏷️ <도메인> · 🌍 글로벌+한국 cross-validated
- 📊 출처: HN(점수 N·댓글 N), GeekNews(점수 N), ...
- 🔗 <url>

> 3-5 문장 요약. 한국 커뮤니티 반응(GeekNews) 별도 한 줄.

### 2. ...

---

## 🤖 AI / ML
- **<ko_title>** — 1-2문장 요약. (HN N점·N댓 · [link](url))

## 💻 Backend · Infra · DevTools
- ...

## 🌐 Web · Mobile (light)
- ...

## 🔐 Security
- ...

## 🆕 New releases & launches
- ...

## 📦 GitHub Trending (Daily)
| Repo | Today ⭐ | 한 줄 설명 (한국어) |
|---|---|---|
| owner/repo | +N | ... |

## 🇰🇷 Korea-only 헤드라인
- ...

---

## 📚 출처 / 데이터 품질 / 수집 도구

### 사용 source
- ✅ Hacker News (front_page, N items)
- ✅ GitHub Trending (daily, N items)
- ✅ GeekNews top (top N)
- ✅ Tavily Global (N hits, time_range=day)
- ✅ Tavily Korea (N hits)
- ✅ Product Hunt (daily leaderboard, N items)
- ⚠️ Lobsters: skipped (Tier-2 trigger 미발동)

### 수집 통계
- 총 N → dedupe 후 N → 최종 보고서 N

### 시계열 메모
- 어제(<yesterday>) cross-validated였던 "<title>"는 오늘 진행사항만 1줄 처리.

### 🛠️ 도구 사용
- `mcp__tavily__tavily_search` × N
- `mcp__tavily__tavily_extract` × N
- `WebFetch` × N
```

### 9.3 vault 저장

```
Write(<vault_path>/tech-brief/daily/<date_kst>.md, <full content with frontmatter + body>)
```

---

## Step 10. Chat 출력

vault에 저장한 markdown body(frontmatter 제외) 그대로 chat에 출력. 마지막에 footer:
```
─────────────
📁 저장: <vault_path>/tech-brief/daily/<date_kst>.md
```

---

## Error Handling

| 시나리오 | 동작 |
|---|---|
| Tier-1 source 실패 | `sources_unavailable`에 기록, 4/6 ≥ 성공이면 부분 보고서 발행 (📚 섹션에 명시) |
| Tier-1 < 4/6 성공 | abort, "신호 부족(N/6 성공). 잠시 후 재시도 권장" + 실패 source 표시 |
| Tier-2 실패 | 조용히 skip, `sources_unavailable` 기록 |
| 모든 source 0 items | abort, "오늘 hot 신호 없음 — 토요일/공휴일이거나 일시적 이슈" |
| GH Trending 파싱 실패 | fallback `mcp__tavily__tavily_search` query=`"github trending repos today"` |
| Vault path 미존재 | `mkdir -p` 자동 생성 |
| Vault 쓰기 권한 없음 | `~/Documents/tech-brief-fallback/` fallback + 경고 |
| `.local.md` 형식 오류 | warn + default 사용 |
| HN Algolia API 응답 형식 변경 | 빈 배열 fallback + sources_unavailable 등록 |
