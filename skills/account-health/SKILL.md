---
name: account-health
description: Use when designing B2B SaaS account health surveys — covers three cadences: quarterly relationship NPS, CS/QBR check-in, and pre-renewal intent signal (60-90 days before renewal).
---

## Goals

Three modes, all measuring relationship health:

1. **Quarterly NPS:** Track loyalty trend over time. Identify detractors early. Generate promoter evidence for marketing.
2. **QBR / CS check-in:** Understand outcomes delivered, blockers, stakeholder sentiment, and expansion readiness before a business review meeting.
3. **Pre-renewal intent:** Surface churn risk and expansion intent 60-90 days before renewal while there's still time to act.

## Survey Type and Length

| Mode | Primary metric | Length | Cadence |
|------|----------------|--------|---------|
| Quarterly NPS | NPS (0-10) | 3-5 questions | Every 90 days |
| QBR prep | Custom + NPS | 5-8 questions | 1-2 weeks before QBR |
| Pre-renewal | NPS + custom | 5-7 questions | 60-90 days before renewal date |

- Delivery: Email from CSM (personal sender). For QBR prep, frame it as "help me prepare for our meeting."
- Cooldown: Never send more than one account health survey per 45 days. If a QBR prep and quarterly NPS would overlap, skip the standalone NPS and roll it into the QBR survey.

## Trigger and Timing

| Mode | Trigger | Timing |
|------|---------|--------|
| Quarterly NPS | Calendar cadence | Every 90 days; avoid December |
| QBR prep | QBR meeting scheduled in calendar | 7-10 days before the meeting |
| Pre-renewal | Contract renewal date in CRM | 75-90 days before renewal |

- Segment NPS: only send to accounts with at least 30 days of active usage — new customers skew NPS low for reasons unrelated to loyalty.
- Sample: For large accounts with many users, survey the economic buyer + champion only (not all users) for account-level NPS.

## Sample Questions

### Quarterly NPS (3-5 questions)

**Q1 — NPS (0-10, required)**
"How likely are you to recommend [product] to a colleague or peer?"
0 = Not at all likely | 10 = Extremely likely

**Q2 — NPS follow-up (free_text, required for detractors 0-6 and passives 7-8; optional for promoters 9-10)**
Use skip logic:
- Detractors (0-6): "We're sorry to hear that. What's the primary thing we could do to improve?"
- Passives (7-8): "Thanks — what would it take to move from a [score] to a 10?"
- Promoters (9-10): "Glad to hear it! What's the main reason for your score?"

**Q3 — Outcome achieved (single_select, required)**
"In the past quarter, have you achieved the outcomes you were expecting from [product]?"
- Yes, fully
- Partially — some gaps remain
- Not yet — still working toward it
- No — we haven't seen the expected results

**Q4 — Top blocker (free_text, optional — only show if Q3 ≠ "Yes, fully")**
"What's the biggest thing getting in the way of achieving your goals?"

---

### QBR Prep (5-8 questions)

**Q1 — Outcomes rating (rating_scale 1-5, required)**
"How would you rate the business outcomes you've achieved with [product] over the past quarter?"
1 = Far below expectations | 5 = Exceeded expectations

**Q2 — Top win (free_text, optional)**
"What's one specific result or win you'd highlight from this quarter?"

**Q3 — Top challenge (free_text, optional)**
"What's one thing you wish was working better?"

**Q4 — Adoption health (single_select, required)**
"How would you describe team adoption of [product] right now?"
- Strong — most of the team is using it consistently
- Moderate — core users are active but broader adoption is limited
- Struggling — we're not using it as much as we planned

**Q5 — Stakeholder sentiment (rating_scale 1-5, required)**
"How would leadership at your company rate the value of this investment so far?"
1 = Skeptical | 5 = Very supportive

**Q6 — Priority for next quarter (free_text, optional)**
"What's your top priority for the next quarter that we should focus on?"

**Q7 — Expansion interest (single_select, optional, randomize_options: true)**
"Are there areas where you'd want to expand your use of [product]?" (anchor: Not at this time)
- Add more users / seats
- Activate features we're not yet using
- Explore a higher tier / plan
- Integrate with additional tools
- Not at this time

---

### Pre-Renewal (5-7 questions)

**Q1 — Renewal intent (single_select, required)**
"As your renewal approaches, what's your current thinking?"
- Planning to renew — no question
- Likely to renew, but evaluating options
- Unsure — depends on some open questions
- Actively considering canceling or switching

**Q2 — Value ROI (rating_scale 1-5, required)**
"How would you rate the return on your investment in [product] over the past year?"
1 = Not worth it | 5 = Clearly worth it

**Q3 — Risk factors (multi_select, optional — only show if Q1 ≠ "Planning to renew", randomize_options: true)**
"What would need to be true for you to confidently renew?" (anchor: Nothing specific — just need time)
- Better pricing or terms
- Specific feature gaps addressed
- Improved support or response times
- Better adoption across our team
- Stronger ROI evidence
- Nothing specific — just need time

**Q4 — Expansion interest (single_select, optional)**
"Are you interested in discussing expanded use or higher tiers at renewal?"
- Yes, let's discuss
- Maybe — depends on the conversation
- No, just the current scope

**Q5 — NPS (0-10, required)**
"How likely are you to recommend [product] to a peer?"

**Q6 — Open feedback (free_text, optional)**
"Anything else you'd want us to know before your renewal?"

## What to Do With the Data

### NPS responses:
- Detractors (0-6): CSM reaches out personally within 24h — not automated. Churn risk.
- Passives (7-8): CSM follows up within 1 week, focused on "what would make this a 10."
- Promoters (9-10): Route to marketing for case study / reference / review request.
- Track NPS trend by cohort (plan type, company size, industry) — aggregate is less useful than segmented trend.

### QBR prep responses:
- CSM reviews all responses before the meeting — they shape the agenda.
- Q5 (leadership sentiment) < 3: escalate to CS manager; executive sponsor may be needed.
- Q7 expansion interest: add expansion opportunity to CRM pipeline.

### Pre-renewal responses:
- Q1 "Unsure" or "Actively considering canceling": escalate to CS manager immediately; trigger save playbook.
- Q3 "Risk factors": CSM addresses each one specifically in renewal conversation.
- Q4 expansion interest: AE + CSM coordinate on expansion offer at renewal.

## Key Best Practices

- QBR prep surveys are among the highest-ROI surveys in B2B SaaS — they make CSMs dramatically better prepared and make customers feel heard before the meeting.
- Never send pre-renewal survey cold — it should come after the CSM has already been in contact, or it feels like an automated alarm.
- NPS alone is insufficient for account health — always pair with an outcome question (Q3 in quarterly NPS above).
- Segment NPS by account tier; enterprise accounts routinely score lower not because they're unhappier but because they have higher expectations and more stakeholders.
- Track the gap between NPS score and renewal rate by segment — this tells you how predictive NPS actually is for your product.
