# Survey Question Bank

Standardized response options, scale definitions, and reusable question patterns used across surveys in this plugin. Use these when building new surveys to maintain consistent `option_value` slugs and enable cross-survey analysis.

---

## Standard Scale Definitions

### NPS (Net Promoter Score)
- **Scale:** 0-10 — never truncate to fewer points (reducing to 3 points creates real data distortion)
- **Stem:** "How likely are you to recommend [product] to a colleague or peer?"
- **Labels:** 0 = Not at all likely | 10 = Extremely likely
- **Routing:** 0-6 = Detractor | 7-8 = Passive | 9-10 = Promoter
- **Detractor follow-up:** "We're sorry to hear that. What's the primary thing we could do to improve?"
- **Passive follow-up:** "Thanks — what would it take to move from a [score] to a 10?"
- **Promoter follow-up:** "Glad to hear it! What's the main reason for your score?"

### CSAT (Customer Satisfaction Score)
- **Scale:** 1-5
- **Stem:** "How satisfied are you with [subject]?"
- **Labels:** 1 = Very unsatisfied | 3 = Neutral | 5 = Very satisfied
- **Benchmark:** World-class B2B SaaS = 4.5+/5 | Good = 4.2+ | Needs work = below 4.0

### CES (Customer Effort Score)
- **Scale:** 1-7
- **Stem:** "How easy was it to [accomplish task]?"
- **Labels:** 1 = Very difficult | 7 = Very easy
- **Note:** CES is a stronger churn predictor than CSAT for support and onboarding interactions
- **Benchmark:** Target 5.5+/7 | Below 4.5 = systemic friction

### Likert Agreement
- **Scale:** 1-5
- **Labels:** 1 = Strongly disagree | 2 = Disagree | 3 = Neutral | 4 = Agree | 5 = Strongly agree
- **Caution:** Acquiescence bias — people tend to agree. Prefer item-specific endpoints when possible.

### Semantic Differential
- **Scale:** 1-5 or 1-7
- Use item-specific endpoints rather than agree/disagree (e.g., "Very difficult → Very easy")
- Preferred over Likert for single-task assessments (e.g., SEQ uses 7 points)

---

## Standard Role Options

Used in: `prospect`, `post-sale`, `onboarding`, `account-health`

| option_value | option_label |
|---|---|
| `economic_buyer` | Economic buyer (approves budget) |
| `champion` | Champion / project owner (driving the initiative) |
| `technical_evaluator` | Technical evaluator |
| `end_user` | End user |
| `executive_sponsor` | Executive sponsor |
| `it_admin` | IT / Systems administrator |
| `other` | Other |

Randomize: yes | Anchored: `other`

---

## Standard Company Size Options

Used in: `prospect`; optionally in others for segmentation

| option_value | option_label |
|---|---|
| `1_10` | 1-10 employees |
| `11_50` | 11-50 employees |
| `51_200` | 51-200 employees |
| `201_500` | 201-500 employees |
| `501_1000` | 501-1,000 employees |
| `1001_plus` | 1,001+ employees |

Randomize: no (ordered by size)

---

## Standard Tenure Options

"How long have you been in this role / at this company?"

| option_value | option_label |
|---|---|
| `under_1yr` | Less than 1 year |
| `1_3yr` | 1-3 years |
| `3_5yr` | 3-5 years |
| `5_10yr` | 5-10 years |
| `10yr_plus` | 10+ years |

Randomize: no (ordered)

---

## Standard Usage Frequency Options

| option_value | option_label |
|---|---|
| `daily` | Daily |
| `several_week` | Several times a week |
| `weekly` | Weekly |
| `monthly` | Monthly or less |
| `never` | Never / not yet |

Randomize: no (ordered by frequency)

---

## Standard Decision Criteria Options

Used in: `prospect` (what factors influenced your decision)
Max selections: 3 when used as multi_select

| option_value | option_label |
|---|---|
| `feature_fit` | Feature fit — it does what we need |
| `price_value` | Price / total cost of ownership |
| `ease_implementation` | Ease of implementation |
| `integrations` | Integration with existing tools |
| `vendor_trust` | Vendor reputation / trust |
| `speed_to_value` | Speed to get value |
| `support_quality` | Support quality |
| `security_compliance` | Security / compliance requirements |
| `peer_recommendation` | Peer recommendation |
| `existing_relationship` | Existing relationship with vendor |

Randomize: yes | Anchored: none

---

## Standard Churn Reason Options

Used in: `churn-exit`

| option_value | option_label |
|---|---|
| `too_expensive` | Too expensive for the value I'm getting |
| `missing_feature` | Missing a feature I need |
| `switching_competitor` | Switching to a different solution |
| `not_using_enough` | Not using it enough to justify the cost |
| `project_paused` | Project or initiative was paused |
| `team_changes` | Team or company changes |
| `poor_support` | Poor support experience |
| `poor_onboarding` | Difficult to get set up or adopt |
| `other` | Other |

Randomize: yes | Anchored: `other`

---

## Standard Lost-Deal Reason Options

Used in: `prospect` (lost-deal mode)

| option_value | option_label |
|---|---|
| `competitor_features` | Chose a competitor — better features |
| `competitor_price` | Chose a competitor — better price |
| `competitor_relationship` | Chose a competitor — existing relationship |
| `build_inhouse` | Decided to build in-house |
| `no_budget` | No budget approved |
| `project_deprioritized` | Project was deprioritized or cancelled |
| `timing` | Timing wasn't right |
| `other` | Other |

Randomize: yes | Anchored: `other`

---

## Standard Return Likelihood Options

Used in: `churn-exit`, `prospect` (lost-deal mode)

| option_value | option_label |
|---|---|
| `yes_definitely` | Yes — if circumstances change |
| `possibly` | Possibly — if certain things change about the product |
| `unlikely` | Unlikely |

Randomize: no (ordered by likelihood)

---

## Anchored Options — Never Randomize

Always pin these to the bottom of their option list:

| option_value | Standard label |
|---|---|
| `none_of_above` | None of the above |
| `all_of_above` | All of the above |
| `other` | Other (please specify) |
| `prefer_not` | Prefer not to answer |
| `not_sure` | Not sure / Don't know |

---

## Standard Conditional Follow-Up Patterns

### Rating with conditional text
```
IF CSAT <= 2 (out of 5) OR NPS <= 6 (out of 10):
  "What's the primary reason for your score?"
  type: free_text, optional

IF CSAT = 5 (out of 5) OR NPS >= 9 (out of 10):
  "What's working especially well?"
  type: free_text, optional
```

### Resolution with root cause
```
Q: "Was your issue fully resolved?"
  Yes → proceed to CSAT
  Partially / No → show root cause multi_select
```

### Renewal intent gating
```
Q: "What's your current thinking on renewal?"
  "Planning to renew" → skip risk factors, go to expansion
  All other options → show risk factors multi_select
```

---

## Question Stem Quick Reference

| Goal | Recommended stem |
|------|-----------------|
| Satisfaction | "How satisfied are you with [X]?" |
| Ease / effort | "How easy was it to [do X]?" |
| Likelihood | "How likely are you to [do X]?" |
| Frequency | "How often do you [do X]?" |
| Quality | "How would you rate the quality of [X]?" |
| Open — barrier | "What's the biggest thing getting in the way of [X]?" |
| Open — improvement | "What's one thing we could do to improve [X]?" |
| Open — success | "In your own words, what does success look like for [X]?" |
| Open — win | "What's one specific result or win you'd highlight?" |
