---
name: churn-exit
description: Use when designing a churn or cancellation exit survey for B2B SaaS — triggered when a customer initiates cancellation, to understand the real reason for churn, identify salvage opportunities, and improve retention.
---

## Goals

- Understand the real reason for cancellation (often different from what CSMs assume)
- Identify whether the churn was preventable
- Surface salvage opportunities (timing, pricing, missing feature)
- Improve retention by feeding patterns back to product, sales, and CS
- Leave the door open for future return

## Two Modes: In-Flow vs. Post-Cancellation

- **In-flow:** Survey embedded in the cancellation flow itself, before final confirmation. Higher response rate. Allows a save offer based on the reason given. Best practice: ask 1-2 questions before final "Yes, cancel" button.
- **Post-cancellation email:** Survey sent after cancellation is confirmed. Lower response rate (15-25%) but the customer isn't in an emotional moment. More honest, more thoughtful answers. Best for understanding patterns at scale.

Use both: in-flow for save attempts, post-cancellation email for honest insight.

## Survey Type and Length

- Type: Custom (no standard metric applies — NPS is meaningless at point of cancellation)
- In-flow: 1-2 questions maximum (before the save offer)
- Post-cancellation email: 4-6 questions
- Delivery: In-flow = embedded in app cancellation UI. Post-cancellation = automated email 1-3 hours after cancellation confirmed.
- Source tags: `source=cancel-in-flow` and `source=cancel-post`

## Trigger and Timing

- In-flow: User clicks "Cancel subscription" or enters cancellation flow
- Post-cancellation email: 1-3 hours after cancellation confirmed (same day, while context is fresh)
- Never send the post-cancellation survey if the customer already completed the in-flow survey AND was successfully saved (they didn't actually cancel)
- Do not send to churned customers again after 30 days — let it go

## Sample Questions

### In-Flow (1-2 questions — shown before final cancel confirmation)

**Q1 — Primary reason** (single_select, required, randomize_options: true)

"Before you go — what's the main reason you're canceling?" (anchor: Other)

- Too expensive for the value I'm getting
- Missing a feature I need
- Switching to a different solution
- Not using it enough to justify the cost
- Project or initiative was paused
- Team or company changes
- Other

**Save offer logic based on Q1:**

- "Too expensive" → show pricing adjustment offer or pause option
- "Missing a feature" → ask which feature; if on roadmap, offer to stay until launch
- "Not using it enough" → offer a pause instead of cancel
- "Switching to a different solution" → ask which one (competitive intelligence)
- "Project paused" → offer pause option or future re-engagement

### Post-Cancellation Email (4-6 questions)

**Q1 — Primary reason** (same single_select as above — gets more honest answers post-cancel)

**Q2 — Preventability** (single_select, required)

"Looking back, do you think there was anything we could have done to keep you as a customer?"

- Yes — there was a specific thing
- Possibly — but it would have been a stretch
- No — the circumstances were outside anyone's control

**Q3 — What we could have done** (free_text, only show if Q2 = "Yes", optional)

"What specifically could we have done?"

**Q4 — Destination** (single_select, optional, randomize_options: true)

"What will you use instead?" (anchor: Nothing / going without, Not sure yet)

- A specific competitor (free_text follow-up)
- Building in-house
- A different category of tool
- Nothing / going without
- Not sure yet

**Q5 — Return likelihood** (single_select, required)

"Would you consider coming back in the future?"

- Yes — if circumstances change
- Possibly — if certain things change about the product
- Unlikely

**Q6 — Parting feedback** (free_text, optional)

"Is there anything else you'd want us to know?"

## What to Do With the Data

### In-flow responses:

- Route Q1 reason to CRM immediately — tag the account with churn reason before it closes
- Trigger save offers dynamically based on reason (see save offer logic above)
- Track save offer conversion rate by reason type monthly

### Post-cancellation responses:

- Q2 "Yes — preventable" responses → route to CS manager + VP CS weekly; these are process failures
- Q3 "What we could have done" → route to product team monthly alongside lost-deal feature gaps
- Q4 destination → competitive intelligence; track which competitors are winning and losing against you over time
- Q5 "Possibly — if certain things change" → add to re-engagement nurture sequence in 6 months
- Q5 "Yes — if circumstances change" → flag for proactive outreach in 3-4 months

## Key Best Practices

- The #1 mistake with exit surveys: using them to re-pitch. Any hint of sales in a cancel flow destroys trust. The goal is to understand, not to close.
- In-flow surveys have 60-80% completion rates when embedded before the final confirmation button — far higher than any other survey type. Use this.
- The stated reason and the real reason are often different. "Too expensive" frequently means "didn't get enough value." Follow up with Q3 (what could we have done) to get beneath the surface.
- Offer a pause option for "not using enough" and "project paused" — this converts 15-30% of would-be churns into pauses and keeps future revenue alive.
- Track churn reasons by cohort (onboarding month, plan type, company size, industry) — the patterns are more valuable than individual responses.
- Send post-cancellation survey from a human (CSM or CEO for SMB), not automated no-reply. A personal note asking "can I understand what went wrong?" gets dramatically higher response rates and more honest answers.
- Never guilt-trip or use emotional manipulation in cancel flows. Dark patterns (hiding the cancel button, guilt language like "I want to give up on [benefit]") damage brand permanently and are increasingly illegal in many jurisdictions.
