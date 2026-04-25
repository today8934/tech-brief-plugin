# Tech Brief Plugin — Design Spec

**Date**: 2026-04-25
**Author**: 류욱상 (@today8934)
**Status**: Approved design, pending implementation plan
**Plugin repo**: `today8934/tech-brief-plugin` (신규 생성 예정)
**Marketplace**: `today8934/wooksang-marketplace`

---

## 1. Purpose

글로벌(Hacker News · GitHub Trending · Product Hunt) + 한국(GeekNews · 테크 매체) hot 신호를 Tavily·WebSearch·WebFetch로 병렬 수집·cross-reference해 SW 엔지니어용 한국어 일일 브리핑을 생성하는 Claude Code 플러그인. 일일(`tech-brief`) + 주간/월간(`tech-weekly-digest`) 두 skill로 구성.

대상 사용자: SWE — 매일 아침 "지금 SW 트렌드"를 30초에 스캔하고, 주말에 한 주를 회고하고 싶은 한국어 사용자. 본인 stack(backend/JVM/AI dev tools/인프라)에 살짝 가중치된 generalist 콘텐츠를 원함.

## 2. Scope

### In scope (v0.1.0)

- 일일 브리핑 (`tech-brief`): Tier-1 6 sources 병렬 수집 + 조건부 Tier-2 4 sources 추가 fan-out
- 주간/월간 다이제스트 (`tech-weekly-digest`): vault frontmatter parsing 기반 7일 또는 30일 롤업
- URL canonical dedupe + cross-validation 등급 (cross_validated / global_only / korean_only)
- 도메인 분류 (ai / backend / infra / devtools / web / security / korea / misc) + 키워드 매칭 + tilt 가중치
- 시계열 carryover (어제·그제 등장 이슈 짧게 처리)
- vault path 설정 (`.local.md`) + 자동 생성 + 권한 오류 fallback
- TL;DR + cross-validated top stories + 도메인 섹션 + GitHub Trending + Korea-only + 메타 하단 구조
- Empty section auto-collapse
- WoW(week-over-week) 도메인 트렌드 비교 (weekly digest)

### Out of scope (v0.1.0)

- 사용자 호출 인자 (`--focus`, `--lang` 등) — v0.2+
- 자동 cron 실행 (외부 도구로 처리)
- Notification / push (Slack/Discord 등) — v0.2+
- 사용자 클릭 피드백 학습 — v0.2+
- 비교 기간 MoM(month-over-month) 등 — v0.2+
- Subagent dispatch (overnight v0.4.0의 inline 패턴 채택)
- 이중 출력 (전문가용 + 입문자용 — overnight과 다름, audience가 균질해서 불필요)

## 3. Plugin Structure

```
tech-brief-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── tech-brief/
│   │   └── SKILL.md
│   └── tech-weekly-digest/
│       └── SKILL.md
├── docs/
│   └── superpowers/
│       ├── specs/
│       │   └── 2026-04-25-tech-brief-plugin-design.md
│       └── plans/
│           └── (writing-plans 단계에서 생성)
├── README.md
├── LICENSE (MIT)
└── .gitignore
```

### 3.1 `plugin.json`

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
    "tech-brief", "swe", "daily-digest", "hacker-news",
    "github-trending", "product-hunt", "geeknews", "tavily",
    "korean", "weekly-digest", "cross-reference"
  ]
}
```

### 3.2 Marketplace 등록

`wooksang-marketplace/.claude-plugin/marketplace.json`의 `plugins` 배열에 3번째 항목으로 추가:

```json
{
  "name": "tech-brief-plugin",
  "source": {
    "source": "github",
    "repo": "today8934/tech-brief-plugin"
  },
  "description": "글로벌(HN·GitHub Trending·Product Hunt) + 한국(GeekNews·테크 매체) hot 신호를 cross-reference해 SW 엔지니어용 한국어 일일 브리핑·주간 다이제스트를 생성합니다. 2-tier source 구조, URL canonical dedupe, 도메인별 키워드 분류·tilt, 시계열 carryover 안정성, vault frontmatter 기반 weekly 롤업.",
  "version": "0.1.0"
}
```

⚠️ 등록 시점: tech-brief-plugin GitHub repo push 완료 후 marketplace 업데이트.

## 4. Skills

### 4.1 `tech-brief` (daily skill)

- **Trigger 표현**: `tech-brief`, "테크 브리핑", "오늘의 SW 뉴스", "오늘의 개발자 뉴스", "지금 핫한 깃허브", "지금 SW 트렌드", "GeekNews 요약", "Hacker News 핫한 거", "오늘 SWE 핫이슈", "오늘의 GitHub Trending", "오늘 핫한 repo", "오늘의 테크" 등 직·간접 표현
- **Output**: vault에 markdown 파일 저장 + chat에 전체 보고서 + 마지막 줄 file path footer
- **Cost profile**: Tier-1 6 parallel calls + 조건부 Tier-2 1-3 calls (보통 호출당 7-9 tool calls)

### 4.2 `tech-weekly-digest` (weekly/monthly digest skill)

- **Trigger 표현**: `tech-weekly-digest`, "주간 테크 정리", "이번 주 SW 다이제스트", "지난 주 테크 뉴스 요약", "월간 테크 다이제스트", "주간 개발자 뉴스 롤업", "지난 한 달 SW 트렌드" 등
- **Modes**: weekly (default, 직전 ISO week) / weekly_current / weekly_last / monthly / custom_window
- **Output**: vault에 markdown 파일 저장 + chat에 전체 다이제스트 + file path footer
- **Cost profile**: vault frontmatter glob + parsing only — 신규 web research 없음 (호출당 매우 낮은 비용)

## 5. Source Catalog

### 5.1 Tier-1 (always-on, 매 호출 6 parallel fan-out)

| # | Source | URL/Endpoint | Tool |
|---|---|---|---|
| 1 | Hacker News front page | `https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30` | `WebFetch` (JSON) |
| 2 | GitHub Trending (daily) | `https://github.com/trending?since=daily` | `mcp__tavily__tavily_extract` (또는 WebFetch) |
| 3 | GeekNews top | `https://news.hada.io/` | `WebFetch` |
| 4 | Tavily search — global breadth | `query="trending software developer news"`, `time_range="day"` | `mcp__tavily__tavily_search` |
| 5 | Tavily search — Korean breadth | `query="한국 개발자 IT 테크 뉴스"`, `time_range="day"` | `mcp__tavily__tavily_search` |
| 6 | Product Hunt daily leaderboard | `https://www.producthunt.com/leaderboard/daily` | `mcp__tavily__tavily_extract` |

### 5.2 Tier-2 (조건부, Tier-1 결과 themes로 트리거)

| Trigger 조건 | 추가 source | Tool |
|---|---|---|
| Tier-1 결과에서 `OpenAI` / `Anthropic` / `Google` 신규 모델·기능 언급 ≥1 | 해당사 official blog/release page | `WebFetch` |
| Tier-1 결과에서 `Show HN` 또는 `launch` 패턴 ≥3 | Product Hunt 추가 카테고리(AI, Productivity) | `mcp__tavily__tavily_extract` |
| Tier-1 결과 빈약 (item < 15) | Lobsters hottest `https://lobste.rs/hottest.json` | `WebFetch` (JSON) |
| 한국 source(GeekNews · Tavily-Korea)에서 정책/규제 키워드 (예: "AI 기본법", "개인정보보호위") | Tavily search 한국 정책 (time_range=7d) | `mcp__tavily__tavily_search` |

### 5.3 Source-별 normalize 스키마

```yaml
title: "원문 제목"
ko_title: "한국어 의역"     # optional, 영어 source인 경우만
url: "https://..."
source: "HN" | "GH-Trending" | "GeekNews" | "Tavily-Global" | "Tavily-Korea" | "ProductHunt" | "Lobsters" | ...
signal:
  hn_points: 234
  hn_comments: 89
  gh_stars_today: 1240
  gh_total_stars: 15000
  ph_upvotes: 320
  geeknews_score: 18
  lobsters_score: 32
domain: "ai" | "backend" | "infra" | "devtools" | "web" | "security" | "korea" | "misc"
collected_at: "2026-04-25T07:30:00+09:00"
```

### 5.4 Collection Phase 구조 (skill 내부 흐름)

```
PHASE A: Preflight
   ├ vault path 결정 (.local.md → default)
   ├ 어제·그제 daily frontmatter 읽기 (carryover 후보)
   └ KST 날짜·요일·ISO week 계산

PHASE B: Tier-1 fan-out (6 parallel)

PHASE C: 결과 normalize → {title, url, ko_title?, source, signal, domain, collected_at}

PHASE D: Tier-2 trigger 평가 → 필요 source 추가 fan-out (1-3 parallel)

PHASE E: Cross-reference · Dedupe · Score · Domain 분류 · Section 할당

PHASE F: 의역 + Markdown 생성 (frontmatter + body)

PHASE G: vault 저장 + chat 출력
```

## 6. Algorithm

### 6.1 URL canonical 정규화

```
canonical_url(u) = u.lower().strip()
                    .remove_query_params(["utm_*", "ref", "ref_src", "fbclid"])
                    .remove_prefix("www.")
                    .strip_trailing_slash()
```

같은 `canonical_url`은 1개 항목으로 합치되 `appeared_in: [source_label, ...]`에 누적.
URL이 달라도 같은 이슈 추정: title token Jaccard ≥ 0.6 + 같은 day → 동일 이슈로 merge. 애매하면 별도 항목으로 둠 (false-merge보다 false-split이 안전).

### 6.2 Cross-validation 등급

```python
GLOBAL_SOURCES = {"HN", "GH-Trending", "ProductHunt", "Tavily-Global", "Lobsters"}
KOREAN_SOURCES = {"GeekNews", "Tavily-Korea"}

global_hit = bool(item.appeared_in ∩ GLOBAL_SOURCES)
korean_hit = bool(item.appeared_in ∩ KOREAN_SOURCES)

if global_hit and korean_hit:  tier = "cross_validated"   # 🔥 최고 신호
elif global_hit:               tier = "global_only"
elif korean_hit:               tier = "korean_only"
```

### 6.3 Domain 분류 — 키워드 매칭 (제목 + excerpt)

| Domain | 키워드 |
|---|---|
| `ai` | LLM, GPT, Claude, Anthropic, OpenAI, Gemini, model, embedding, RAG, agent, ML, transformer, fine-tun*, Cursor, Copilot, Claude Code, AGI, multimodal, vision-language |
| `backend` | Java, Kotlin, Spring, JVM, Python, Go, Rust, FastAPI, Django, gRPC, GraphQL, queue, Kafka, Postgres, MySQL, Redis, ORM, microservice, distributed |
| `infra` | Kubernetes, K8s, Docker, AWS, GCP, Azure, Terraform, observability, OpenTelemetry, Grafana, Prometheus, SRE, IaC, CI/CD |
| `devtools` | IDE, VSCode, JetBrains, IntelliJ, compiler, linter, formatter, CLI, debugger, build tool, package manager, npm, pnpm, cargo |
| `web` | React, Vue, Svelte, Solid, Next.js, Astro, Nuxt, Tailwind, CSS, HTML, browser, frontend, DOM, WebGL, WASM |
| `security` | CVE, exploit, vulnerability, zero-day, breach, supply-chain, RCE, XSS, encryption, OAuth, JWT, MFA, ransomware |
| `korea` | 한국 회사·정책·규제·문화 컨텍스트 (Tavily-Korea + GeekNews local items) |
| `misc` | 위 카테고리 매칭 안 되는 SWE-relevant 잡다 |

다중 매칭 시 우선순위: `ai > security > backend > infra > devtools > web > korea > misc`.

### 6.4 Score 계산

```python
def signal_score(item):
    s = 0.0
    if "HN" in item.appeared_in:           s += log1p(item.hn_points + item.hn_comments * 1.5)
    if "GH-Trending" in item.appeared_in:  s += log1p(item.gh_stars_today) * 1.2
    if "ProductHunt" in item.appeared_in:  s += log1p(item.ph_upvotes) * 0.8
    if "GeekNews" in item.appeared_in:     s += log1p(item.geeknews_score) * 1.5  # 한국 시점 가중
    if "Lobsters" in item.appeared_in:     s += log1p(item.lobsters_score) * 0.6
    return s

def final_score(item):
    base = signal_score(item)
    cv_bonus = 2.0 if item.tier == "cross_validated" else 1.0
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
    return base * cv_bonus * tilt
```

### 6.5 Section 할당 (위→아래 우선)

```
1. 🚀 TL;DR             — final_score top 3-5의 한 줄 헤드라인
2. 🔥 Top stories       — tier == cross_validated, top 1-3 (deep, 3-5문장)
3. 🤖 AI / ML           — domain == ai (Top stories 제외), top 3-5
4. 💻 Backend·Infra·DevTools — domain ∈ {backend, infra, devtools}, top 3-5
5. 🌐 Web · Mobile      — domain == web, top 1-3 (light tilt)
6. 🔐 Security          — domain == security, top 1-3 (큰 이슈 있을 때만)
7. 🆕 New releases & launches — Product Hunt + "Show HN:" + 공식 release, top 3-5
8. 📦 GitHub Trending   — source = GH-Trending top 5-10 (1줄 + 오늘 stars)
9. 🇰🇷 Korea-only        — tier == korean_only, top 3-5
──────────
10. 📚 출처 / 데이터 품질 / 수집 도구  — 메타 (하단)
```

중복 방지: 한 이슈가 여러 섹션 후보면 위쪽 섹션 우선. AI repo가 GH-Trending에도 있으면 🤖 AI에 본문 두고 📦에선 1줄 cross-link.

### 6.6 빈 섹션 collapse 룰

- items == 0 → 섹션 헤더·본문 모두 omit
- 1 ≤ items < min_threshold(섹션별) → 섹션 출력하되 "이 시점 큰 이슈 없음, [item 제목] 1건만 언급" 한 줄로 짧게

### 6.7 시계열 carryover (안정성)

이전 daily 보고서(어제·그제) frontmatter `top_stories[].url`을 vault에서 읽어 비교.
같은 `canonical_url`이 어제 cross_validated로 등장했으면 오늘은 "추가 진행 사항만" 짧게 (3일 연속 동일 헤드라인 방지).

### 6.8 한국어 의역 통일

영어 source 항목의 `title`은 그대로 유지하되, 보고서 본문에선 한국어로 의역한 `ko_title`을 헤드라인으로 사용. 원제는 괄호로 병기:

```
**Cursor 2.0 출시 — multi-agent 편집 모드 추가** (원제: "Cursor 2.0: introducing multi-agent editing")
```

## 7. Vault Schema

### 7.1 Path 구조

**Default vault path**: `~/Documents/vault/tech-brief/`
**Configurable via**: `~/.claude/tech-brief.local.md` (있으면 override)

```
<vault_path>/tech-brief/
├── daily/
│   ├── YYYY-MM-DD.md       # KST 날짜
│   └── ...
└── weekly/
    └── YYYY-Www.md          # ISO week
```

### 7.2 `.local.md` 형식

```yaml
---
vault_path: ~/Documents/vault
include_tier2: true
weekly_anchor_day: monday
---
```

### 7.3 Daily YAML frontmatter

```yaml
---
skill: tech-brief
version: 0.1.0
generated_at: 2026-04-25T08:30:00+09:00
date_kst: 2026-04-25
day_of_week_ko: "토요일"
period: daily

sources_used: [HN, GH-Trending, GeekNews, Tavily-Global, Tavily-Korea, ProductHunt]
sources_unavailable: []
tier2_triggered: ["openai_release"]

total_items_collected: 87
items_after_dedupe: 64
items_in_report: 32

tl_dr:
  - "OpenAI o4 모델 발표 — reasoning 성능 GPT-4o 대비 2.5×"
  - "..."

top_stories:
  - title: "OpenAI launches o4 reasoning model"
    ko_title: "OpenAI o4 reasoning 모델 출시"
    url: "https://openai.com/blog/o4"
    tier: cross_validated
    domain: ai
    score: 12.4
    appeared_in: [HN, GeekNews, Tavily-Global, Tavily-Korea]

domain_breakdown:
  ai: 7
  backend: 5
  infra: 3
  devtools: 4
  web: 2
  security: 1
  korea: 4
  misc: 3
  trending_repos: 8

trending_repos:
  - full_name: "anthropic/anthropic-sdk-python"
    url: "https://github.com/anthropic/anthropic-sdk-python"
    stars_today: 480
    total_stars: 12300
    description_ko: "Anthropic Python SDK 공식"
    domain: ai

themes: [openai_release, kubernetes_release, korean_ai_law]

prev_day_carryover:
  - url: "https://github.com/kubernetes/kubernetes"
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
  mcp__tavily__tavily_search: 2
  mcp__tavily__tavily_extract: 1
  WebFetch: 3
---
```

### 7.4 Weekly YAML frontmatter

```yaml
---
skill: tech-weekly-digest
version: 0.1.0
generated_at: 2026-04-28T08:00:00+09:00
period: weekly
mode: weekly                      # weekly | weekly_current | monthly | custom_window
week_iso: 2026-W17
range_start_kst: 2026-04-21
range_end_kst: 2026-04-27
daily_files_consumed: 7
daily_files_missing: []
total_items_aggregated: 612

week_top_stories:
  - url: "https://openai.com/blog/o4"
    title_ko: "OpenAI o4 reasoning 모델 출시"
    domain: ai
    days_appeared: 5
    total_score: 89.3
    appeared_dates: [2026-04-23, 2026-04-24, 2026-04-25, 2026-04-26, 2026-04-27]

domain_trend:
  - {domain: ai, count: 28, prev: 22, delta_pct: 27}
  - {domain: backend, count: 16, prev: 14, delta_pct: 14}

theme_rank:
  - {theme: openai_release, days: 5, count: 12}
  - {theme: kubernetes_release, days: 3, count: 6}

top_repos_week:
  - full_name: "anthropic/claude-code"
    cum_stars_week: 3420
    days_appeared: 6
    domain: ai

source_health:
  - {source: Lobsters, failed_days: 0, n_a_days: 5}   # n_a = Tier-2 트리거 미발동
  - {source: GH-Trending, failed_days: 1, n_a_days: 0}

prev_week_iso: 2026-W16
---
```

## 8. Markdown Body Structure

### 8.1 Daily

```markdown
# 🚀 Tech Brief — 2026-04-25 (토요일)

> **TL;DR**
> 1. OpenAI o4 reasoning 모델 출시 — GPT-4o 대비 reasoning 2.5×
> 2. Claude Code v2.0 multi-agent 모드 GA
> 3. ...

---

## 🔥 Top stories — 글로벌+한국 cross-validated

### 1. **OpenAI o4 reasoning 모델 출시** (원제: "OpenAI launches o4 reasoning model")
- 🏷️ AI · 🌍 글로벌+한국 cross-validated
- 📊 출처: HN(점수 1240·댓글 412), GeekNews(점수 24), Tavily-Global, Tavily-Korea
- 🔗 https://openai.com/blog/o4

> 3-5 문장 요약. OpenAI가 추론 특화 모델 o4를 공개. 발표에 따르면…
> 한국 커뮤니티 반응(GeekNews)은 ‘기존 GPT-4o 대비 코드 디버깅 성능 체감 차이’에 집중.

### 2. ...

---

## 🤖 AI / ML
- **<ko_title>** — 1-2문장 요약. (HN 234점·89댓 · [link](url))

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
| anthropic/anthropic-sdk-python | +480 | Anthropic 공식 Python SDK |

## 🇰🇷 Korea-only 헤드라인
- ...

---

## 📚 출처 / 데이터 품질 / 수집 도구

### 사용 source
- ✅ Hacker News (front_page, 30 items)
- ✅ GitHub Trending (daily, 25 items)
- ✅ GeekNews top (top 30)
- ✅ Tavily Global (12 hits, time_range=day)
- ✅ Tavily Korea (8 hits)
- ✅ Product Hunt (daily leaderboard, 15 items)
- ⚠️ Lobsters: skipped (Tier-2 trigger 미발동)

### 수집 통계
- 총 87 → dedupe 후 64 → 최종 보고서 32

### 시계열 메모
- 어제(2026-04-24) cross-validated였던 "Kubernetes 1.31 GA"는 오늘 진행 사항(eks support) 1줄로 처리.

### 🛠️ 도구 사용
- `mcp__tavily__tavily_search` × 2
- `mcp__tavily__tavily_extract` × 1
- `WebFetch` × 3
```

> ⓘ **메타 섹션은 항상 본문 하단** — 사용자 feedback memory 룰(`보고서 구조 - 메타정보는 하단 배치`) 적용.

### 8.2 Weekly

```markdown
# 🗓️ Tech Brief — Weekly Digest 2026-W17 (04/21 — 04/27)

> **이번 주 한 문단**
> OpenAI o4 발표가 주중 5일 연속 상위 노출되며 AI 도메인 +27% 견인. 백엔드·인프라는
> Kubernetes 1.31 GA 후속 사례 글이 꾸준. 한국에서는 AI 기본법 4월 시행이 핵심 이슈.

## 🔥 이번 주 recurring top stories (cross-day)

### 1. OpenAI o4 reasoning 모델 출시 — 5일 연속, 누적 score 89
- 🏷️ AI
- 등장 일자: 04/23, 04/24, 04/25, 04/26, 04/27
- 첫 등장(04/23) → 후속 진전: 코드벤치 결과(04/25), 한국 reactions(04/26)
- 🔗 https://openai.com/blog/o4

## 📈 도메인 트렌드 (WoW)

| 도메인 | 이번 주 | 지난 주 | Δ |
|---|---|---|---|
| 🤖 AI | 28 | 22 | **+27%** 🔥 |
| 💻 Backend | 16 | 14 | +14% |
| 🌐 Web | 8 | 11 | -27% |

## 🏆 반복된 테마
- `openai_release` — 5일, 12회 노출
- `kubernetes_release` — 3일, 6회
- `korean_ai_law` — 2일, 4회

## 📦 이번 주 GitHub Trending repos (cum stars)
| Repo | 누적 ⭐ | 등장 일수 | 도메인 |
|---|---|---|---|
| anthropic/claude-code | +3420 | 6/7 | AI |

## 🇰🇷 한국 시점 주간 하이라이트
- ...

---

## 📚 데이터 품질
- 분석 daily 보고서: 7/7 일자 모두 존재
- Source 가용률 평균: 96%
- 결측 source: Lobsters(5일 — Tier-2 트리거 미발동, 정상), GH-Trending(1일 — 04/24 HTML 변경 의심)
```

## 9. Chat 출력 동작

- **Phase 진행 중**: 도구 호출은 chat에 표시 (Claude Code 기본)
- **최종 출력**: chat에 **전체 보고서 본문** 그대로 출력 (frontmatter 제외, body부터)
- **마지막 줄 file path footer**:

```
─────────────
📁 저장: ~/Documents/vault/tech-brief/daily/2026-04-25.md
```

## 10. Error Handling

| 시나리오 | 동작 |
|---|---|
| Tier-1 source 실패 | sources_unavailable 기록, 4/6 ≥ 성공이면 부분 보고서 발행 (📚 섹션에 명시) |
| Tier-1 < 4/6 성공 | abort, "신호 부족(N/6 성공). 잠시 후 재시도 권장" + 어떤 source가 실패했는지 표시 |
| Tier-2 실패 | 조용히 skip, sources_unavailable 기록 |
| 모든 source가 0 items | abort, "오늘 hot 신호 없음 — 토요일/공휴일이거나 일시적 이슈" 메시지 |
| GH Trending HTML 파싱 실패 | fallback Tavily search "github trending repos today" 자동 시도 |
| Vault path 미존재 | `mkdir -p` 자동 생성 |
| Vault path 쓰기 권한 없음 | `~/Documents/tech-brief-fallback/` fallback + chat에 경고 |
| `.local.md` 형식 오류 | warn + default 사용해 진행 |
| Weekly: daily 파일 0개 | abort, "이 기간 daily 보고서 0개 — 먼저 `tech-brief`를 며칠 호출하세요" |
| Weekly: daily YAML 파싱 실패 | 해당 file skip, `daily_files_missing` 기록, 진행 |
| HN Algolia API 응답 형식 변경 | 빈 배열 fallback + sources_unavailable 등록 |
| 이전 주(prev_week) 데이터 없어 WoW 계산 불가 | "지난 주 데이터 없음 (Δ N/A)" 표기 |

→ 모든 abort 케이스에서 chat에 명확한 사용자 액션(재시도 / 며칠 후 호출 / vault 권한 점검) 안내.

## 11. Tool / MCP Mapping

| Phase | Tool | 사용처 |
|---|---|---|
| Tier-1 | `WebFetch` | HN Algolia JSON · GeekNews HTML/RSS |
| Tier-1 | `mcp__tavily__tavily_search` | global breadth · korean breadth (time_range=day) |
| Tier-1 | `mcp__tavily__tavily_extract` | GitHub Trending · Product Hunt |
| Tier-2 | `WebFetch` | Lobsters JSON · 공식 release blog |
| Tier-2 | `mcp__tavily__tavily_extract` | Product Hunt 추가 카테고리 |
| Tier-2 | `mcp__tavily__tavily_search` | 한국 정책/규제 (time_range=7d) |
| Fallback | `WebSearch` | Tavily 실패 시 일반 웹 검색 보강 |
| File I/O | `Read`, `Write`, `Glob`, `Bash` | vault 입출력, daily glob (weekly), 디렉토리 생성 |

**사용 안 함**:
- Subagent dispatch (overnight v0.4.0의 inline 패턴 채택)
- 신규 MCP 서버 추가

## 12. Skill Triggers (Korean)

### `tech-brief` (daily)
- 직접: `tech-brief`, `tech brief`, "테크 브리핑", "테크 브리프"
- 데일리: "오늘의 SW 뉴스", "오늘의 개발자 뉴스", "오늘의 테크", "오늘의 깃허브 트렌딩", "오늘 핫한 repo"
- "지금" 계열: "지금 SW 트렌드", "지금 핫한 깃허브", "지금 SWE 뜨는 거", "지금 핫한 SW"
- Source-기반: "GeekNews 요약", "긱뉴스 요약", "Hacker News 핫한 거"
- 간접: "개발자 뉴스 브리핑", "최근 핫한 SW", "오늘 SWE 핫이슈"

### `tech-weekly-digest` (weekly/monthly)
- 직접: `tech-weekly-digest`
- 주간: "주간 테크 정리", "이번 주 SW 다이제스트", "주간 개발자 뉴스 롤업", "이번 주 테크 트렌드"
- 회고: "지난 주 테크 뉴스 요약", "지난 주 SW 정리"
- 월간 모드: "월간 테크 다이제스트", "지난 한 달 SW 트렌드"

→ 두 skill description은 명확히 분리 — daily는 "지금/오늘" 즉시, weekly는 "이번 주/지난 주/월간" 회고 트리거.

## 13. Versioning Roadmap

### v0.1.0 (이번 release)
- Tier-1 6 sources + Tier-2 4 conditional triggers
- Cross-validation + dedupe + scoring + domain tilt
- Daily skill + Weekly skill
- vault frontmatter + markdown body + chat 출력
- 시계열 carryover (어제 등장 이슈 짧게 처리)
- Empty section auto-collapse
- Configurable vault path (`.local.md`)
- WoW(week-over-week) 도메인 트렌드 비교

### v0.2+ (미루는 항목 — YAGNI)
- 사용자 호출 인자 (`--focus=ai`, `--lang=en`)
- 자동 cron 실행 / Notification (Slack / Discord push)
- 비교 기간 MoM (month-over-month) 등
- 사용자 클릭 피드백 학습 → tilt 자동 업데이트
- RSS 자동 fetch loop

## 14. Open Questions / 후속 결정 항목

- HN Algolia API rate limit 정책 (실측 필요 — 일일 30개 fetch만이라 큰 문제 없을 듯)
- GitHub Trending HTML structure 변경 빈도 (모니터링 후 fallback 동작 확인)
- Default vault path가 macOS 가정 — Linux/Windows 대응은 v0.2+
- Tavily MCP / Tavily search 정확도 측정 (영어 query vs 한국어 query 결과 품질 비교)
- 보고서 token 사용량 측정 (chat 출력 + 파일 저장이 호출당 token 얼마나 드는지 기록 후 v0.2 최적화)
