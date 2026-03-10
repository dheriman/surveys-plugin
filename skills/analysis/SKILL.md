---
name: analysis
description: Use when analyzing B2B SaaS survey results — covers segmentation, statistical significance, cross-survey patterns, reporting, closing the feedback loop, and deciding when to iterate vs. run a new survey.
---

# Survey Analysis

## Analysis Workflow

1. Check sample size before interpreting anything (see Statistical Significance in surveys:base)
2. Segment before aggregating — overall averages hide the signal
3. Identify outliers — high and low scores both tell a story
4. Cross-tab quantitative results with auto-captured fields (`plan_type`, `account_age_days`, `usage_count`)
5. Read every open-text response — quantitative tells you what, qualitative tells you why
6. Identify 2-3 actionable findings — not a list of everything you found
7. Route findings to the right team with a clear ask
8. Close the feedback loop with respondents

---

## Segmentation Guide

| Segment by | What it reveals | When it matters most |
|------------|-----------------|----------------------|
| `plan_type` | Different needs and expectations by tier | Always — first cut on every analysis |
| `account_age_days` | Onboarding friction vs. long-term satisfaction | NPS, onboarding, churn |
| `usage_count` | Heavy vs. light users have opposite churn risk profiles | NPS, account health |
| `source` | Which channel drives most completions and best data quality | Monthly ops review |
| Survey version | Whether question changes shifted results | Cross-version NPS trend |
| Company size / industry | Segment-specific pain points (if collected) | Prospect, lost-deal |
| `responded_at` month/quarter | Seasonality and trend | Quarterly NPS |

---

## Reading NPS Results

- Don't act on NPS in isolation — always pair with an outcome question ("Did you achieve your goals?")
- A 5-point NPS swing is meaningful; 1-2 points is noise at typical SaaS volumes
- Segment by `plan_type` first — enterprise accounts score lower not because they're unhappier but because they have more stakeholders and higher expectations
- Track trend over time by cohort, not just snapshot — a cohort that started at 40 and moved to 55 is healthier than one that started at 60 and dropped to 55
- Detractor rate is more actionable than NPS score — it tells you the size of your churn risk pool

```sql
-- NPS trend by quarter and plan
SELECT
  date_trunc('quarter', responded_at) AS quarter,
  plan_type,
  round(100.0 * count(*) filter (where (answers->>'q_nps')::int >= 9) / count(*), 1) AS promoter_pct,
  round(100.0 * count(*) filter (where (answers->>'q_nps')::int <= 6) / count(*), 1) AS detractor_pct,
  round(
    100.0 * count(*) filter (where (answers->>'q_nps')::int >= 9) / count(*) -
    100.0 * count(*) filter (where (answers->>'q_nps')::int <= 6) / count(*),
  1) AS nps
FROM survey_responses r
JOIN surveys s ON s.id = r.survey_id
WHERE s.name = 'Relationship NPS'
GROUP BY quarter, plan_type
ORDER BY quarter, plan_type;
```

---

## Reading Open-Text Responses

- Read every response — never summarize datasets under 200 responses
- Cluster by theme, not sentiment — "too expensive" clusters with feature gaps and competitor wins, not with "bad support"
- The most actionable responses name a specific missing feature or specific friction point — flag these for product
- Promoter verbatims → marketing and sales enablement
- Detractor verbatims → CS for recovery, product for roadmap
- Use AI summarization only for datasets over 500 open-text responses; read manually below that

---

## Cross-Survey Pattern Analysis

These patterns reveal systemic issues that no single survey captures alone:

| Pattern | What it means | Who to tell |
|---------|---------------|-------------|
| High onboarding CES + churn-exit "not using enough" | Time-to-value too long; users never reached value | Product + CS |
| Low post-sale clarity + low NPS at 90 days | Sales overpromises; CS inherits misaligned expectations | Sales leadership |
| High support effort (low CES) + churn within 60 days of ticket | Support friction is a direct churn driver | Support ops |
| Lost-deal "missing feature X" + NPS detractors "missing feature X" | Feature gap is both an acquisition and retention problem | Product roadmap |
| High QBR scores + renewal intent "planning to renew" | Healthy segment — prioritize for expansion and case studies | CS + Marketing |

---

## Reporting Survey Results

### Audience framing

| Audience | What they care about | Format |
|----------|----------------------|--------|
| CEO / CRO | Revenue impact, churn risk, competitive signals | 3-5 bullet executive summary |
| VP CS | Account health trends, escalation list, CES scores | Segmented NPS trend + detractor list |
| VP Product | Feature gaps, friction patterns, verbatim quotes | Theme clusters with quote excerpts |
| Sales leadership | Win/loss patterns, decision criteria, competitive intel | Win rate by reason + competitor data |
| RevOps | Data quality, response rates, process adherence | Completion rates + source breakdown |

### What to always include in a survey readout
1. Sample size and response rate — so the audience calibrates confidence
2. Trend vs. last period — not just the current number
3. Top 2-3 findings in plain language
4. One specific action per finding, with a DRI and timeline
5. What you're not sure about yet — avoids overconfidence

---

## Closing the Feedback Loop

The highest-leverage thing most teams skip:

- **Within 24-48h:** CS follows up personally with all detractors (NPS 0-6) and unresolved support tickets
- **Within 1 week:** Share aggregate findings back to respondents — "Here's what we heard and what we're doing about it"
- **Within 2 weeks:** Publish findings internally to all GTM teams, not just the team that owns the survey
- **Within 1 quarter:** Resurvey the same segment after a fix to measure whether it worked

Teams that close the loop consistently see 20-40% higher response rates on the next cycle.

---

## When to Iterate vs. Run a New Survey

| Situation | Action |
|-----------|--------|
| Question wording needs tweaking | Patch version bump (see surveys:base versioning) |
| New trigger channel added | Add source tracking — no survey change needed |
| Finding is unclear — not sure why | Add one follow-up question to next cycle |
| Finding confirmed for 2+ quarters | Act on it; retire the question |
| n < 50 for a key segment | Don't report; wait for more data or broaden the segment |
| Response rate drops below 10% | Survey fatigue — reduce frequency or length |
| Major product or pricing change | New survey version to establish a fresh baseline |

---

## Common Analysis Mistakes

| Mistake | Fix |
|---------|-----|
| Reporting overall NPS without segmentation | Always segment by `plan_type` first |
| Acting on n < 30 | Flag the limitation; wait for more data |
| Treating correlation as causation | "Low NPS users churn more" does not mean low NPS causes churn |
| Only reporting positive findings | Detractor patterns are more actionable than promoter patterns |
| Showing raw counts instead of percentages | Show both when n > 50 |
| Findings with no recommended action | Every finding needs a "so what," a DRI, and a timeline |
| Never closing the feedback loop | Share findings back — it is the biggest driver of future response rates |
