---
name: internal-revops
description: Use when designing internal RevOps surveys for B2B SaaS go-to-market teams — covers four modes: tool/tech stack feedback, process/workflow feedback, dashboard/reporting feedback, and meeting effectiveness feedback.
---

## Goals

Internal surveys serve different goals than customer surveys:

1. **Tool/tech stack:** Understand adoption, frustration, redundancy, and gaps in the GTM tech stack. Prioritize tool investments and rationalization.
2. **Process/workflow:** Surface friction, time waste, unclear ownership, and improvement opportunities in GTM processes (handoffs, pipeline review, forecasting, etc.).
3. **Dashboard/reporting:** Understand whether reports and dashboards are actually useful, trusted, and used. Identify missing data and misleading metrics.
4. **Meeting effectiveness:** Evaluate whether recurring meetings (pipeline review, QBR, team standup, ops review) are worth the time they consume.

## Key Differences from Customer Surveys

- Anonymity is critical — team members will not give honest feedback if they fear repercussions. Always use anonymous collection or guarantee anonymity explicitly.
- Shorter cadence is acceptable — quarterly internal surveys are fine; monthly pulse checks on specific topics are useful after changes.
- Internal response rates are higher (70-90%) when leadership visibly commits to acting on the results and sharing findings back to the team.
- Open-text responses are more valuable internally than externally — teams will write detailed, specific feedback when they believe it will be read and acted on.

## Survey Type and Length

| Mode | Length | Cadence | Primary metric |
|------|--------|---------|---------------|
| Tech stack | 8-12 questions | Annual or after major tool changes | Custom satisfaction + NPS per tool |
| Process | 6-10 questions | Semi-annual or post-process change | Custom friction score |
| Dashboard/reporting | 5-8 questions | Quarterly or after dashboard refresh | CSAT per dashboard |
| Meeting effectiveness | 4-6 questions | After any recurring meeting format change, or quarterly | Custom value score |

## Trigger and Timing

| Mode | Trigger | Timing |
|------|---------|--------|
| Tech stack | Annual review cycle OR after tool consolidation/addition | Q4 or within 30 days of major change |
| Process | Post-process change OR semi-annual | 30 days after a process change goes live |
| Dashboard | After a reporting refresh OR quarterly | Within 1 week of report delivery or quarter end |
| Meeting | After recurring meeting format changes OR quarterly | Within 24h of the meeting |

- Always send from a named RevOps leader (not automated), with a note on why you're asking and what will be done with results
- Share results back to the team within 2 weeks — this is what drives future participation

## Sample Questions

### Tool / Tech Stack (8-10 questions)

Context: For each major tool (CRM, SEP, BI, enrichment, dialer, etc.), ask separately or use a matrix with tool names as rows. Matrix works here because all questions are the same structure.

Per-tool questions (repeat for each tool, or use matrix format):

**Q1 — Usage frequency (single_select)**
"How often do you use [Tool]?"
- Daily
- Several times a week
- Weekly
- Monthly or less
- Never

**Q2 — Usefulness (rating_scale 1-5)**
"How valuable is [Tool] to your day-to-day work?"
1 = Not valuable | 5 = Essential

**Q3 — Friction (rating_scale 1-5)**
"How easy is [Tool] to use for your job?"
1 = Very difficult | 5 = Effortless

**Q4 — Tool NPS (0-10, per tool)**
"How likely are you to recommend keeping [Tool] in our stack?"

Global questions (end of survey):

**Q5 — Biggest gap (free_text, optional)**
"What tool or capability is missing from our stack that would make you more effective?"

**Q6 — Redundancy (free_text, optional)**
"Are there any tools we have that you think overlap too much or could be replaced?"

**Q7 — Training needs (multi_select, randomize_options: true)**
"Which tools do you feel you could use better with more training or documentation?"
[List of tools as options]

---

### Process / Workflow (6-8 questions)

**Q1 — Process list (multi_select, required)**
"Which of these processes do you participate in regularly?" (for context)
- Lead handoff (SDR to AE)
- Opportunity handoff (Sales to CS)
- Pipeline review / forecast
- QBR preparation
- Account planning
- Campaign briefing
- Quote / contract approval
- Other

**Q2 — Overall process friction (rating_scale 1-5, required)**
"Overall, how smooth are the GTM processes you participate in?"
1 = Very frustrating | 5 = Very smooth

**Q3 — Biggest friction point (single_select, required, randomize_options: true)**
"What causes the most friction in your work right now?" (anchor: Other)
- Unclear ownership / handoffs between teams
- Inconsistent data quality in CRM
- Too many approval steps or bottlenecks
- Processes that aren't documented or followed consistently
- Manual work that should be automated
- Too many meetings cutting into selling/CS time
- Other

**Q4 — Time waste (free_text, optional)**
"What's one thing you do regularly that feels like a waste of your time?"

**Q5 — Process improvement priority (free_text, optional)**
"If you could fix one process or workflow problem this quarter, what would it be?"

**Q6 — Cross-team collaboration (rating_scale 1-5, required)**
"How well does your team collaborate with adjacent teams (e.g., Sales with CS with Marketing)?"
1 = Lots of friction | 5 = Very smooth

---

### Dashboard / Reporting (5-7 questions)

Context: For each major dashboard or report (pipeline dashboard, revenue forecast, CS health board, marketing attribution, etc.), consider asking per-report or asking globally.

**Q1 — Dashboard usage (multi_select, required)**
"Which dashboards or reports do you use at least monthly?" [list your actual reports]

**Q2 — Trust in data (rating_scale 1-5, required)**
"How much do you trust the accuracy of the data in your key dashboards?"
1 = I don't trust it | 5 = Fully trust it

**Q3 — Decision-making usefulness (rating_scale 1-5, required)**
"How useful are your current dashboards for making day-to-day decisions?"
1 = Not useful | 5 = Very useful

**Q4 — Missing metrics (free_text, optional)**
"What metric or data point do you wish you had easy access to?"

**Q5 — Confusing or misleading (free_text, optional)**
"Is there any metric or report that you find confusing or that you think gives a misleading picture?"

**Q6 — Report format preference (single_select, optional)**
"How do you prefer to receive key reporting?"
- Self-serve dashboard I check myself
- Automated email digest
- Discussed in a recurring meeting
- Combination of the above

---

### Meeting Effectiveness (4-5 questions)

Note: Run this survey per meeting type (pipeline review, team standup, ops review, etc.) for specificity.

**Q1 — Meeting value (rating_scale 1-5, required)**
"How valuable is [Meeting Name] to your work?"
1 = Waste of time | 5 = Essential

**Q2 — Preparation quality (rating_scale 1-5, required)**
"How well-prepared are participants when they come to this meeting?"
1 = Rarely prepared | 5 = Always well-prepared

**Q3 — Action clarity (single_select, required)**
"When [Meeting Name] ends, how clear are the actions and owners?"
- Very clear — everyone knows what they're doing next
- Somewhat clear — a few things fall through the cracks
- Unclear — it often ends without clear next steps

**Q4 — Format suggestion (free_text, optional)**
"What's one change that would make this meeting more valuable?"

**Q5 — Should it exist (single_select, required)**
"In its current form, should this meeting continue?"
- Yes — it's working well
- Yes, but with changes (please explain in Q4)
- No — it should be cancelled or replaced with something else

## What to Do With the Data

### Tech stack:
- Tool with average NPS < 4/10 across team: flag for rationalization review
- "Missing tool" free text: route to RevOps quarterly planning
- Low usage + high friction: candidate for replacement or training investment

### Process:
- Q4 (time waste) + Q5 (fix one thing): top 3 themes go directly to RevOps roadmap
- Q3 (friction) patterns: identify which team owns the problem and assign DRI
- Resurvey 90 days after any process change to measure improvement

### Dashboard/reporting:
- Q2 trust < 3: data quality audit before any other improvements
- Q4 missing metrics: roadmap for next analytics sprint
- Q5 confusing metrics: immediate review; misleading metrics are worse than no metrics

### Meeting effectiveness:
- Q5 "No — should be cancelled" > 30% of responses: discuss publicly with team; cancel or restructure
- Q1 < 3 average: shorten meeting by 50% and restructure agenda before next run
- Share results with all meeting participants — transparency here drives the most improvement

## Key Best Practices

- **Anonymize all internal surveys.** "We'll keep this anonymous" is not enough — use a tool or form that doesn't show names. If people doubt anonymity, they answer positively regardless of truth.
- **Share results back to the team within 2 weeks** with a "here's what we heard, here's what we're doing about it" summary. This single step drives future survey participation more than any incentive.
- **Don't survey too frequently** — quarterly for most, semi-annual for deeper surveys. Survey fatigue is real internally and kills response quality.
- **Calibrate by role:** AEs, SDRs, CSMs, and managers have different experiences of the same tools and processes. Always segment results by role before acting.
- **Treat low meeting value scores as a budget conversation** — time is the most expensive resource in a GTM org. A 60-minute weekly meeting with 10 people costs 520 person-hours per year.
