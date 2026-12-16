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
| Guardrail: quality | Trial → paid, per trial started | The north star itself, read per randomized trial | 11.0% |
| Guardrail: experience | Support tickets per 100 trials | Tickets opened during the trial | 6.1 |
| Diagnostic | Activated → paid | Paid within 30 days, among activated trials | 24% (non-activated: 3%) |

Quality guardrail margin agreed with the Finance lead, who owns the revenue forecast: trial → paid must not fall by more than **1 pp**. Activated → paid is only a diagnostic: a checklist that brings in new, marginal activators changes who is in that denominator, so the rate can drop even if nobody is harmed.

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

Grade B, descriptive. The whole gain is mix: more partner referrals, which already converted well. Conversion within the other channels actually fell. The data don't support crediting the pricing page; they don't say what drove the referral growth either.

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

**Hypothesis.** We believe that a five-item onboarding checklist for new trials will raise 7-day activation, because users who don't know the first step drop out (grade C mechanism). We will know when activation rises by at least **3 pp** (the smallest effect worth shipping, set by the Head of Product: below it the extra onboarding step isn't worth maintaining, estimate) without trial → paid falling by more than 1 pp.

**Power check** (rule of thumb, 80% power, 5% two-sided):

| Metric | p | n per arm | Detectable effect |
|---|---|---|---|
| Activation, 1 month | 0.38 | 2,000 | 4.3 pp (11% relative) |
| Activation, 2 months | 0.38 | 4,000 | 3.1 pp (8% relative) |
| Trial → paid, 2 months | 0.11 | 4,000 | 2.0 pp (18% relative) |

Spreadsheet: `=SQRT(16*0.38*(1-0.38)/4000)` → 0.031.

Reading: one month can only detect +4.3 pp, above the typical winning effect (about +3 pp, grade C). Two months detects about 3.1 pp, just above the 3 pp worth shipping: a true effect of exactly 3 pp would be caught a bit less than 80% of the time (estimate). Accepted by the owner, since a third month delays the roadmap further. Trial → paid can't be the primary metric at this volume, so it is the quality guardrail.

**Guardrail power.** Proving that trial → paid doesn't fall by more than 1 pp needs about **15,700 trials per arm** (`16 × 0.11 × 0.89 / 0.01²`, zero true effect assumed): about 8 months at current volume. The guardrail **cannot be powered**. The Head of Product and the Finance lead agree before launch how this is handled: if activation wins, the rollout is a risk-acceptance decision, staged, with a kill criterion on paid conversion by cohort. It will not be reported as a validated revenue win.

**Design.** Two arms, 50/50, all trials on web and mobile web pooled, 2 months (estimate, to confirm with a calculator). A concurrent pricing-page test runs upstream, randomized independently.

**Gates.** Decision criteria agreed before launch with the analytics lead (baseline, primary metric) and the Finance lead (guardrail margin and the risk-acceptance path). Activation event verified with the same definition in both arms and both platforms. Two-day A/A run on the new assignment logic: split 50.2/49.8, no SRM. QA on physical phones. Control inventoried: it already has a "get started" banner, so the treatment replaces it with the checklist rather than adding to it. `ONB-04` registered with hypothesis and owner.

**Release rule.**
- Ship: activation significantly positive, trial → paid holds (CI above −1 pp), tickets hold (CI below +1 per 100 trials).
- Staged rollout under risk acceptance (agreed above): activation significantly positive, tickets hold, trial → paid unclear because unpowered.
- Stop: any guardrail breached, or activation significantly negative.
- Inconclusive: logged as a result.

---

## 4. Red-team review (`red-team-review`), before launch

| Lens | Strongest objection | Failure scenario | Veto |
|---|---|---|---|
| Customer | Power users find the checklist patronizing | Accountants migrating from another tool dismiss it and churn | No; add a "dismiss" option |
| Data | Activation could be gamed by trivial invoices | Checklist nudges a €0 test invoice, so activation rises and paid doesn't | **Yes**: lifted by redefining activation as an invoice ≥ €1 to a real email address |
| Engineering | — | — | No |
| Business | Gain is in activation, value is in paid | Checklist wins but paid is flat → no revenue | No; paid can't be powered, so a win means a staged rollout with a kill criterion on paid, agreed now |
| Risk & compliance | Checklist step asks for business tax ID | Data collected earlier than the privacy notice covers | No; move the tax ID step after consent |

Decisions for the owner: (1) accept the stricter activation definition (baseline re-measured under it: still 38%, because €0 invoices are rare): yes / no. (2) Accept a 2-month test, which delays the Q3 roadmap item by 4 weeks: yes / no.

The review's own assumption: it assumed the support ticket baseline is stable; nobody checked seasonality.

---

## 5. Decision brief (`decision-brief`), after the test

**Decision:** Roll out the onboarding checklist to all trials, or not.
**Owner:** Head of Product · **Reversibility:** two-way door.

**Verdict.** Roll it out in stages, as the risk acceptance agreed before launch. Key number: activation **+3.2 pp** (38.4% → 41.6%, 95% CI +1.1 to +5.3 pp, p ≈ 0.003, grade A, 2-month test, 4,020 vs 4,050 trials). The revenue effect is not proven.

| Claim | Grade | Source |
|---|---|---|
| Checklist raises activation by about 3 pp | A | ONB-04 readout |
| Support tickets hold: 5.9 vs 6.1 per 100 trials (95% CI −1.3 to +0.9, Poisson approximation) | A, holds | ONB-04 |
| Trial → paid 11.6% vs 11.1%: +0.5 pp, 95% CI −0.9 to +1.9 pp | A, inconclusive: the guardrail was not powered, as planned | ONB-04, 30-day follow-up |
| Activated → paid 23.6% vs 24.1% | Diagnostic only: the checklist changed who activates | ONB-04 |
| Extra paid accounts at full rollout: about 20 a month, range −35 to +75 | C: 4,000 × 0.5 pp (CI −0.9 to +1.9), assumes effect persists | Calculation |
| First-year revenue: about €96k, range −€169k to +€361k | C, proxy not cash: accounts × €400 × 12 monthly cohorts; revenue per account is a Finance assumption | Finance assumption |

Not used: "26 extra accounts from 3.2 pp × (23.6% − 3%)". It assumes the new activators convert like existing ones, which nobody measured.

**Options.** Staged rollout under the agreed risk acceptance (P(success): not estimable; the 3-of-11 reference class measures activation wins, not paid impact. Worth it unless paid conversion falls, which the kill criterion watches). Iterate on the checklist first (delays the activation gain 6+ weeks and doesn't resolve the paid question). Do nothing (gives up a proven activation gain; revenue effect unknown either way).

**Kill criteria.** Roll out to 50% of trials for two monthly cohorts, then 100%. Reverse if trial → paid in exposed cohorts falls more than 1 pp below the pre-launch baseline (11.0%) for two consecutive monthly cohorts, or tickets rise by more than 1 per 100 trials. A monthly cohort of 2,000–4,000 exposed trials moves by about ±1.0–1.4 pp by chance (95%, estimate), hence two cohorts, not one.

**Communication.** Pre-align with the Finance lead (owner of the guardrail and co-signer of the risk acceptance) before the leadership review.

---

## 6. Decision log entries (`decision-log`)

```markdown
### 2026-11-30 · Outcome · ONB-04 onboarding checklist won on activation
- Context: 2-month A/B, all trials, web + mobile web
- Content: activation +3.2 pp (38.4% → 41.6%, CI +1.1 to +5.3); tickets held (5.9 vs 6.1 per 100); trial → paid +0.5 pp, CI −0.9 to +1.9, inconclusive (unpowered, as planned); activated → paid 23.6% vs 24.1%, diagnostic
- Evidence: A — ONB-04 readout
- Owner: Head of Product · Tags: onboarding, activation, trial · Status: active

### 2026-11-30 · Decision · Staged rollout under pre-agreed risk acceptance
- Content: 50% of trials for two monthly cohorts, then 100%; "iterate first" rejected (delays the activation gain, doesn't answer the paid question). Not a validated revenue win.
- Kill criteria: trial → paid more than 1 pp below 11.0% for 2 consecutive cohorts, or tickets +1 per 100 trials
- Owner: Head of Product, risk co-signed by Finance lead · Status: approved

### 2026-10-02 · Pitfall · Activation could be inflated by €0 test invoices
- Content: activation redefined as an invoice ≥ €1 to a real email address before launch
- Evidence: D (found in red-team review, not observed)
- Tags: metric definition, activation

### 2026-08-14 · Learning · Quarterly conversion gain came from channel mix
- Content: +1.20 pp trial → paid = −0.83 rate + 1.87 mix + 0.16 interaction; partner referrals grew. Descriptive: no evidence that the pricing page caused it
- Evidence: B — product analytics, quarter on quarter
- Tags: attribution, channel mix
```
