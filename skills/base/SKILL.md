---
name: base
description: Use when designing, building, or improving in-app surveys for a SaaS product. Covers question design, bias avoidance, option randomization, scale design, trigger timing, guard logic, source tracking, incentives, skip logic, statistical significance, data schema, versioning, and UI patterns.
---

# SaaS Survey Design - Best Practices

## Goal First

Before writing a single question, define the decision the survey will inform. "Understand why users churn in the first 30 days" is a goal. "Collect feedback" is not. Unfocused goals produce surveys that can't be acted on.

---

## Question Design

### Count and completion benchmarks
- **Sweet spot: 5-10 questions.** Under 5 feels trivial. Over 10 drops completion significantly.
- SurveyMonkey data (100k surveys): Q1 takes ~75s; Q2-10 take ~30s each (~5 min total); abandonment rises sharply after 7-8 min.
- Open-text questions: cap at 3 max — completion drops noticeably beyond that.
- Microsurveys (1-3 questions) get the highest completion rates; reserve depth for motivated cohorts.
- **Time estimates upfront** ("This takes about 2 minutes") improve completion more reliably than a dynamic progress bar.

### Question ordering
1. Easy/engaging questions first — build momentum, reduce early drop-off.
2. Role / segment (who are you?) — early, so you can cross-tab everything else.
3. Behavior / context (what do you do today?)
4. Value / attitude (what matters to you?)
5. Demographics / personal details — always last. They feel intrusive upfront; users are more willing to share after investing.
6. Open-ended free-text — always last. Users who've committed via a rating are more likely to elaborate.
7. Put your highest-priority questions early — if someone drops out, you've captured the most important data.

**Funnel structure:** Start broad (overall satisfaction) → narrow (what specifically?) → open (anything else?). Mirrors natural thinking.

### Question types

| Type | UX behavior | When to use |
|------|-------------|-------------|
| `single_select` | Radio cards; auto-advance after 300ms on selection | One clear answer |
| `multi_select` | Checkbox cards; explicit Next; cap with `max_selections` | "Pick up to N" |
| `rating_scale` | 5- or 7-point labeled scale | Satisfaction, effort, likelihood |
| `nps` | 0-10 scale; never truncate | Loyalty tracking |
| `free_text` | Textarea; always optional; Next always enabled | Open-ended, qualitative |

### Auto-captured fields (never ask the user)
Always fetch server-side at submission time — never trust these from the client:
- `user_id` — from authenticated session
- `plan_type` — from subscriptions table
- `account_age_days` — from user created_at
- `usage_count` — from relevant activity table
- `responded_at` — server timestamp, not client clock
- `source` — from trigger site (see Source Tracking)

---

## Option Randomization

**Problem:** Online/visual surveys create a **primacy effect** — respondents favor the first option they see. Randomization eliminates this order bias.

### When to randomize
- All opinion-based, preference, or attitude questions (no inherent order)
- Multi-select benefit or feature lists
- Competitive comparison questions

### When NOT to randomize
- Ordered scales (Never / Rarely / Sometimes / Often / Always)
- Logical sequences (age brackets, date ranges, price tiers)
- Questions where order conveys meaning

### Anchored options — always exclude from randomization
These must always appear at the bottom, in a fixed position:
- "None of the above"
- "All of the above"
- "Other (please specify)"
- "Prefer not to answer"

### Implementation
Randomization belongs in the frontend at render time, not in the database. The DB stores `display_order` as the canonical order; the frontend shuffles on render for questions with `randomize_options = true`.

```sql
-- Add to survey_questions:
randomize_options boolean DEFAULT false
```

```js
function getOptions(question) {
  const anchored = options.filter(o => ANCHORED_VALUES.includes(o.option_value));
  const randomizable = options.filter(o => !ANCHORED_VALUES.includes(o.option_value));
  if (question.randomize_options) shuffle(randomizable);
  return [...randomizable, ...anchored];
}

const ANCHORED_VALUES = ['none_of_above', 'all_of_above', 'other', 'prefer_not'];
```

If you need to analyze order effects later, store the rendered option order in the response JSONB alongside the answer.

---

## Wording and Bias

### Common question errors

| Error | Example | Fix |
|-------|---------|-----|
| **Double-barreled** | "Rate our product and support" | Split into two questions |
| **Leading** | "Given how easy our new feature is, how satisfied are you?" | Neutral stem: "How satisfied are you with this feature?" |
| **Loaded/presupposition** | "When did you stop finding this useful?" | "Do you still find this useful?" |
| **Absolute language** | "Do you always use this feature?" | "How often do you use this feature?" |
| **Jargon** | "How is our P99 latency impacting your workflows?" | Plain language; 8th-grade reading level |

### Acquiescence bias
"Agree/disagree" formats create a mild tendency to agree (social norm). Mitigation:
- Use item-specific endpoints ("How easy was this task?" with Very Difficult → Very Easy) instead of agree/disagree framing.
- Alternate positive and negative statements in scale batteries (as the SUS questionnaire does).

### Social desirability bias
When respondents feel their answers reflect on them, they skew favorable. Always state anonymity clearly. Never collect names or identifiers alongside sensitive questions.

---

## Scale Design

| Scale | Points | Use for |
|-------|--------|---------|
| Likert | 5 or 7 | Agreement/attitude batteries |
| Semantic differential | 5 or 7 | Single-task ratings (SEQ uses 7) |
| NPS | 0-10 (11 points) | Loyalty; **never truncate** — reducing to 3 points creates real data distortion |
| CSAT | 1-5 or 1-10 | Post-interaction satisfaction |
| CES | 1-7 | Post-task effort (lower = easier) |

**Grids/matrices:** Compact but risky — dramatically increase "straight-lining" (same column for every row). Limit to 5 rows × 5 columns max. Avoid entirely on mobile.

**Sliders:** Marginally more sensitive but slower to complete and increase non-response. Avoid on mobile.

**Stars and emoji faces:** Produce nearly identical data to numeric scales. Fine for engagement/novelty on short consumer surveys; avoid mixing formats within the same study.

---

## Mobile Design

21%+ of survey responses come from mobile (higher on weekends and commute hours).

**Use on mobile:**
- Single-select and multi-select (large vertically-stacked tap targets)
- Simple rating scales (large tappable buttons)
- Binary Yes/No for microsurveys

**Avoid on mobile:**
- Matrix/grid questions (require horizontal scrolling; major completion killer)
- Multiple open-text questions (limit to 1 max)
- Sliders (poor motor precision on touch)

**Layout rules:**
- Minimum touch target: 44×44px; options spaced at least 8px apart
- Minimum font size: 16px for question text
- Use **paging, not long scroll** — one question per "page" with a Next button reduces data loss on disconnect
- Eliminate horizontal scrolling entirely
- Abandon rate starts at 9 min on mobile vs 12 min on desktop — shorten mobile surveys by 25-30%

---

## Trigger Points and Timing

**Core rule:** Trigger after a completed action, never mid-task. Add a 5-15s delay to let users experience the success state first.

| Goal | Survey type | Trigger event | Delay | Cooldown |
|------|-------------|---------------|-------|----------|
| Onboarding quality | CES / CSAT | Onboarding checklist completed | 5-15s | 14-30 days |
| Feature satisfaction | 1-question CSAT | 1st or 3rd use of specific feature | 5-10s | 30-90 days |
| Bug / friction | CES | Rage-click, repeated error, failed action | 0-5s after recovery | 14-30 days |
| Loyalty tracking | NPS | After 2-3 active weeks (engaged users only) | 5s | 90-180 days |
| Support experience | CSAT | Ticket or chat closed | 0-10s | 30-90 days |
| Churn prevention | Exit | Entered cancellation flow | Inline in flow | N/A |
| Inactivity risk | Pulse | 14-30 days since last key action | On return | 30-60 days |
| Pricing friction | Short CSAT | Hit paywall 2+ times without converting | On exit | 30-60 days |
| Post-purchase | Custom | Stripe/payment success | Inline on thank-you page | N/A |

**Cooldown architecture:** Two layers — (1) global cooldown (no more than 1 survey per user per 14 days) plus (2) per-survey-type caps. Never show two surveys in the same session.

**Segmentation:** Only show a survey to users who actually experienced the relevant event. Narrow segments produce actionable data; broad segments produce noise.

**Sampling:** You don't need 100% of eligible users. Randomly sampling 20-30% reduces survey fatigue across your base while still producing statistically meaningful results at typical SaaS volumes.

---

## Guard Logic

Show the survey only when all conditions pass:

```
1. User is authenticated
2. survey_completed_at IS NULL
3. survey_dismissed_at IS NULL  OR  now() > dismissed_at + 30 days
4. Global cooldown: last_survey_shown_at IS NULL  OR  now() > last_survey_shown_at + 14 days
```

Store `survey_completed_at`, `survey_dismissed_at`, and `last_survey_shown_at` in a `survey_user_state` table (one row per user).

**Idempotency:** The submit RPC returns the existing response ID if already submitted — never error on double-submit.

---

## Incentive Design

Research hierarchy (PLoS ONE meta-analysis, 46 RCTs, N=109k):
- **Direct credits / account value:** Most effective (+25% response rate) — closest to cash
- **Vouchers / gift cards:** +19%
- **Lotteries / sweepstakes:** +12% — least effective despite being the most common SaaS incentive
- **Pre-paying** (give the credit before completion) outperforms post-completion rewards

**When to use incentives:** Longer surveys (5+ questions) where intrinsic motivation is insufficient.

**When to skip:** 1-3 question microsurveys — friction is already low enough.

**What backfires:**
- Incentives too large → attract reward-seekers who rush and give random answers
- Tying incentive to a positive rating → obvious bias corruption
- Incentivizing NPS or CSAT → purchases sentiment instead of measuring it

**Non-monetary alternative:** A genuine "thank you" message that states what will be done with the feedback improves goodwill with zero data-quality risk.

---

## Skip Logic and Conditional Branching

- Always follow a quantitative rating with a **conditional open-text question** — show it only for low scorers (or high scorers for referral asks).
- NPS routing: 0-4 → customer recovery / support; 5-8 → share resources, ask what's missing; 9-10 → referral or review ask.
- Keep branching shallow: 2-3 levels max. Deep trees are hard to QA and make progress bars unreliable.
- Route based on **attributes** (plan type, feature usage, account age) not just prior answers.
- Test every branch path before launch — broken skip logic can trap users in loops.

---

## Progress Indication

- Show a progress bar for **linear surveys** of 3+ questions — reduces anxiety, improves completion.
- **Avoid progress bars** in highly-branched surveys — bars that jump non-linearly hurt completion.
- For branched surveys, use text milestones instead: "Almost done — one more section."
- **Stating estimated time upfront** ("This takes about 2 minutes") improves completion more reliably than a dynamic bar.
- No progress indicator needed for microsurveys (1-2 questions).

---

## Statistical Significance

### Plan sample size before launching

Use the standard formula for proportion-based surveys:

```
n = (Z² × p × (1 - p)) / E²

Where:
  Z = 1.96  (95% confidence level)
  p = 0.5   (worst-case variance; use if unknown)
  E = margin of error (e.g., 0.05 for ±5%)

Example: n = (1.96² × 0.5 × 0.5) / 0.05² = 384 responses needed
```

**Quick reference:**

| Margin of error | Min responses needed (95% CI) |
|-----------------|-------------------------------|
| ±10% | 97 |
| ±5% | 385 |
| ±3% | 1,068 |
| ±1% | 9,604 |

For comparing two segments (e.g., free vs. paid), you need sufficient n in **each** segment, not just total.

### Choosing the right test

| Question | Data type | Test |
|----------|-----------|------|
| Is response distribution different between two groups? | Categorical (single/multi-select) | Chi-square test |
| Are two groups' mean ratings different? | Continuous (Likert, NPS score) | Independent t-test |
| Did ratings change after a product update? | Continuous, same users | Paired t-test |
| Comparing 3+ groups on a rating | Continuous | ANOVA |
| Small sample (n < 30) categorical | Categorical | Fisher's exact test |

**Chi-square rule of thumb:** All expected cell counts must be ≥ 5. If not, collapse categories or use Fisher's exact test.

### Statistical vs. practical significance

A p-value < 0.05 means the result is unlikely due to chance — it does NOT mean the difference matters. At large n, trivially small differences become "significant."

Always report **effect size** alongside p-value:

| Test | Effect size metric | Small / Medium / Large |
|------|-------------------|------------------------|
| Chi-square | Cramer's V | 0.1 / 0.3 / 0.5 |
| T-test | Cohen's d | 0.2 / 0.5 / 0.8 |
| Correlation | Pearson's r | 0.1 / 0.3 / 0.5 |

**Decision rule:** Act on findings that are both statistically significant (p < 0.05) AND practically meaningful (medium+ effect size).

### Comparing survey results over time (A/B or version comparison)

- When testing question wording changes, split respondents randomly between versions.
- Run both versions simultaneously — seasonal and cohort effects corrupt sequential comparisons.
- Don't stop early when you first see p < 0.05 (peeking problem). Determine sample size in advance and collect it fully.
- For NPS: a 5-point change is generally considered meaningful; a 1-2 point change is within noise at typical SaaS volumes.

### Common statistical mistakes

| Mistake | Fix |
|---------|-----|
| Reporting percentages from n < 50 | State n prominently; don't over-interpret |
| Comparing segments with unequal n | Use proportions, not counts |
| Stopping data collection at p = 0.04 | Collect the pre-planned sample size |
| Ignoring effect size | Always report Cramer's V or Cohen's d |
| Running many comparisons without correction | Apply Bonferroni correction (divide α by number of tests) |

---

## Source Tracking

Tag every response with its trigger channel. Store as a `source` text column (nullable) on `survey_responses`.

```
post-download        triggered after product action
post-purchase        triggered on thank-you page
account-page         user clicked button manually
onboarding-email     link in welcome email
gift-credits-email   link in engagement email
NULL                 no source (pre-tracking responses, direct URL)
```

**Email links:** `/?survey=true&source=onboarding-email` — frontend reads `?source=` and passes it to the submit RPC. New channels require no code change — just use a new string in the link.

**New trigger pattern (React):**
```js
const [surveyOpen, setSurveyOpen] = useState(false);
const [surveySource, setSurveySource] = useState(null);

setSurveySource('post-download');
setSurveyOpen(true);

await submitSurvey(answers, surveySource);
```

---

## Database Schema

```sql
surveys (id, version text, name text, is_active boolean, created_at)

survey_questions (
  id, survey_id FK,
  question_key text,         -- stable slug: q_role (NEVER changes)
  question_text text,        -- display string (CAN change on version bump)
  question_type text,        -- single_select | multi_select | rating_scale | nps | free_text
  display_order int,
  is_required boolean,
  max_selections int,        -- nullable; only for multi_select
  randomize_options boolean  -- default false
)

survey_question_options (
  id, question_id FK,
  option_value text,         -- stable slug: agent (NEVER changes)
  option_label text,         -- display string (CAN change on version bump)
  display_order int,
  is_anchored boolean        -- default false; anchored options skip randomization
)

survey_responses (
  id, survey_id FK, user_id FK,
  answers jsonb,             -- { "q_role": "agent", "q_nps": 8 }
  plan_type text,            -- auto-captured server-side
  usage_count int,           -- auto-captured server-side
  source text,               -- from trigger site
  responded_at timestamptz   -- server default now()
)

survey_user_state (
  user_id FK UNIQUE,
  survey_completed_at timestamptz,
  survey_dismissed_at timestamptz,
  last_survey_shown_at timestamptz  -- for global cooldown
)
```

**RLS:** Authenticated users read definitions, read/write own response and state. Service role / admin read all responses.

---

## Versioning

| Change | Bump |
|--------|------|
| Wording or label changed | Patch: 1.0 → 1.1 |
| Question added or removed | Minor: 1.1 → 1.2 |
| Survey completely restructured | Major: 1.0 → 2.0 |

- Never modify existing rows — always insert new rows.
- `question_key` and `option_value` slugs are **permanent** across versions — they enable cross-version analysis.
- On bump: insert new `surveys` row, clone questions/options with edits, set new version active.

---

## UI Patterns

### Modal (floating)
Best for post-action and email-link triggers.

```
Backdrop:  bg-black/40 backdrop-blur-sm
Card:      max-w-lg, rounded-2xl, shadow-2xl, glassmorphism or solid white
Progress:  4px bar, brand color, animates width; only for linear surveys
Counter:   "3 of 10" small muted text below bar
Close (X): always visible top-right
```

**Option cards:**
- Default: `bg-white border border-gray-200 rounded-xl p-4 hover:border-brand-300`
- Selected: `bg-brand-50 border-2 border-brand-500 rounded-xl p-4`

**Navigation:** Back (ghost, left) | Next (primary, right; disabled when required unanswered) | Skip (small gray centered; optional questions only)

**Single-select:** Auto-advance after 300ms — gives visual confirmation before moving.

**Completion screen:** Large checkmark, "Thanks for your feedback!", one line of copy about impact, CTA back to app.

### Inline (embedded in page)
Best for post-purchase thank-you pages.
- Render in a contained card section (not fixed-position).
- Incentive banner above if offering credits: "Answer 5 questions, earn 3 credits."
- On completion, swap section to a completion card; rest of page remains visible.
- Primary CTA (back to app) is always visible below.

---

## Closing the Feedback Loop

- Acknowledge feedback immediately ("Thanks — we read every response").
- For low NPS/CSAT scores: follow up personally via customer success within 24-48 hours.
- Users who receive a personal response after negative feedback show significantly higher retention than those who don't.
- Publish aggregate findings to the team — surveys that don't change anything train users to stop responding.

---

## Querying Responses

```sql
-- Completion by source
SELECT source, count(*) FROM survey_responses GROUP BY source ORDER BY count DESC;

-- Single-select breakdown
SELECT answers->>'q_role' AS role, count(*)
FROM survey_responses GROUP BY role ORDER BY count DESC;

-- Multi-select breakdown
SELECT jsonb_array_elements_text(answers->'q_top_benefit') AS benefit, count(*)
FROM survey_responses GROUP BY benefit ORDER BY count DESC;

-- Cross-version analysis (stable slugs)
SELECT s.version, r.answers->>'q_role' AS role, count(*)
FROM survey_responses r JOIN surveys s ON s.id = r.survey_id
GROUP BY s.version, role;

-- Segment cut: plan × role
SELECT plan_type, answers->>'q_role' AS role, count(*)
FROM survey_responses GROUP BY plan_type, role;

-- NPS score distribution
SELECT (answers->>'q_nps')::int AS score, count(*)
FROM survey_responses GROUP BY score ORDER BY score;

-- NPS calculation
WITH scores AS (
  SELECT (answers->>'q_nps')::int AS score FROM survey_responses
)
SELECT
  round(100.0 * count(*) filter (where score >= 9) / count(*), 1) -
  round(100.0 * count(*) filter (where score <= 6) / count(*), 1) AS nps
FROM scores;
```

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| No goal defined before writing questions | Start with the decision, not the questions |
| Asking too many questions | Cap at 10; cut anything that doesn't change a decision |
| Blocking on free-text | Always make open-ended optional |
| Demographics first | Put personal questions last |
| Showing to users before activation | Wait for first "aha moment" |
| Not randomizing opinion options | Add `randomize_options = true`; anchor "None/Other" |
| Forgetting to anchor special options | "None of the above" must always be pinned to bottom |
| Trusting plan_type from client | Fetch server-side in SECURITY DEFINER RPC |
| Changing question_key or option_value | Never — create a new version instead |
| No 30-day dismiss cooldown | Enforce on `survey_dismissed_at` |
| No global session cooldown | Never show two surveys in the same session |
| No source tracking | Tag every trigger from day one — can't backfill |
| Reporting percentages at n < 50 | State n prominently; don't over-interpret |
| Acting on p < 0.05 without checking effect size | Always report Cramer's V or Cohen's d |
| Stopping data collection early when results look good | Collect the pre-planned sample size |
| No feedback loop after negative scores | Follow up within 24-48h via CS |
| Sampling 100% of eligible users | Sample 20-30% to reduce fatigue |
