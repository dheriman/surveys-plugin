---
name: onboarding
description: Use when designing surveys for the B2B SaaS early customer experience — covers two trigger points: completion of onboarding/implementation (CES-focused) and the customer's first meaningful value moment (CSAT-focused).
---

## Goals

Two distinct but related goals:

1. **Onboarding completion:** Measure effort required to get set up (CES). Identify friction in the implementation process — docs, integrations, support quality, time-to-live. Goal: reduce time-to-value and improve implementation experience.
2. **First value moment:** Validate that the product delivered on its promise at the first key outcome. Identify what almost didn't work. Goal: confirm product-market fit signal, catch early churn risk, surface expansion interest.

## When to Split vs. Combine

- **Combine** for SMB/PLG products where one person sets up and uses the product in the same week
- **Split into two surveys** for enterprise where the implementation team is not the end users, or where go-live and first outcome are weeks apart
- Rule of thumb: if setup takes > 2 weeks, run them as separate surveys

## Survey Type and Length

- Onboarding completion: CES (1-7 scale) as primary metric + 3-5 supporting questions
- First value: CSAT (1-5) as primary metric + 3-5 supporting questions
- Combined: 6-9 questions total
- Delivery: In-app (if the product supports it) or email from CSM

## Trigger and Timing

| Trigger | Survey focus | Timing |
|---------|-------------|--------|
| Onboarding checklist completed / go-live milestone reached | CES / setup effort | Within 24h of milestone |
| User completes first key action (export, publish, close, generate, etc.) | CSAT / first value | 5-15s after action completes, or email same day |

- For email delivery: send from CSM, not automated system
- Source tags: `source=onboarding-complete` and `source=first-value`

## Sample Questions

### Onboarding Completion (CES-focused, 5-7 questions)

Q1 — Setup effort (CES 1-7, required)
"Overall, how easy was it to get [product] set up and ready to use?"
1 = Very Difficult | 7 = Very Easy

Q2 — Time to value (single_select, required)
"How long did it take from signing to getting real value from the product?"
- Less than 1 week
- 1-2 weeks
- 2-4 weeks
- 1-3 months
- More than 3 months

Q3 — Biggest friction (multi_select, required, randomize_options: true)
"Where did you run into the most friction during setup?" (anchor: "None — it was smooth")
- Documentation was unclear or incomplete
- Integrations were difficult to configure
- Data migration or import
- Getting team members onboarded
- Support response time
- None — it was smooth

Q4 — Documentation quality (rating_scale 1-5, required)
"How helpful were our help docs and resources during setup?"
1 = Not helpful | 5 = Extremely helpful

Q5 — Support quality (rating_scale 1-5, only show if they used support — use skip logic)
"How would you rate the support you received during onboarding?"
1 = Poor | 5 = Excellent

Q6 — What to improve (free_text, optional)
"What's one thing we could do to make onboarding faster or easier?"

### First Value Moment (CSAT-focused, 4-6 questions)

Q1 — Value CSAT (rating_scale 1-5, required)
"How well did [product] deliver on what you were expecting in this first outcome?"
1 = Fell short of expectations | 5 = Exceeded expectations

Q2 — Time to value satisfaction (single_select, required)
"How do you feel about how long it took to get to this first result?"
- Faster than expected
- About what I expected
- Slower than expected

Q3 — What almost didn't work (free_text, optional)
"Was there anything that almost got in the way of reaching this outcome?"

Q4 — Confidence (rating_scale 1-5, required)
"How confident are you in expanding use of [product] across your team?"
1 = Not confident | 5 = Very confident

Q5 — Feature gaps (free_text, optional)
"Is there anything you wish the product could do that it currently can't?"

Q6 — Success story (free_text, optional)
"In a sentence or two, what outcome did you achieve?" (Use for case study pipeline — flag positive responses to marketing)

## What to Do With the Data

### Onboarding responses:
- CES < 4 → flag to CSM + implementation lead immediately; schedule a call
- "Biggest friction" aggregated monthly → prioritize documentation and integration improvements
- Q6 (what to improve) → route to product and CS ops weekly

### First value responses:
- CSAT < 3 → CSM reaches out personally within 24h; early churn risk
- Q4 confidence < 3 → CS schedules expansion conversation to unblock adoption
- Q6 success story with CSAT = 5 → route to marketing for case study or testimonial outreach

## Key Best Practices

- CES (effort) is a better predictor of early churn than CSAT for onboarding surveys — prioritize it
- For enterprise: interview the implementation lead directly rather than a survey; surveys work better for SMB/mid-market onboarding
- Never ask NPS during onboarding — it's too early; the relationship isn't established yet
- The "what almost didn't work" question consistently surfaces the highest-value product feedback — never cut it
- If combined survey, put setup questions before value questions (chronological order)
