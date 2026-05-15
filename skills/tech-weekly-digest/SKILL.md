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

1. `Read(~/.claude/tech-brief.local.md)` 시도해 `vault_path` 결정 (없으면 default `~/workspace/wooksang-marketplace-documents`)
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
