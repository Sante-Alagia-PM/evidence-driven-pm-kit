# Dry run: Fronda, a consumer plant-care app

> **Fictional.** Fronda, its people and every number below are invented. Results in step 6 are **simulated** to exercise the readout. Arithmetic is real.

This example runs all seven skills in sequence on a consumer subscription business, to check that the kit works outside B2B SaaS. Each step ends with **Kit check**: what the skill handled well and what it missed. The gaps found here were fixed in the skills afterwards (see the end).

## The business

**Fronda** is a freemium mobile app for houseplant care, sold in Italy and Spain.

- **Free:** plant library, watering reminders, plant diagnosis from a photo ("why are the leaves yellow?").
- **Premium:** €4.99/month or €29.99/year, with a 7-day free trial. Advanced care plans, unlimited plants, expert chat.
- **Volume:** about 30,000 installs a month; 70% complete onboarding, so about **21,000 new users a month**. About 60,000 users have reminders switched on.
- **Funnel today:** the paywall appears on day 3. 6.0% of new users start a trial; 45% of trials convert to paid, so **2.7%** of new users become paying. First-year revenue per paying user ≈ €30 (estimate, grade C).

**The CEO's question:** *"Diagnosis is our most-used feature. Should we put it behind Premium?"*

---

## Step 1. `metric-tree`

| Layer | Metric | Definition | Current value |
|---|---|---|---|
| North star | Paid conversion | New users who become paying within 14 days of completing onboarding, by start-week cohort | 2.7% |
| Driver | Trial start | New users who start a trial within 14 days | 6.0% |
| Driver | Trial → paid | Trials that convert at day 7 | 45% |
| Reading metric | Paid conversion (14 days) | As north star; fast enough at this volume | 2.7% |
| Guardrail: engagement | D30 retention of free users | Free users active on day 30, by cohort | 28% |
| Guardrail: experience | App store rating, 30-day rolling | Average of new ratings | 4.6 |

Value model: revenue per outcome, €30 first-year revenue per paying user (grade C, proxy, not cash).

**Diagnosing a change.** Trial start rose from 5.2% to 6.0% between October and November. The team credited a new paywall headline. Decomposition by platform:

| Platform | Weight Oct → Nov | Rate Oct → Nov |
|---|---|---|
| iOS | 40% → 50% | 8.0% → 8.4% |
| Android | 60% → 50% | 3.3% → 3.6% |

Rate effect **+0.34 pp**, mix effect **+0.47 pp**, interaction **+0.01 pp**, total **+0.82 pp** (grade B). More than half the gain came from a shift toward iOS (a seasonal iOS campaign), not from the headline. The headline may still have helped (+0.34 pp rate effect), but not by the amount claimed.

**Kit check.** Rate/mix worked first time. **Gap:** the skill didn't say how to handle delayed metrics in time series: a "14-day paid conversion" for last week's users isn't complete yet. → Fix 1.

---

## Step 2. `opportunity-backlog`

Five ideas, all scored against the north star (paid conversion), with Reach in users affected per month:

| Item | Signal (grade) | R | I | C | E | RICE |
|---|---|---|---|---|---|---|
| Smart seasonal watering reminders | Users with reminders on retain and convert better (B, correlational) | 60,000 | 0.5 | 80% | 2 | **12,000** |
| Metered diagnosis (1 free, then Premium) | CEO request; diagnosis is the most-used feature (B for usage, D for willingness to pay) | 21,000 | 2 | 50% | 3 | **7,000** |
| In-app community | Feature requests in reviews (B, small sample) | 21,000 | 1 | 20% | 6 | 700 |
| Annual-plan discount at day 7 | Competitor does it (D) | 600 trials | 1 | 50% | 1 | 300 |
| AR plant placement | Team idea (D) | 21,000 | 0.5 | 20% | 8 | 263 |

Decisions: **reminders → Now**, and no test is needed (cheap, reversible: ship with monitoring and kill criteria). **Metered diagnosis → Now**, through `evidence-plan`, because it's the CEO's question and carries the most uncertainty. The other three are parked, each with an unpark condition.

**Kit check.** The backlog pushed back on the CEO's priority with numbers, which is the point. **Gap:** the first scoring pass mixed Reach units (active users vs new users) and Impact on different metrics (retention vs conversion), which inflated reminders to 24,000. The skill didn't require one unit and one target metric across the backlog. → Fix 2.

---

## Step 3. `evidence-plan`

- **Outcome:** paid conversion. **Opportunity:** users with a sick plant want to save it, fast. **Solution:** first diagnosis free, then Premium.

| # | Assumption | Risk | Importance | Grade |
|---|---|---|---|---|
| 1 | A sick-plant moment makes users start a trial | Value | High | D |
| 2 | Locking diagnosis doesn't hurt free-user retention more than the conversion gain is worth | Viability | High | D |
| 3 | Users understand what Premium includes at the paywall | Usability | Medium | D |
| 4 | Paywalling a feature that is free today is allowed by store and consumer rules in IT and ES | Viability | High | D |

| # | Method | Why this one |
|---|---|---|
| 4 | Policy check with legal: store subscription guidelines, EU consumer rules on changing a free feature | Cheapest, and a "no" stops everything |
| 3 | Usability test of the new paywall, 5 users | Cheap; finds comprehension problems before launch |
| 1 + 2 | A/B test | 21,000 new users a month is enough volume, the effect on retention can only be seen causally, and the decision is costly to reverse publicly |

Pre-set bar: support if paid conversion rises and retention stays within the guardrail; refute if paid conversion doesn't rise; unclear otherwise.

Results before the test: legal check passed, provided existing users keep free diagnosis for 90 days. Usability: 4 of 5 understood the paywall; one thought the trial wasn't free, so the copy was fixed.

**Kit check.** Here the skill correctly routed to an A/B test (DemoCo's sunset example routed away from one). **Gap:** nothing told the PM to check legal and platform rules for price or paywall changes. The assumption only appeared because the risk table prompts "viability". → Fix 3.

---

## Step 4. `experiment-design`

**Hypothesis.** We believe that metering diagnosis (one free, then Premium) for new users will raise 14-day paid conversion, because the sick-plant moment is when value is most obvious (grade D mechanism: exploratory). Control already shows a paywall on day 3; the treatment adds a second paywall at the second diagnosis.

**Power check** (rule of thumb):

| Metric | p | n per arm | Detectable effect |
|---|---|---|---|
| Trial start, 1 month | 6.0% | 10,500 | 0.93 pp (15% relative) |
| Trial start, 2 months | 6.0% | 21,000 | 0.66 pp (11% relative) |
| Paid conversion, 2 months | 2.7% | 21,000 | 0.45 pp (17% relative) |
| D30 retention, 2 months | 28% | 21,000 | 1.24 pp |

Primary metric: **paid conversion**, not trial start (see the red-team veto). Guardrail: D30 retention, threshold **−2 pp**, detectable at this sample. No internal reference class exists for the expected effect; the team's estimate is +0.4 to +0.8 pp (grade C).

**Design.** Two arms, 50/50, new users only. Randomized **per user account** at onboarding completion, so the meter holds across devices. Enrollment 8 weeks; paid conversion needs 14 more days and D30 retention 30 more days, so **readout at week 13**, not week 8.

**Gates.** Criteria agreed with the Head of Growth and the CFO before launch. Events checked in both arms on iOS and Android. A/A on the assignment service for 3 days: 50.1/49.9, no SRM. QA on physical phones. Registered as `FR-PAY-02`.

**Kit check.** **Gap 1:** the skill never asked for the randomization unit, and per-device assignment would have broken the meter for multi-device users. → Fix 4. **Gap 2:** nothing about waiting for delayed outcomes after enrollment closes; a week-8 readout would have counted users who hadn't finished their trial. → Fix 5.

---

## Step 5. `red-team-review`

| Lens | Strongest objection | Failure scenario | Veto |
|---|---|---|---|
| Customer | Locking help at a moment of distress feels exploitative | 1-star reviews: "paywall while my plant dies" → rating falls under 4.3 → installs drop | No; condition: basic care tips stay free on the locked screen |
| Data | The original draft used trial start as primary | Variant floods trials with low-intent users: trial start +2 pp, paid flat → false win | **Yes**: lifted by making paid conversion the primary |
| Engineering | Metering must work offline | Offline diagnosis isn't counted → unlimited free use offline | No; count on sync |
| Business | Annual-plan share could fall if trials come from urgency | More monthly plans, which churn faster → first-year revenue per user below €30 | No; add plan mix as a diagnostic |
| Risk & compliance | Existing users lose a free feature | Complaints about changing a feature without notice | No; 90-day grandfathering (already agreed) |

Decisions for the owner: (1) paid conversion as primary, which lengthens the readout to week 13: yes / no. (2) Keep basic care tips free on the locked screen: yes / no.

**Kit check.** Worked as intended; the data lens caught a real design error.

---

## Step 6. `decision-brief` (simulated results)

| Metric | Control | Metered | Difference |
|---|---|---|---|
| Trial start | 6.0% | 7.9% | +1.9 pp |
| Trial → paid | 45% | 41% | −4 pp |
| **Paid conversion** | 2.70% | 3.24% | **+0.54 pp** (95% CI +0.21 to +0.86; p ≈ 0.001) |
| D30 retention (free) | 28.0% | 26.9% | −1.1 pp (95% CI −1.95 to −0.25) |
| Store rating | 4.6 | 4.6 | flat |

**Verdict.** Ship metered diagnosis to new users, with a retention kill criterion. Key number: paid conversion **+0.54 pp** (grade A, `FR-PAY-02`, 21,000 users per arm).

| Claim | Grade | Source |
|---|---|---|
| Metering raises paid conversion by about 0.5 pp | A | FR-PAY-02 |
| Trials are lower intent (trial → paid −4 pp), but net paid rises | A | FR-PAY-02 |
| Retention falls about 1 pp; the interval's lower end (−1.95) sits just inside the −2 pp threshold | A | FR-PAY-02 |
| About 113 extra paying users a month, about €3.4k first-year revenue per monthly cohort | C, proxy: 21,000 × 0.54 pp × €30 | Calculation |
| Value of the 231 fewer retained free users a month | Unknown | Open question |

**Options.** Ship to new users (P(success) about 70%, estimate: no internal reference class; the conversion effect is grade A, the long-term retention cost isn't known). Ship with two free diagnoses (untested, lower retention risk). Do nothing.

**Kill criteria.** Reverse if D30 retention of free users falls more than 2 pp below the pre-launch cohort for two consecutive months, or the store rating drops under 4.4.

**Kit check.** **Gap 1:** the release rule compared the guardrail's point estimate (−1.1 pp) to the threshold, but the interval nearly crosses it. The skill should judge guardrails on the interval. → Fix 6. **Gap 2:** with no reference class, the skill had no fallback for estimating P(success). → Fix 7.

---

## Step 7. `decision-log`

```markdown
### 2027-03-29 · Outcome · FR-PAY-02 metered diagnosis raised paid conversion
- Content: paid +0.54 pp (2.70% → 3.24%); trial start +1.9 pp but trial → paid −4 pp; D30 retention −1.1 pp
- Evidence: A — FR-PAY-02, 21,000 users per arm, week-13 readout
- Tags: paywall, diagnosis, monetization · Status: active

### 2027-03-29 · Decision · Ship metered diagnosis to new users
- Content: "two free diagnoses" rejected for now (untested); existing users grandfathered 90 days
- Kill criteria: retention −2 pp for 2 cohorts, or rating < 4.4
- Owner: Head of Growth · Status: active

### 2027-01-12 · Pitfall · Trial start would have declared a false win
- Content: urgency-driven trials convert worse; always read paywall tests on paid conversion
- Evidence: A (FR-PAY-02 showed trial → paid −4 pp)
- Tags: metric choice, paywall

### 2027-03-29 · Open question · What is a retained free user worth?
- Content: 231 fewer retained free users a month; their later conversion and referral value is unmeasured
- Owner: data lead
```

**Kit check.** Worked as intended.

---

## Gaps found and fixes applied

| # | Skill | Gap | Fix |
|---|---|---|---|
| 1 | metric-tree | No rule for delayed metrics in time series | Report delayed metrics by start cohort and exclude cohorts whose window hasn't closed |
| 2 | opportunity-backlog | Reach and Impact not comparable across items | One Reach unit and period, and Impact scored against the same outcome, for the whole backlog |
| 3 | evidence-plan | No prompt for legal and platform rules on price or paywall changes | Rule added to method choice |
| 4 | experiment-design | Randomization unit never chosen | New design step: choose the unit and analyse on the same unit |
| 5 | experiment-design | No wait for delayed outcomes after enrollment | Readout date = end of enrollment + longest metric window |
| 6 | experiment-design | Guardrails judged on point estimates | Guardrail holds only if the confidence interval stays inside the threshold |
| 7 | decision-brief | No fallback when there is no reference class | Use a public base rate or give a wide range, and say so |
