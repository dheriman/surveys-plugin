# surveys — B2B SaaS Survey Design Plugin

A Claude Code plugin covering the full B2B SaaS survey motion: from prospect qualification through churn exit, plus internal RevOps feedback loops.

## Skills

| Skill | What it covers |
|-------|---------------|
| `surveys:index` | Journey map — which survey to use at each stage |
| `surveys:base` | Implementation guide: schema, guard logic, randomization, stats, UI patterns |
| `surveys:analysis` | How to analyze, segment, and act on aggregate survey data |
| `surveys:prospect` | Post-demo qualification + closed-lost win/loss |
| `surveys:post-sale` | Closed-won buying experience (first 48h) |
| `surveys:onboarding` | Implementation CES + first-value CSAT |
| `surveys:account-health` | Quarterly NPS + QBR prep + pre-renewal intent |
| `surveys:support` | Post-ticket/chat CSAT + CES |
| `surveys:churn-exit` | In-flow save attempt + post-cancel insight |
| `surveys:internal-revops` | Tools, process, dashboards, meeting effectiveness |

## Shared Data

`data/question-bank.md` — standardized response options, scale definitions, and reusable question patterns used across all surveys.

## Installation

### From GitHub (Claude Code)

```bash
/plugin marketplace add dheriman/surveys-plugin
/plugin install surveys@surveys-plugin
```

### Manual

Clone this repo and add the path to your `installed_plugins.json`.

## Design Principles

- **Goal first** — every survey starts with the decision it needs to inform
- **Stable slugs** — `question_key` and `option_value` never change across versions; they enable cross-version analysis
- **Server-side capture** — `user_id`, `plan_type`, and `usage_count` are always fetched server-side, never trusted from the client
- **Source tracking** — every response is tagged with its trigger channel from day one
- **Close the loop** — findings are only valuable if they reach the right team and respondents hear back

## Standard Metrics

| Metric | Scale | Use for |
|--------|-------|---------|
| NPS | 0-10 | Loyalty, relationship health |
| CSAT | 1-5 | Post-interaction satisfaction |
| CES | 1-7 | Ease of task; strong churn predictor |
