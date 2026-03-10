---
name: post-sale
description: Use when designing a post-sale survey for B2B SaaS — sent to the new customer within 48h of a closed-won deal to capture buying experience, set expectations, and surface early risk signals.
---

## Goals

- Capture what drove the final decision (reinforce for marketing/sales)
- Understand expectations set during the sales process (catch misalignment early)
- Identify who else needs to be involved in onboarding
- Surface any anxieties or concerns before they become churn risks
- Establish a baseline for measuring onboarding success later

## Survey Type and Length

- Primary metric: CSAT (1-5) on buying experience
- Length: 5-7 questions
- Delivery: Email from Customer Success or AE — personal sender, not automated no-reply
- Timing: 24-48h after contract signed. Don't wait — excitement is highest, memory is freshest. Don't send same day — let them breathe after the close.

## Trigger and Timing

- Trigger: Opportunity stage moves to Closed-Won in CRM
- Delay: 24-48h
- Sender: Assigned CSM if one exists; otherwise the AE
- Source tag: `source=post-sale`
- Do not send if: The customer already had a kickoff call scheduled same day — handle it verbally instead

## Sample Questions (5-7)

**Q1 — Buying experience CSAT** (rating_scale 1-5, required)

"Overall, how would you rate your experience working with us during the sales process?"

1 = Poor | 5 = Excellent

---

**Q2 — Decision factor** (single_select, required, randomize_options: true)

"What was the most important factor in your decision to move forward with us?" (anchor: Other)

- Feature fit — it does what we need
- Ease of implementation
- Price / value
- Trust in the team
- Speed to get started
- Recommendation from a peer
- Other

---

**Q3 — Expectations clarity** (single_select, required)

"How clear are you on what success looks like in the first 90 days?"

- Very clear — we have defined goals
- Somewhat clear — we have a general idea
- Not clear — we're figuring it out as we go

---

**Q4 — Onboarding concern** (free_text, optional)

"Is there anything you're worried about or want us to know as we get started?"

---

**Q5 — Stakeholders** (free_text or multi_select, optional)

"Who else on your team should be involved in the onboarding process?"

(free_text works well here — prompts them to share names/roles)

---

**Q6 — Definition of success** (free_text, optional)

"In your own words, what does a successful first 90 days look like for you?"

---

**Q7 — How they heard about you** (single_select, optional, randomize_options: true)

"How did you first hear about us?" (anchor: Other / Don't remember)

- Colleague or peer recommendation
- Online search
- Review site (G2, Capterra, etc.)
- Conference or event
- Social media
- Outbound outreach from our team
- Other

## What to Do With the Data

- CSM reads before kickoff call — Q4 (concerns) and Q6 (success definition) shape the kickoff agenda
- Flag CSAT < 3 immediately to sales manager — sales process issue needs addressing
- Q3 "Not clear" responses → CSM schedules an extra 30-min alignment call before kickoff
- Q2 aggregated monthly → informs which value props are actually closing deals (often different from what sales thinks)
- Q5 stakeholder names → add to account in CRM, invite to kickoff

## Key Best Practices

- This is the first impression of the post-sale experience — tone matters. Warm, brief, human.
- Do not ask NPS yet — they haven't experienced the product. NPS before value = noise.
- Q4 (concern) is the highest-signal question. Many CSMs use this verbatim to open kickoff calls: "You mentioned you were worried about X — let's start there."
- Keep it under 5 minutes. They just signed a contract; they're excited but busy.
- Don't use this survey to upsell or cross-sell. Pure listening mode.
