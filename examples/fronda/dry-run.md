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
| Guardrail: engagement | D30 active users per new user | New users (free or paying) active on day 30, by cohort | 29% |
| Diagnostic | D30 retention of free users | Free users active on day 30, by cohort | 28% |
| Guardrail: experience | App store rating, 30-day rolling | Average of new ratings | 4.6 |

Value model: revenue per outcome, €30 first-year revenue per paying user (grade C, proxy, not cash).

**Diagnosing a change.** Trial start rose from 5.2% to 6.0% between October and November. The team credited a new paywall headline. Decomposition by platform:

| Platform | Weight Oct → Nov | Rate Oct → Nov |
|---|---|---|
| iOS | 40% → 50% | 8.0% → 8.4% |
| Android | 60% → 50% | 3.3% → 3.6% |

Rate effect **+0.34 pp**, mix effect **+0.47 pp**, interaction **+0.01 pp**, total **+0.82 pp** (grade B). More than half the gain is mix: the share of iOS users grew, during a seasonal iOS campaign. The rate effect (+0.34 pp) is the most the headline could have contributed; the decomposition can't say whether it did.

**Kit check.** Rate/mix worked first time. **Gap:** the skill didn't say how to handle delayed metrics in time series: a "14-day paid conversion" for last week's users isn't complete yet. → Fix 1.

---

## Step 2. `opportunity-backlog`

Five ideas, all scored against the north star (paid conversion). Reach is **new users exposed per month**, the same flow for every item; Confidence follows the grade of the core claim (this solution raises paid conversion).

| Item | Signal (grade) | R | I | C | E | RICE |
|---|---|---|---|---|---|---|
| Metered diagnosis (1 free, then Premium) | CEO request; diagnosis is the most-used feature (B for usage, D for willingness to pay) | 21,000 | 2 | 20% | 3 | **2,800** |
| In-app community | Feature requests in reviews (B, small sample; D that it converts) | 21,000 | 1 | 20% | 6 | 700 |
| Smart seasonal watering reminders | Users with reminders on retain and convert better (B, correlational; D that the new reminders cause it) | 8,400 | 0.5 | 20% | 2 | 420 |
| AR plant placement | Team idea (D) | 21,000 | 0.5 | 20% | 8 | 263 |
| Annual-plan discount at day 7 | Competitor does it (D) | 1,260 | 1 | 20% | 1 | 252 |

Reach for reminders: new users who switch reminders on in their first 14 days, about 40% of 21,000 (estimate). Annual discount: new users who start a trial, 6.0% of 21,000.

Decisions: **metered diagnosis → Now**, through `evidence-plan`, because it ranks first and carries the most uncertainty (its confidence is grade D). **Reminders → ship anyway**, not because of the score: they're cheap and reversible, so they go out with monitoring and kill criteria instead of a test. The other three are parked, each with an unpark condition.

**Kit check.** **Gap:** the first scoring pass mixed Reach units (60,000 users with reminders already on, a stock, against 21,000 new users a month, a flow, and 600 trials) and scored reminders on retention instead of conversion. That put reminders first at 12,000 and the CEO's idea second. With one unit and one target metric the order flips. The skill didn't require it. → Fix 2. A later external review found that an earlier version of this example still mixed the units after claiming the fix; the table above is the corrected one.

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

Primary metric: **paid conversion**, not trial start (see the red-team veto). Smallest effect worth shipping: +0.5 pp (below it, the revenue doesn't cover the retention risk; CFO estimate). The detectable 0.45 pp is just below it, so the test can see the effect that matters. No internal reference class exists for the expected effect; the team's estimate is +0.4 to +0.8 pp (grade C).

**Guardrail power.** D30 active users per new user, non-inferiority margin **−2 pp**:

| Assumed true effect | n per arm needed | Power at 21,000 per arm |
|---|---|---|
| 0 (no harm) | about 8,200 (`16 × 0.29 × 0.71 / 0.02²`) | about 99% |
| −1 pp (half the margin) | about 33,000 | about 62% |

Powered if metering does no harm; weak if it does real but sub-margin harm. Accepted by the CFO before launch. Free-user retention is a diagnostic only: users who convert leave the "free" denominator, so it falls when metering works.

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
| **Paid conversion** | 2.70% | 3.24% | **+0.54 pp** (95% CI +0.22 to +0.86; p ≈ 0.001) |
| D30 active users per new user (guardrail) | 29.0% | 28.1% | −0.9 pp (95% CI −1.76 to −0.04): holds, margin −2 pp |
| Store rating | 4.6 | 4.6 | flat |
| Trial start (diagnostic) | 6.0% | 7.9% | +1.9 pp |
| Trial → paid (diagnostic, conditional on trial start) | 45% | 41% | −4 pp |
| D30 retention of free users (diagnostic, conditional on staying free) | 28.0% | 26.9% | −1.1 pp |

**Verdict.** Ship metered diagnosis to new users, with a retention kill criterion. Key number: paid conversion **+0.54 pp** (grade A, `FR-PAY-02`, 21,000 users per arm).

| Claim | Grade | Source |
|---|---|---|
| Metering raises paid conversion by about 0.5 pp (CI +0.2 to +0.9) | A | FR-PAY-02 |
| D30 active users fall about 0.9 pp; the whole interval stays inside the −2 pp margin | A, holds | FR-PAY-02 |
| Trial → paid fell 4 pp. Possible reason: metering brings in lower-intent trials | A for the rate change; D for the reason (the rate is conditional on starting a trial, which metering changed) | FR-PAY-02 |
| About 113 extra paying users a month (range 45–182), about €3.4k first-year revenue per monthly cohort (range €1.4k–€5.4k) | C, proxy: 21,000 × 0.54 pp (CI) × €30 | Calculation |
| About 190 fewer users active on day 30 per monthly cohort | A for the count (21,000 × 0.9 pp); value per user unknown | FR-PAY-02 |

**Options.** Ship to new users (P(success): not estimable, no reference class. Break-even: worth it if a day-30 active user who doesn't pay is worth less than about **€18** in first-year value, €3,402 / 189; proxy, grade C). Ship with two free diagnoses (untested, lower retention risk). Do nothing.

**Kill criteria.** Reverse if D30 active users per new user falls more than 2 pp below the pre-launch cohort for two consecutive months, or the store rating drops under 4.4.

**Kit check.** **Gap 1:** the release rule compared the guardrail's point estimate to the threshold, not its interval. → Fix 6. **Gap 2:** with no reference class, the skill had no fallback for P(success); the first fix ("give a wide range") was still a guess. → Fix 7. **Gap 3** (found by external review, not by the dry run): the first version used D30 retention of free users as the guardrail. Its denominator changes with the treatment, so it falls when metering works. → Fix 8.

---

## Step 7. `decision-log`

```markdown
### 2027-01-12 · Pitfall · Trial start as primary could declare a false win
- Content: urgency-driven trials may convert worse; read paywall tests on paid conversion per new user
- Evidence: D (found in red-team review before launch, not observed)
- Tags: metric choice, paywall

### 2027-03-29 · Outcome · FR-PAY-02 metered diagnosis raised paid conversion
- Content: paid +0.54 pp (2.70% → 3.24%, CI +0.22 to +0.86); D30 active users −0.9 pp, CI inside the −2 pp margin; diagnostics: trial start +1.9 pp, trial → paid −4 pp, free-user retention −1.1 pp
- Evidence: A — FR-PAY-02, 21,000 users per arm, week-13 readout
- Tags: paywall, diagnosis, monetization · Status: active

### 2027-03-29 · Learning · Trial start overstated the gain
- Content: trial start +1.9 pp vs paid +0.54 pp, because trial → paid fell 4 pp. Confirms the January pitfall. Why trials converted worse is untested
- Evidence: A for the rates, D for the reason — FR-PAY-02
- Tags: metric choice, paywall

### 2027-03-29 · Decision · Ship metered diagnosis to new users
- Content: "two free diagnoses" rejected for now (untested); existing users grandfathered 90 days
- Kill criteria: D30 active users per new user −2 pp for 2 cohorts, or rating < 4.4
- Owner: Head of Growth · Status: approved

### 2027-03-29 · Open question · What is a day-30 active user who doesn't pay worth?
- Content: about 190 fewer per monthly cohort; break-even about €18 each. Their later conversion and referral value is unmeasured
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
| 7 | decision-brief | No fallback when there is no reference class | Use a public base rate from the same kind of event, or write "not estimable" and give a break-even or scenarios |
| 8 | metric-tree, experiment-design | Guardrail on a rate whose denominator the treatment changes | Guardrails per randomized unit; conditional rates are diagnostics |
