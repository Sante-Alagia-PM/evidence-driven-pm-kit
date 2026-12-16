# Worked example: DemoCo onboarding checklist

> **Fictional.** DemoCo, its people and every number below are invented to show how the skills work together. Formulas and arithmetic are real.

**DemoCo** sells invoicing software to small businesses. Prospects start a 14-day free trial; some become paying accounts. About 4,000 trials start each month.

The question from the Head of Product: *"Should we add an onboarding checklist to the trial?"*

---

## 1. Metric tree (`metric-tree`)

| Layer | Metric | Definition | Current value |
|---|---|---|---|
| North star | Trial → paid | Trials converting to a paid plan within 30 days of trial start | 11.0% (product analytics, last 6 months) |
| Driver | Activation | Sends a first real invoice within 7 days of trial start | 38% (same source) |
| Reading metric | Activation | As above. Fast (7 days) and frequent | 38% |
| Guardrail: quality | Activated → paid | Paid within 30 days, among activated trials | 24% (non-activated: 3%) |
| Guardrail: experience | Support tickets per 100 trials | Tickets opened during the trial | 6.1 |

Quality guardrail threshold agreed with the Finance lead, who owns the revenue forecast: activated → paid **≥ 22%**.

Consistency check: 38% × 24% + 62% × 3% = 11.0%. The tree adds up.

### A detour: "conversion went up last quarter"
Trial → paid rose from 10.0% to 11.2% between two quarters, and the team credited the new pricing page. Decomposition by acquisition channel:

| Channel | Weight base → new | Rate base → new |
|---|---|---|
| Partner referrals | 20% → 35% | 20.0% → 20.0% |
| All other | 80% → 65% | 7.50% → 6.46% |

- Rate effect: **−0.83 pp**
- Mix effect: **+1.87 pp**
- Interaction: **+0.16 pp**
- Total: **+1.20 pp**

Grade B. The whole gain is mix: more partner referrals, which already converted well. Conversion within the other channels actually fell. The pricing page did not earn the credit.

---

## 2. Backlog entry (`opportunity-backlog`)

- **Signal:** session recordings and 9 support tickets in a month show trial users unsure what to do after sign-up (grade B for the tickets, D for "unsure").
- **Link:** activation → paid.
- **Learnability:** testable; trials are randomized at sign-up.
- **RICE:** Reach 4,000/month × Impact 1 × Confidence 50% (core claim "a checklist raises activation" is grade C, from the reference class below) / Effort 3 person-weeks ≈ **667**.

`ONB-04 Onboarding checklist: Now. RICE ≈ 667 (confidence from grade C). Unblocked by: power check.`

Reference class from DemoCo's decision log: 3 of 11 past onboarding tests won, median winning effect about +3 pp on activation.

---

## 3. Experiment plan (`experiment-design`)

**Hypothesis.** We believe that a five-item onboarding checklist for new trials will raise 7-day activation, because users who don't know the first step drop out (grade C mechanism). We will know when activation rises by at least the detectable effect without activated → paid falling below 22%.

**Power check** (rule of thumb, 80% power, 5% two-sided):

| Metric | p | n per arm | Detectable effect |
|---|---|---|---|
| Activation, 1 month | 0.38 | 2,000 | 4.3 pp (11% relative) |
| Activation, 2 months | 0.38 | 4,000 | 3.1 pp (8% relative) |
| Trial → paid, 2 months | 0.11 | 4,000 | 2.0 pp (18% relative) |

Spreadsheet: `=SQRT(16*0.38*(1-0.38)/4000)` → 0.031.

Reading: one month can only detect +4.3 pp, above the typical winning effect (about +3 pp, grade C). Two months gets close. Trial → paid can't be the primary metric at this volume, so it becomes a guardrail, read directionally.

**Design.** Two arms, 50/50, all trials on web and mobile web pooled, 2 months (estimate, to confirm with a calculator). A concurrent pricing-page test runs upstream, randomized independently.

**Gates.** Decision criteria agreed before launch with the analytics lead (baseline, primary metric) and the Finance lead (guardrail threshold). Activation event verified with the same definition in both arms and both platforms. Two-day A/A run on the new assignment logic: split 50.2/49.8, no SRM. QA on physical phones. Control inventoried: it already has a "get started" banner, so the treatment replaces it with the checklist rather than adding to it. `ONB-04` registered with hypothesis and owner.

**Release rule.** Ship if activation is significantly positive, the confidence interval of activated → paid stays above 22%, and support tickets don't rise by more than 1 per 100 trials. If a guardrail's interval crosses its threshold, ship only with a kill criterion on that metric. Inconclusive gets logged as a result.

---

## 4. Red-team review (`red-team-review`), before launch

| Lens | Strongest objection | Failure scenario | Veto |
|---|---|---|---|
| Customer | Power users find the checklist patronizing | Accountants migrating from another tool dismiss it and churn | No; add a "dismiss" option |
| Data | Activation could be gamed by trivial invoices | Checklist nudges a €0 test invoice, so activation rises and paid doesn't | **Yes**: lifted by redefining activation as an invoice ≥ €1 to a real email address |
| Engineering | — | — | No |
| Business | Gain is in activation, value is in paid | Checklist wins but paid is flat → no revenue | No; guardrail covers it |
| Risk & compliance | Checklist step asks for business tax ID | Data collected earlier than the privacy notice covers | No; move the tax ID step after consent |

Decisions for the owner: (1) accept the stricter activation definition (baseline re-measured under it: still 38%, because €0 invoices are rare): yes / no. (2) Accept a 2-month test, which delays the Q3 roadmap item by 4 weeks: yes / no.

The review's own assumption: it assumed the support ticket baseline is stable; nobody checked seasonality.

---

## 5. Decision brief (`decision-brief`), after the test

**Decision:** Roll out the onboarding checklist to all trials, or not.
**Owner:** Head of Product · **Reversibility:** two-way door.

**Verdict.** Roll it out. Key number: activation **+3.2 pp** (38.4% → 41.6%, grade A, 2-month test, 4,020 vs 4,050 trials, p ≈ 0.003).

| Claim | Grade | Source |
|---|---|---|
| Checklist raises activation by about 3 pp | A | ONB-04 readout |
| Quality probably holds: activated → paid 23.6% (95% CI 21.6–25.6%) vs 24.1%, threshold 22%. The interval crosses the threshold, so the rollout carries a kill criterion on this metric | B (guardrail, not powered for a difference) | ONB-04, 30-day follow-up |
| Trial → paid 11.6% vs 11.1% | B (directional, below the detectable effect) | ONB-04 |
| About 26 extra paid accounts per month at full rollout | C: 4,000 × 3.2 pp × (23.6% − 3%), assumes effect persists | Calculation |
| About €127k first-year revenue per year | C, proxy not cash: 26.4 × €400 × 12, revenue per account is an assumption | Finance assumption |

**Options.** Roll out (P(success) about 75%, estimate: effect is grade A, the paid impact is not). Iterate on the checklist first (delays value 6+ weeks). Do nothing (forgoes about 26 paid accounts a month, grade C).

**Kill criteria.** Reverse if activated → paid falls below 22% for two consecutive monthly cohorts, or tickets rise by more than 1 per 100 trials.

**Communication.** Pre-align with the Finance lead (owner of the guardrail) before the leadership review.

---

## 6. Decision log entries (`decision-log`)

```markdown
### 2026-11-30 · Outcome · ONB-04 onboarding checklist won on activation
- Context: 2-month A/B, all trials, web + mobile web
- Content: activation +3.2 pp (38.4% → 41.6%); activated → paid 23.6%, interval touches the 22% threshold, so rollout carries a kill criterion; paid directional +0.5 pp
- Evidence: A for activation, B for guardrails — ONB-04 readout
- Owner: Head of Product · Tags: onboarding, activation, trial · Status: active

### 2026-11-30 · Decision · Roll out checklist to 100% of trials
- Content: rolled out; "iterate first" rejected because the effect is clear and the change is reversible
- Kill criteria: activated → paid < 22% for 2 cohorts
- Status: active

### 2026-10-02 · Pitfall · Activation could be inflated by €0 test invoices
- Content: activation redefined as an invoice ≥ €1 to a real email address before launch
- Evidence: D (found in red-team review, not observed)
- Tags: metric definition, activation

### 2026-08-14 · Learning · Quarterly conversion gain was mix, not product
- Content: +1.20 pp trial → paid = −0.83 rate + 1.87 mix + 0.16 interaction; partner referrals grew
- Evidence: B — product analytics, quarter on quarter
- Tags: attribution, channel mix
```
