---
name: prospect
description: Use when designing a survey for B2B SaaS prospects — either post-demo to qualify fit and understand buying criteria, or post-close-lost to understand why a deal was lost.
---

## Goals

What this survey is trying to learn. There are two modes:

**1. Active prospect / post-demo** — Understand pain, fit, alternatives, and buying criteria to improve the sales process and messaging. Specific goals:
- Identify the prospect's role and influence in the buying decision
- Understand what triggered the evaluation and what they're trying to solve
- Learn which alternatives they're considering
- Surface what matters most to them so the AE can tailor the follow-up
- Gauge how well the demo landed and whether next steps are clear

**2. Lost-deal** — Understand why the deal was lost, what competitor won, and what (if anything) could have changed the outcome. Specific goals:
- Identify the primary reason for the loss (price, features, competitor, timing, etc.)
- Capture specific capability gaps that influenced the decision
- Assess future re-engagement potential
- Feed recurring patterns back to product and sales leadership

---

## Survey Type and Length

- **Post-demo:** Custom survey, 5-7 questions. Send within 24h of demo — ideally 2-4h after.
- **Lost-deal:** Custom survey, 5-8 questions. Send within 48-72h of closed-lost decision while memory is still fresh.
- **Delivery:** Email link (not in-app — they're prospects, not users). Use `?source=post-demo` or `?source=lost-deal` in the survey URL to segment responses.
- **Keep it short.** Prospects have no obligation to respond. Every extra question hurts response rate.

---

## Trigger and Timing

**Post-demo:**
- Automated email sent 2-4h after the demo ends.
- Send from the AE's email address, not a no-reply address. Personal sender = higher open rate and more honest responses.
- No incentive needed — curiosity and the relationship carry it.

**Lost-deal:**
- Triggered when the opportunity stage moves to Closed-Lost in the CRM.
- Wait 24-48h before sending. Do not pile on immediately after the rejection — give them space.
- Send from the AE or CS lead who owned the deal.
- A genuine "your feedback helps us improve" message is more effective than any incentive.

---

## Sample Questions

### Post-Demo (5-7 questions)

**Q1 — Role** (single_select, required)
"What best describes your role in this evaluation?"
- Economic buyer (approves budget)
- Champion / project owner (driving the initiative)
- Technical evaluator
- End user
- Other

**Q2 — Trigger** (single_select, required)
"What triggered this evaluation right now?"
- We have a specific problem we need to solve
- Our current solution is failing us
- We're expanding and need to scale
- Exploring options for future planning
- Other

**Q3 — Primary pain** (free_text, optional)
"What's the #1 problem you're hoping to solve?"

**Q4 — Alternatives** (multi_select, required, randomize_options: true)
"Which other solutions are you currently evaluating?"
- [List known competitors in the space, randomized]
- Building in-house
- Staying with current solution
- None — evaluating only you  *(anchor — always last)*

**Q5 — Decision criteria** (multi_select, max 3, required, randomize_options: true)
"What are the top factors in your decision?" (pick up to 3)
- Price / total cost
- Ease of implementation
- Feature depth
- Integration with existing tools
- Vendor reputation / trust
- Speed to value
- Support quality
- Security / compliance

**Q6 — Demo impression** (rating_scale 1-5, required)
"How well did today's demo address your needs?"
1 = Not at all | 5 = Perfectly

**Q7 — Next step clarity** (single_select, required)
"How clear are you on next steps after today?"
- Very clear — we know exactly what happens next
- Somewhat clear — a few open questions
- Not clear — I need more information before moving forward

---

### Lost-Deal (6-8 questions)

**Q1 — Primary reason** (single_select, required, randomize_options: true)
"What was the primary reason you went in a different direction?"
- Chose a competitor — better features
- Chose a competitor — better price
- Chose a competitor — existing relationship
- Decided to build in-house
- No budget approved
- Project was deprioritized / cancelled
- Timing wasn't right
- Other  *(anchor — always last)*

**Q2 — Competitor** (single_select or free_text, optional)
"If you chose another vendor, which one?"
*(Use a short list of known competitors if available; otherwise leave as free text)*

**Q3 — Missing capability** (free_text, optional)
"Was there a specific feature or capability we were missing that influenced your decision?"

**Q4 — Price sensitivity** (single_select, required)
"How did our pricing factor into your decision?"
- Price was the main reason we didn't choose you
- Price was a factor but not the deciding one
- Price was not a significant factor

**Q5 — What would change it** (free_text, optional)
"Is there anything we could have done differently that might have changed the outcome?"

**Q6 — Future consideration** (single_select, required)
"Would you consider us again in the future?"
- Yes, definitely — circumstances may change
- Possibly — if certain things change on your end
- Unlikely

**Q7 — Process NPS** (rating_scale 0-10, optional)
"Based on your experience with our sales process, how likely are you to recommend us to a colleague who has this problem?"
*(This is a process quality signal, not a purchase signal — valid even for non-buyers)*

---

## What to Do With the Data

### Post-demo responses:
- Route to the AE immediately — they should read it before any follow-up call.
- Flag responses where demo impression is less than 3 for SDR/AE coaching.
- Aggregate "decision criteria" responses monthly to inform pricing strategy and feature prioritization.
- Track "trigger" distribution over time to sharpen ICP definition.

### Lost-deal responses:
- Route to the AE and sales manager within 24h of response.
- "Primary reason = competitor + feature gap" responses should be batched and sent to the product team weekly.
- "Would consider again = Yes" responses should trigger a nurture sequence with a 6-month re-engage task.
- Track win/loss patterns quarterly; segment by company size, industry, and deal size to identify where you're structurally losing.

---

## Key Best Practices for Prospect Surveys

- **Personal sender address** dramatically increases open rates. Use the AE's name, not a company alias.
- **Subject line:** Avoid the word "survey." Use something like "Quick question about your evaluation" or "One thing I wanted to ask after our call."
- **Mobile-optimize:** Prospects often read email on phones. Keep questions vertical and tap-friendly. Avoid matrix/grid question types.
- **8 questions maximum.** They owe you nothing. Every question beyond what's essential is costing you responses.
- **Lost-deal surveys typically get 15-25% response rates in B2B.** Do not expect higher, and do not send reminders more than once.
- **Never use lost-deal responses to re-pitch.** If a prospect takes the time to give honest feedback and gets a sales response in return, you will destroy trust and tank all future response rates from that account and their network.
- **Randomize options** on any question where order could bias the answer (alternatives, decision criteria, primary reason). Always anchor "None" or "Other" options to the bottom.
- **Don't ask leading questions.** "What did you love about the demo?" is not a valid Q6. Keep framing neutral.
