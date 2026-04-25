# Tech Brief Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `tech-brief-plugin` 레포에 daily(`tech-brief`) + weekly digest(`tech-weekly-digest`) 두 skill을 구현하고 `wooksang-marketplace`에 등록해 설치 가능하게 만든다.

**Architecture:** 두 skill의 plugin. SKILL.md는 Claude에게 내리는 프롬프트(마크다운)이므로 전통적 unit test는 불가능. 검증은 (1) JSON/YAML 구문 validation, (2) frontmatter 스키마 일치 확인, (3) 실제 Claude Code 세션에서 트리거 키워드로 발동 후 vault 출력 확인으로 수행한다.

**Tech Stack:** Markdown (SKILL.md, README) · JSON (plugin.json, marketplace.json) · Bash (`jq` JSON validation, `python3 -c "import yaml"` frontmatter validation) · git · gh CLI (원격 repo)

---

## File Structure

새 레포 `tech-brief-plugin/` (이미 git init + spec commit 완료):

```
tech-brief-plugin/
├── .claude-plugin/
│   └── plugin.json                    # 플러그인 메타데이터
├── skills/
│   ├── tech-brief/
│   │   └── SKILL.md                   # daily skill 본문
│   └── tech-weekly-digest/
│       └── SKILL.md                   # weekly digest skill 본문
├── README.md                           # 사용자 안내
├── LICENSE                             # MIT
├── .gitignore                          # 이미 commit됨
└── docs/
    └── superpowers/
        ├── specs/2026-04-25-tech-brief-plugin-design.md   # 이미 commit됨
        └── plans/2026-04-25-tech-brief-plugin.md          # 이 파일
```

변경될 기존 파일:
- `/Users/wooksangryu/workspace/wooksang-marketplace/.claude-plugin/marketplace.json` — `plugins` 배열에 3번째 항목 추가

**책임 분담:**
- `plugin.json`: 이름·버전·설명·키워드 (Claude Code 플러그인 매니페스트)
- `tech-brief/SKILL.md`: frontmatter(트리거) + 본문(Phase A~G 실행 순서, source catalog, dedupe·score·section 알고리즘, frontmatter 스키마, error handling)
- `tech-weekly-digest/SKILL.md`: frontmatter + 본문(period 결정, glob, frontmatter parsing, aggregation, output)
- `README.md`: 설치 방법 + 트리거 예시 + MCP 요구사항 + `.local.md` 설정
- `marketplace.json`: 외부 레포 참조 등록 (3번째 plugin 항목)

---

## Task 1: `LICENSE` (MIT) 추가

**Files:**
- Create: `/Users/wooksangryu/workspace/tech-brief-plugin/LICENSE`

- [ ] **Step 1: 기존 플러그인 LICENSE를 복사**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
cp /Users/wooksangryu/workspace/arsenal-brief-plugin/LICENSE LICENSE
```

- [ ] **Step 2: 내용 확인**

```bash
head -3 /Users/wooksangryu/workspace/tech-brief-plugin/LICENSE
```

Expected: `MIT License` 헤더와 `Copyright (c) <year> 류욱상` 표시. 연도가 2025 이전이면 2026으로 수정.

- [ ] **Step 3: 커밋**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git add LICENSE
git commit -m "chore: add MIT license"
```

---

## Task 2: `.claude-plugin/plugin.json` 생성

**Files:**
- Create: `/Users/wooksangryu/workspace/tech-brief-plugin/.claude-plugin/plugin.json`

- [ ] **Step 1: 디렉토리 생성**

```bash
mkdir -p /Users/wooksangryu/workspace/tech-brief-plugin/.claude-plugin
```

- [ ] **Step 2: `plugin.json` 작성**

파일 전체 내용:
```json
{
  "name": "tech-brief-plugin",
  "version": "0.1.0",
  "description": "글로벌(Hacker News·GitHub Trending·Product Hunt) + 한국(GeekNews·테크 매체) hot 신호를 Tavily·WebSearch·WebFetch로 병렬 수집·cross-reference해 SW 엔지니어용 한국어 일일 브리핑을 생성. 2-tier source 구조(always-on 6개 + 조건부 4개), URL canonical dedupe + cross-validated 등급 분류, 도메인별 키워드 분류·tilt(AI/backend/devtools 1.20×, web 0.85×), 어제 carryover 짧게 처리(시계열 안정성). 주간/월간 롤업 skill(tech-weekly-digest)이 vault frontmatter 파싱으로 recurring stories·WoW 도메인 트렌드 합산.",
  "author": {
    "name": "류욱상",
    "email": "wooksang.ryu@musinsa.com",
    "url": "https://github.com/today8934"
  },
  "license": "MIT",
  "keywords": [
    "tech-brief",
    "swe",
    "daily-digest",
    "hacker-news",
    "github-trending",
    "product-hunt",
    "geeknews",
    "tavily",
    "korean",
    "weekly-digest",
    "cross-reference"
  ]
}
```

- [ ] **Step 3: JSON 유효성 검증**

```bash
jq . /Users/wooksangryu/workspace/tech-brief-plugin/.claude-plugin/plugin.json > /dev/null && echo OK
```

Expected: `OK` 출력. 에러 발생 시 JSON 구문 오류 위치 수정.

- [ ] **Step 4: 커밋**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git add .claude-plugin/plugin.json
git commit -m "feat: add plugin manifest"
```

---

## Task 3: `tech-brief/SKILL.md` 작성

**Files:**
- Create: `/Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-brief/SKILL.md`

- [ ] **Step 1: 디렉토리 생성**

```bash
mkdir -p /Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-brief
```

- [ ] **Step 2: `SKILL.md` 파일 작성**

파일 전체 내용:

````markdown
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

1. `Read(~/.claude/tech-brief.local.md)` 시도. 존재하고 YAML frontmatter `vault_path` 있으면 사용. 없으면 default `~/Documents/vault`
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
````

- [ ] **Step 3: 파일 길이 sanity check**

```bash
wc -l /Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-brief/SKILL.md
```

Expected: 280+ lines (frontmatter + 본문 충분히 작성됨).

- [ ] **Step 4: YAML frontmatter 유효성 검증**

```bash
python3 -c "
import yaml, sys
with open('/Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-brief/SKILL.md') as f:
    content = f.read()
parts = content.split('---', 2)
if len(parts) < 3:
    sys.exit('No frontmatter delimiters')
fm = yaml.safe_load(parts[1])
assert fm.get('name') == 'tech-brief', f'name mismatch: {fm.get(\"name\")}'
assert 'description' in fm and len(fm['description']) > 200, 'description too short'
print('OK frontmatter valid:', fm['name'])
"
```

Expected: `OK frontmatter valid: tech-brief`. 실패 시 frontmatter 구문 수정.

- [ ] **Step 5: 커밋**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git add skills/tech-brief/SKILL.md
git commit -m "feat: add tech-brief daily skill"
```

---

## Task 4: `tech-weekly-digest/SKILL.md` 작성

**Files:**
- Create: `/Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-weekly-digest/SKILL.md`

- [ ] **Step 1: 디렉토리 생성**

```bash
mkdir -p /Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-weekly-digest
```

- [ ] **Step 2: `SKILL.md` 파일 작성**

파일 전체 내용:

````markdown
---
name: tech-weekly-digest
description: tech-brief 플러그인이 vault에 쌓아둔 daily 보고서들을 주간 또는 월간 롤업 보고서로 합성합니다. vault YAML frontmatter (top_stories, themes, domain_breakdown, trending_repos)를 파싱해 recurring stories · WoW(week-over-week) 도메인 트렌드 · 주간 테마 · 누적 trending repos · 한국 시점 하이라이트를 요약합니다. 사용자가 "주간 테크 정리", "이번 주 SW 다이제스트", "지난 주 테크 뉴스 요약", "월간 테크 다이제스트", "주간 개발자 뉴스 롤업", "지난 한 달 SW 트렌드", "이번 주 테크 트렌드", "지난 주 SW 정리", "tech-weekly-digest" 같은 표현을 쓸 때 트리거하세요. 단일 daily는 tech-brief를 사용하고, 이 skill은 **기간 집계** 전용. 신규 web research 없이 vault frontmatter parsing만 수행하므로 호출당 비용이 매우 낮음.
---

# Tech Brief — Weekly/Monthly Digest

vault에 저장된 daily frontmatter를 합산해 주간 또는 월간 다이제스트를 생성합니다.

## 핵심 원리: **신규 web research 없음**

vault의 daily YAML frontmatter만 읽어 합산. body는 무시 (재의역 비용 없음). 호출당 cost 매우 낮음.

---

## Step 0. Period 결정

사용자 호출 표현으로 mode 판정:

| 표현 | mode | 범위 (KST) |
|---|---|---|
| (인자 없음) / "주간" / "지난 주" | `weekly` | 직전 완료된 ISO 주 (Mon~Sun) |
| "이번 주" | `weekly_current` | 이번 주 월요일 ~ 호출 시점 |
| "월간" / "monthly" / "지난 한 달" | `monthly` | 최근 30일 |
| "최근 N일" / "지난 N일" | `custom_window` | 사용자 지정 N일 |

ISO week 시작은 월요일.

`range_start_kst`, `range_end_kst`를 계산.

---

## Step 1. Vault path & file glob

1. `Read(~/.claude/tech-brief.local.md)` 시도해 `vault_path` 결정 (없으면 default `~/Documents/vault`)
2. `Glob(<vault_path>/tech-brief/daily/*.md)` 실행해 모든 daily 파일 목록 획득
3. 파일명 (`YYYY-MM-DD.md`) 기준 `[range_start_kst, range_end_kst]` 필터링 → target_files

기간 내 파일 0개:
- chat에 다음 메시지 출력 + halt:
  > 이 기간(`<range_start_kst>` ~ `<range_end_kst>`)에 daily 보고서가 vault에 0개입니다.
  > 먼저 `tech-brief`를 며칠 호출하세요.

---

## Step 2. Frontmatter 파싱

각 target file 읽고 YAML frontmatter만 파싱:
- `Read(<file>, limit=80)` 으로 frontmatter 영역만 가져오기
- `---` 두 개 사이 YAML block을 추출
- `python3` 또는 inline parsing으로 dict 변환

파싱 실패 → 해당 파일 skip + `daily_files_missing`에 파일명 누적.

각 파일에서 추출:
- `date_kst`, `sources_used`, `sources_unavailable`, `total_items_collected`
- `top_stories[]` (각 항목: url, title, ko_title, tier, domain, score, appeared_in)
- `domain_breakdown{}` (도메인별 count)
- `trending_repos[]` (full_name, url, stars_today, total_stars, description_ko, domain)
- `themes[]`

---

## Step 3. Aggregation

### 3.1 Recurring top stories (cross-day)

```python
url_appearances = defaultdict(list)
for d in docs:
    for s in d.top_stories:
        url_appearances[canonical(s.url)].append((d.date_kst, s))

recurring = top 5 by:
    primary: len(appearances)        # 등장 일수 (높을수록)
    secondary: sum(s.score for _, s in appearances)
```

각 recurring entry 확장: `url`, `title_ko` (가장 최근 daily의 ko_title), `domain`, `days_appeared`, `total_score`, `appeared_dates: [...]`, `first_appearance_date`, `latest_handling` (예: "후속 진전 04/25 코드벤치 결과").

### 3.2 Domain trend (WoW)

```python
domain_total = sum(d.domain_breakdown for d in docs)

# 직전 동일 길이 기간
prev_range_start = range_start_kst - period_length
prev_range_end = range_end_kst - period_length
prev_files = glob target files in prev range
prev_docs = parse(prev_files)
prev_total = sum(d.domain_breakdown for d in prev_docs)

domain_trend = []
for k, v in domain_total.items():
    prev = prev_total.get(k, 0)
    if prev == 0:
        delta_pct = "N/A"
    else:
        delta_pct = round(((v - prev) / prev) * 100)
    domain_trend.append({"domain": k, "count": v, "prev": prev, "delta_pct": delta_pct})
```

### 3.3 Theme rank

```python
theme_days = defaultdict(set)
theme_count = defaultdict(int)
for d in docs:
    for t in d.themes:
        theme_days[t].add(d.date_kst)
        theme_count[t] += 1

theme_rank = sorted(
    [{theme: t, days: len(theme_days[t]), count: theme_count[t]} for t in theme_days],
    key=lambda x: (x.days, x.count),
    reverse=True
)
```

### 3.4 Trending repos cumulative

```python
repo_acc = {}
for d in docs:
    for r in d.trending_repos:
        if r.full_name not in repo_acc:
            repo_acc[r.full_name] = {"days_appeared": 0, "cum_stars_week": 0, "meta": r}
        repo_acc[r.full_name].days_appeared += 1
        repo_acc[r.full_name].cum_stars_week += r.stars_today

top_repos_week = sorted by cum_stars_week desc, top 10
```

### 3.5 Source health

```python
source_failures = Counter()
for d in docs:
    for s in d.sources_unavailable:
        source_failures[s] += 1
```

source별 failed_days. Tier-2 source(Lobsters 등)가 sources_used에 없는 건 normal (n_a_days).

### 3.6 Korea-only 주간 하이라이트

각 daily의 `top_stories`에서 `tier == "korean_only"`만 합산해 score 합산 후 top 5 추출.

---

## Step 4. Output 작성

### 4.1 Frontmatter

```yaml
---
skill: tech-weekly-digest
version: 0.1.0
generated_at: <ISO8601 KST>
period: <weekly | weekly_current | monthly | custom_window>
mode: <same as period>
week_iso: 2026-W17    # weekly 모드일 때만
range_start_kst: <date>
range_end_kst: <date>
daily_files_consumed: N
daily_files_missing: [<date>, ...]
total_items_aggregated: N

week_top_stories:
  - url: "..."
    title_ko: "..."
    domain: ai
    days_appeared: 5
    total_score: 89.3
    appeared_dates: [<date>, ...]

domain_trend:
  - {domain: ai, count: N, prev: N, delta_pct: 27}

theme_rank:
  - {theme: openai_release, days: 5, count: 12}

top_repos_week:
  - full_name: "..."
    cum_stars_week: N
    days_appeared: N
    domain: ai

source_health:
  - {source: Lobsters, failed_days: 0, n_a_days: 5}

prev_week_iso: 2026-W16     # weekly 모드일 때만
---
```

### 4.2 Body

```markdown
# 🗓️ Tech Brief — Weekly Digest <ISO week or range> (<MM/DD> — <MM/DD>)

> **이번 주 한 문단**
> ... 3-5문장 요약 (recurring top 1-2, dominant domain 변화, 핵심 테마)

## 🔥 이번 주 recurring top stories (cross-day)

### 1. <title_ko> — <days> 연속, 누적 score <N>
- 🏷️ <도메인>
- 등장 일자: <dates>
- 첫 등장(<date>) → 후속 진전: ...
- 🔗 <url>

### 2. ...

## 📈 도메인 트렌드 (WoW)

| 도메인 | 이번 주 | 지난 주 | Δ |
|---|---|---|---|
| 🤖 AI | N | N | **+N%** 🔥 |
| 💻 Backend | N | N | +N% |
| ... | | | |

## 🏆 반복된 테마

- `<theme>` — N일, N회 노출
- ...

## 📦 이번 주 GitHub Trending repos (cum stars)

| Repo | 누적 ⭐ | 등장 일수 | 도메인 |
|---|---|---|---|
| owner/repo | +N | N/7 | AI |

## 🇰🇷 한국 시점 주간 하이라이트
- ...

---

## 📚 데이터 품질
- 분석 daily 보고서: N/N 일자 (`daily_files_missing` 명시: <list> or 없음)
- Source 가용률 평균: N%
- 결측 source: <source> (<N>일 — Tier-2 트리거 미발동, 정상), ...
```

### 4.3 vault 저장

mode별 파일명:
- `weekly` / `weekly_last`: `<vault_path>/tech-brief/weekly/<YYYY>-W<NN>.md` (예: `2026-W17.md`)
- `weekly_current`: `<vault_path>/tech-brief/weekly/<YYYY>-W<NN>-partial.md`
- `monthly`: `<vault_path>/tech-brief/weekly/<YYYY>-<MM>-monthly.md`
- `custom_window`: `<vault_path>/tech-brief/weekly/<range_start>--<range_end>.md`

```
Write(<filepath>, <full content frontmatter + body>)
```

---

## Step 5. Chat 출력

body 그대로 chat에 + footer:
```
─────────────
📁 저장: <vault_path>/tech-brief/weekly/<filename>.md
```

---

## Error Handling

| 시나리오 | 동작 |
|---|---|
| 기간 내 daily 0개 | abort + "tech-brief 며칠 호출 권장" 안내 |
| YAML 파싱 실패 | 해당 file skip, `daily_files_missing` 기록 |
| 직전 동일 기간 데이터 0개 | `delta_pct = "N/A"` 표기 |
| Vault 쓰기 권한 없음 | `~/Documents/tech-brief-fallback/weekly/` fallback + 경고 |
| `.local.md` 형식 오류 | warn + default 사용 |
````

- [ ] **Step 3: 파일 길이 sanity check**

```bash
wc -l /Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-weekly-digest/SKILL.md
```

Expected: 180+ lines.

- [ ] **Step 4: YAML frontmatter 유효성 검증**

```bash
python3 -c "
import yaml, sys
with open('/Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-weekly-digest/SKILL.md') as f:
    content = f.read()
parts = content.split('---', 2)
if len(parts) < 3:
    sys.exit('No frontmatter delimiters')
fm = yaml.safe_load(parts[1])
assert fm.get('name') == 'tech-weekly-digest', f'name mismatch: {fm.get(\"name\")}'
assert 'description' in fm and len(fm['description']) > 200, 'description too short'
print('OK frontmatter valid:', fm['name'])
"
```

Expected: `OK frontmatter valid: tech-weekly-digest`.

- [ ] **Step 5: 커밋**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git add skills/tech-weekly-digest/SKILL.md
git commit -m "feat: add tech-weekly-digest skill"
```

---

## Task 5: `README.md` 작성

**Files:**
- Create: `/Users/wooksangryu/workspace/tech-brief-plugin/README.md`

- [ ] **Step 1: `README.md` 파일 작성**

파일 전체 내용:

````markdown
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

```bash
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

`~/.claude/tech-brief.local.md` (선택):

```yaml
---
vault_path: ~/Documents/vault
include_tier2: true
weekly_anchor_day: monday
---
```

기본값: `vault_path: ~/Documents/vault`, `include_tier2: true`, `weekly_anchor_day: monday`.

## Vault 구조

```
<vault_path>/tech-brief/
├── daily/
│   └── YYYY-MM-DD.md       # KST 날짜
└── weekly/
    └── YYYY-Www.md          # ISO week
```

`overnight-market-report-plugin`과 같은 vault 디렉토리(`~/Documents/vault`) 공유 권장 — 두 플러그인이 각각 하위 디렉토리를 사용해 충돌 없음.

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
````

- [ ] **Step 2: 커밋**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git add README.md
git commit -m "docs: add README"
```

---

## Task 6: 플러그인 레포 정합성 검증 (로컬)

**Files:**
- 검증만 수행, 변경 없음

- [ ] **Step 1: 디렉토리 구조 확인**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
find . -type f \( -name "*.md" -o -name "*.json" \) -not -path "./.git/*" -not -path "./docs/*" | sort
```

Expected output:
```
./.claude-plugin/plugin.json
./README.md
./skills/tech-brief/SKILL.md
./skills/tech-weekly-digest/SKILL.md
```

- [ ] **Step 2: plugin.json 재검증**

```bash
jq -e '.name == "tech-brief-plugin" and .version == "0.1.0" and (.keywords | length >= 5)' \
   /Users/wooksangryu/workspace/tech-brief-plugin/.claude-plugin/plugin.json
```

Expected: `true`.

- [ ] **Step 3: SKILL.md 두 개 frontmatter 재검증**

```bash
python3 << 'EOF'
import yaml
for path, expected_name in [
    ('/Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-brief/SKILL.md', 'tech-brief'),
    ('/Users/wooksangryu/workspace/tech-brief-plugin/skills/tech-weekly-digest/SKILL.md', 'tech-weekly-digest'),
]:
    with open(path) as f:
        content = f.read()
    parts = content.split('---', 2)
    fm = yaml.safe_load(parts[1])
    assert fm['name'] == expected_name, f'{path}: name mismatch'
    assert len(fm['description']) > 200, f'{path}: description too short'
    print(f'OK {expected_name} (description {len(fm["description"])} chars)')
EOF
```

Expected: 두 줄 OK 출력.

- [ ] **Step 4: git log 확인**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git log --oneline
```

Expected: 6+ commits (spec, gitignore, license, plugin manifest, tech-brief skill, tech-weekly-digest skill, README) — 순서는 다를 수 있음.

- [ ] **Step 5: 깨끗한 working tree 확인**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git status
```

Expected: `nothing to commit, working tree clean`.

---

## Task 7: GitHub 원격 repo 생성 + Push (사용자 확인 필요)

**Files:**
- 외부 GitHub repo 생성, 변경 없음

> ⚠️ **사용자 확인 필요**: 이 task는 GitHub에 repo를 만들어 push합니다. 외부 시스템 변경이므로 진행 전 사용자 명시적 OK 필요.

- [ ] **Step 1: GitHub 원격 repo 생성 (`gh` CLI 사용)**

사용자에게 확인:
> tech-brief-plugin GitHub repo를 `today8934/tech-brief-plugin` (public)으로 생성해도 될까요? 그리고 push까지 진행해도 될까요?

OK 받으면:
```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
gh repo create today8934/tech-brief-plugin --public \
   --description "글로벌+한국 hot 신호 cross-reference SW 엔지니어용 한국어 일일 브리핑 + 주간 다이제스트 플러그인" \
   --source=. --push
```

- [ ] **Step 2: 원격 push 확인**

```bash
cd /Users/wooksangryu/workspace/tech-brief-plugin
git remote -v
git log --oneline -5
gh repo view --web    # 옵션: 브라우저 열림 — push된 README 확인
```

Expected: `origin` remote 설정됨, GitHub에 commits 보임.

---

## Task 8: `wooksang-marketplace`에 플러그인 등록

**Files:**
- Modify: `/Users/wooksangryu/workspace/wooksang-marketplace/.claude-plugin/marketplace.json`

- [ ] **Step 1: 현재 marketplace.json 확인**

```bash
cat /Users/wooksangryu/workspace/wooksang-marketplace/.claude-plugin/marketplace.json
```

Expected: `plugins` 배열에 `overnight-market-report-plugin`, `arsenal-brief-plugin` 두 개 항목.

- [ ] **Step 2: marketplace.json 수정 — `plugins` 배열에 3번째 항목 추가**

`Edit` 도구로 다음 변경:

old (`arsenal-brief-plugin` 항목 끝):
```json
    {
      "name": "arsenal-brief-plugin",
      "source": {
        "source": "github",
        "repo": "today8934/arsenal-brief-plugin"
      },
      "description": "아스날 FC 최신 뉴스·경기결과·부상·대회현황·이적루머를 Tavily·WebSearch·WebFetch로 병렬 수집해 한국어로 요약 브리핑하는 채팅 출력 전용 스킬.",
      "version": "0.1.0"
    }
  ]
}
```

new:
```json
    {
      "name": "arsenal-brief-plugin",
      "source": {
        "source": "github",
        "repo": "today8934/arsenal-brief-plugin"
      },
      "description": "아스날 FC 최신 뉴스·경기결과·부상·대회현황·이적루머를 Tavily·WebSearch·WebFetch로 병렬 수집해 한국어로 요약 브리핑하는 채팅 출력 전용 스킬.",
      "version": "0.1.0"
    },
    {
      "name": "tech-brief-plugin",
      "source": {
        "source": "github",
        "repo": "today8934/tech-brief-plugin"
      },
      "description": "글로벌(HN·GitHub Trending·Product Hunt) + 한국(GeekNews·테크 매체) hot 신호를 cross-reference해 SW 엔지니어용 한국어 일일 브리핑·주간 다이제스트를 생성합니다. 2-tier source 구조, URL canonical dedupe, 도메인별 키워드 분류·tilt, 시계열 carryover 안정성, vault frontmatter 기반 weekly 롤업.",
      "version": "0.1.0"
    }
  ]
}
```

- [ ] **Step 3: JSON 유효성 검증**

```bash
jq . /Users/wooksangryu/workspace/wooksang-marketplace/.claude-plugin/marketplace.json > /dev/null && \
jq -e '.plugins | length == 3 and (.[2].name == "tech-brief-plugin")' \
   /Users/wooksangryu/workspace/wooksang-marketplace/.claude-plugin/marketplace.json
```

Expected: `true`.

- [ ] **Step 4: marketplace 레포에서 commit**

```bash
cd /Users/wooksangryu/workspace/wooksang-marketplace
git add .claude-plugin/marketplace.json
git -c user.email=wooksang.ryu@musinsa.com -c user.name="류욱상" commit -m "feat: register tech-brief-plugin

3번째 plugin 항목 추가. tech-brief-plugin@0.1.0이 wooksang-marketplace에서
설치 가능해지도록 marketplace.json plugins 배열에 등록.

today8934/tech-brief-plugin (GitHub) → /plugin install tech-brief-plugin@wooksang-marketplace"
```

---

## Task 9: marketplace push (사용자 확인 필요)

**Files:**
- 외부 push, 변경 없음

> ⚠️ **사용자 확인 필요**: marketplace를 GitHub에 push하면 다른 사용자도 새 plugin을 설치할 수 있게 됨.

- [ ] **Step 1: 사용자에게 push 확인 요청**

> wooksang-marketplace를 GitHub에 push해서 tech-brief-plugin을 설치 가능하게 만들까요? 현재 main 브랜치 commit이 GitHub로 push됩니다.

OK 받으면:

```bash
cd /Users/wooksangryu/workspace/wooksang-marketplace
git push origin main
```

- [ ] **Step 2: push 확인**

```bash
cd /Users/wooksangryu/workspace/wooksang-marketplace
git status
gh repo view --web    # 옵션: marketplace.json 변경 확인
```

Expected: `Your branch is up to date with 'origin/main'`.

---

## Task 10: End-to-end 수동 스모크 테스트

**Files:**
- 검증만 수행

- [ ] **Step 1: 플러그인 설치**

새 Claude Code 세션에서:
```
/plugin marketplace update wooksang-marketplace
/plugin install tech-brief-plugin@wooksang-marketplace
```

Expected: 설치 성공 메시지.

- [ ] **Step 2: skill 발동 테스트 — daily**

세션에 입력:
```
"오늘의 테크 브리핑 부탁"
```

Expected:
1. `tech-brief` skill이 발동되어 SKILL.md 본문 진행
2. Tier-1 6 source 병렬 호출 (chat에 도구 사용 표시)
3. Tier-2 trigger 평가 후 필요 시 추가 호출
4. dedupe → score → section 할당
5. vault `<vault_path>/tech-brief/daily/<today>.md` 파일 생성
6. chat에 전체 보고서 본문 + footer 출력

확인 사항:
- [ ] vault 파일 존재 (`ls <vault_path>/tech-brief/daily/`)
- [ ] frontmatter 스키마 일치 (`Read` 후 YAML parsing 성공)
- [ ] TL;DR 3-5개
- [ ] 도메인 섹션 중 비지 않은 것 ≥3개
- [ ] 메타 섹션이 본문 하단에 위치
- [ ] file path footer 출력

- [ ] **Step 3: 다음 날 (또는 이튿날 시뮬) 다시 호출 — carryover 동작 확인**

다음 날 다시 `tech-brief` 호출 → 어제 cross-validated였던 이슈가 오늘 짧게 처리되는지 확인.

- [ ] **Step 4: weekly digest 발동 (daily 5+ 건 누적된 후)**

```
"이번 주 SW 다이제스트"
```

Expected:
1. `tech-weekly-digest` skill 발동
2. vault `daily/*.md` glob → frontmatter parsing
3. recurring + WoW 도메인 트렌드 + theme rank + repos cumulative 합산
4. vault `<vault_path>/tech-brief/weekly/2026-W17.md` 생성
5. chat에 다이제스트 본문 + footer 출력

확인 사항:
- [ ] daily 파일 부족(예: 1-2일치) 상황에서 abort 메시지 동작
- [ ] daily 5+ 건 누적 시 weekly 보고서 정상 생성
- [ ] WoW 비교에서 이전 주 데이터 부재 시 `Δ N/A` 표기

- [ ] **Step 5: 트리거 다양성 테스트**

다음 표현들 각각 시도해 모두 `tech-brief` 발동되는지:
- "테크 브리핑"
- "GeekNews 요약"
- "오늘의 GitHub Trending"
- "지금 핫한 SW"

다음 표현들이 `tech-weekly-digest` 발동되는지:
- "주간 테크 정리"
- "지난 주 SW 정리"
- "월간 테크 다이제스트"

각 표현이 의도한 skill 발동에 매핑되는지 확인. 매핑 안 되는 표현이 있으면 SKILL.md description에 추가 후 재 commit.

- [ ] **Step 6: Error handling smoke test**

- [ ] vault 디렉토리 권한 임시 제거 (`chmod -w <vault_path>/tech-brief/daily/`) 후 호출 → fallback 동작 확인. 끝나면 권한 복구.
- [ ] `~/.claude/tech-brief.local.md` 일부러 잘못된 YAML로 수정 후 호출 → warning + default 사용 확인. 끝나면 원복.
- [ ] 빈 vault에서 weekly digest 호출 → "daily 보고서 0개" abort 메시지 확인.

---

## 완료 조건

- [ ] Task 1-6 모두 commit됨
- [ ] Task 7 (GitHub push) 사용자 OK 후 완료
- [ ] Task 8-9 (marketplace 등록 + push) 사용자 OK 후 완료
- [ ] Task 10 (E2E 스모크 테스트) 모든 확인 사항 ✅
- [ ] 발견된 문제는 별도 commit으로 fix 후 재테스트
