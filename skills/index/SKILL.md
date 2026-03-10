---
name: index
description: Use when you need to identify which B2B SaaS survey to run at a given stage of the customer journey — maps journey stages to survey types, metrics, timing, and the skill to load next.
---

# Survey Index — Customer Journey Map

This plugin covers 10 survey types across the full B2B SaaS go-to-market motion, from first prospect contact through churn and internal ops feedback. Use this index to navigate to the right survey for your situation, then load the relevant skill for design details.

---

## By Journey Stage

| Stage | Audience | Survey | Primary Metric | Load next |
|-------|----------|--------|----------------|-----------|
| Post-demo (active prospect) | Prospect | Prospect — post-demo mode | Custom | `surveys:prospect` |
| Closed-lost | Former prospect | Prospect — lost-deal mode | Custom | `surveys:prospect` |
| Closed-won (day 1-2) | New customer, buyer | Post-sale | CSAT | `surveys:post-sale` |
| Implementation in progress | New customer, implementer | Onboarding — setup mode | CES | `surveys:onboarding` |
| First meaningful outcome | New customer, end user | Onboarding — first value mode | CSAT | `surveys:onboarding` |
| Ongoing (quarterly) | Established customer, champion | Account health — NPS mode | NPS | `surveys:account-health` |
| QBR preparation | Established customer, champion | Account health — QBR mode | Custom | `surveys:account-health` |
| 60-90 days pre-renewal | Established customer, decision maker | Account health — renewal mode | NPS + Intent | `surveys:account-health` |
| After ticket or chat closed | Any customer | Support | CSAT + CES | `surveys:support` |
| Cancellation flow / post-cancel | Churning customer | Churn exit | Custom | `surveys:churn-exit` |
| Internal GTM team feedback | AEs, CSMs, SDRs, ops | Internal RevOps | Custom | `surveys:internal-revops` |

---

## By Goal

| If your goal is... | Load this |
|--------------------|-----------|
| Improve win rate and understand what buyers value | `surveys:prospect` |
| Reduce early churn from misaligned expectations set during the sale | `surveys:post-sale` |
| Reduce time-to-value and implementation friction | `surveys:onboarding` |
| Track account loyalty and health over time | `surveys:account-health` |
| Identify at-risk accounts before renewal | `surveys:account-health` (renewal mode) |
| Reduce support-driven churn | `surveys:support` |
| Understand why customers leave | `surveys:churn-exit` |
| Improve GTM tools, processes, dashboards, or meeting culture | `surveys:internal-revops` |
| Analyze and report on existing survey data | `surveys:analysis` |
| Build survey infrastructure (schema, guard logic, UI patterns) | `surveys:base` |

---

## Metrics Quick Reference

| Metric | Full name | Scale | Use for |
|--------|-----------|-------|---------|
| NPS | Net Promoter Score | 0-10 | Loyalty, relationship health — never truncate to fewer points |
| CSAT | Customer Satisfaction Score | 1-5 | Post-interaction or milestone satisfaction |
| CES | Customer Effort Score | 1-7 | Ease of task completion — strongest churn predictor |
| Custom | N/A | Varies | When no standard metric captures the goal |

---

## Standard Response Options

Shared option sets (roles, company sizes, churn reasons, etc.) live in `data/question-bank.md` in this plugin. Reference it when building any survey to maintain consistent `option_value` slugs across surveys — this enables cross-survey analysis.

---

## All Skills in This Plugin

| Skill | Description |
|-------|-------------|
| `surveys:index` | This file. Journey map and navigation. |
| `surveys:base` | Implementation guide: schema, guard logic, randomization, stats, UI patterns |
| `surveys:analysis` | How to analyze, segment, and act on aggregate survey data |
| `surveys:prospect` | Post-demo qualification and closed-lost win/loss |
| `surveys:post-sale` | Closed-won buying experience survey (first 48h) |
| `surveys:onboarding` | Implementation CES and first-value CSAT |
| `surveys:account-health` | Quarterly NPS, QBR prep, and pre-renewal intent |
| `surveys:support` | Post-ticket/chat CSAT and CES |
| `surveys:churn-exit` | In-flow save attempt and post-cancel insight |
| `surveys:internal-revops` | Tools, process, dashboards, and meeting effectiveness for GTM teams |
