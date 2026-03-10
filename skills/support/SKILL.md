---
name: support
description: Use when designing a post-support survey for B2B SaaS — sent after a ticket or live chat is closed to measure resolution quality (CSAT) and customer effort (CES).
---

## Goals

- Measure whether the issue was actually resolved (not just closed)
- Measure the effort the customer had to expend to get resolution (CES)
- Measure satisfaction with the support experience (CSAT)
- Identify training gaps in support team
- Surface recurring product issues disguised as support requests
- Catch customers who are frustrated before they churn

## Survey Type and Length

- Primary metrics: CSAT (1-5) + CES (1-7)
- Length: 3-5 questions maximum — support surveys must be the shortest surveys you send. Customers just had a frustrating experience; every extra question is friction.
- Delivery: Automated email triggered by ticket closure, sent from support system. Can also be embedded at bottom of ticket resolution email ("How did we do? Click a rating below").
- Timing: Send within 15 minutes of ticket closure — before they lose context.
- Source tag: `source=support-ticket`

## Trigger and Timing

- Trigger: Ticket status changes to Resolved or Closed in helpdesk (Zendesk, Intercom, etc.)
- Delay: 0-15 minutes
- Cooldown: If same customer has multiple tickets in the same week, send only for the first closure
- Do not send if: Ticket was closed by the customer themselves without agent response (no experience to rate)

## Sample Questions (3-5 questions)

**Q1 — Resolution** (single_select, required) — put this first; it's the most important signal

"Was your issue fully resolved?"
- Yes, completely resolved
- Partially — there's still an open question
- No — the issue wasn't resolved

---

**Q2 — Effort** (CES 1-7, required)

"How easy was it to get your issue resolved?"

1 = Very Difficult | 7 = Very Easy

---

**Q3 — CSAT** (rating_scale 1-5, required)

"How satisfied are you with the support you received?"

1 = Very Unsatisfied | 5 = Very Satisfied

---

**Q4 — Root cause** (single_select, only show if Q1 != "Yes, completely resolved", randomize_options: true)

"What made it hard to get this resolved?" (anchor: Other)
- It took too many back-and-forth messages
- The solution didn't actually fix the problem
- Response time was too slow
- The agent didn't fully understand my issue
- I had to repeat myself multiple times
- Other

---

**Q5 — Open feedback** (free_text, optional)

"Any other comments about your support experience?"

## What to Do With the Data

- Q1 "No — not resolved" → reopen ticket automatically + notify support manager. Do not let this fall through.
- CSAT < 3 + Q1 "No" → escalate to senior support immediately; potential churn signal, notify CSM
- CES < 3 → flag to support ops; high-effort interactions are the #1 predictor of churn after support (not CSAT)
- Q4 aggregated weekly → identify top friction patterns for support team training
- Q5 free text → route to product team monthly; support tickets often surface product bugs and UX gaps before they hit roadmap
- Track CSAT and CES by: agent, issue category, product area, customer tier — segment everything

## Benchmark Targets (industry reference)

- CSAT: World-class B2B SaaS support = 4.5+/5.0; good = 4.2+; needs work = below 4.0
- CES: Target 5.5+/7; below 4.5 indicates systemic friction
- Resolution rate (Q1 "Yes"): Target 85%+; below 75% suggests systemic product or documentation issues
- Response rate for support surveys: typically 15-30%; in-ticket embed buttons (1-click rating) can reach 40%+

## Key Best Practices

- CES is a stronger predictor of churn than CSAT for support interactions. Prioritize reducing effort over maximizing delight.
- "High effort" interactions that are still rated CSAT 5 are common — customers appreciate a helpful agent even when the process was hard. Fix the process, not just the agent quality.
- 1-click rating in the resolution email (embedded stars or emoji) dramatically outperforms a link to a separate survey form for support interactions
- Never ask more than 5 questions. Support survey abandonment is highest of any survey type.
- If the same customer submits 3+ tickets in 30 days, notify their CSM regardless of CSAT scores — frequency is a churn signal even when satisfaction is high
- Tag survey responses with issue category (billing, technical, onboarding, etc.) from the ticket — this enables powerful "friction by category" analysis without adding a question to the survey
