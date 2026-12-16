---
name: experiment-design
description: Designs a product experiment that can actually detect a realistic effect, with a power reality check, pre-launch gates, isolation from concurrent tests and a release rule written before launch. Use when planning an A/B test, a feature rollout with a holdout, or a test on a low-traffic product where significance is hard to reach.
license: MIT. Complete terms in LICENSE.txt
---

# Experiment Design

An experiment is worth running only if it can change a decision. This skill checks that first, then writes the plan.

## When to use

- "I want to test X." / "How do I set up a test for Y?"
- A feature rollout that should keep a holdout.
- Traffic is low, the outcome is delayed, or both.

Hand-offs: use this skill when `evidence-plan` has shown that a controlled test is the cheapest adequate method. Many questions are answered faster by data, interviews or a usability test. The metrics come from `metric-tree`; the readout goes to `decision-brief`; the outcome is recorded with `decision-log`.

## Conventions (short form)

- Grades: **A** causal, **B** measured, **C** estimated, **D** assumed. No number without a source and period or an **estimate** label. Rate differences in **pp**.
- Sample sizes here are planning estimates. Confirm duration with a proper calculator before committing.

## Process

### 1. Hypothesis
```
We believe that <change> for <audience>
will result in <effect on the reading metric>
because <mechanism, with the evidence grade behind it>.
We will know when <reading metric> moves by at least <MDE> without <guardrail> getting worse.
```
A hypothesis with a grade-D mechanism is allowed, but say so: the test is then exploratory.

State the **exact difference between control and treatment**. Inventory the control first (content, steps, components): a hypothesis that "adds" something the control already shows tests nothing.

### 2. Metrics
- **Primary (reading) metric**, from the metric tree.
- **Guardrails**: at least the quality guardrail (reading → north star) with its agreed threshold.
- **Diagnostics**: upstream signals that explain *why*, never used to declare a win.
- **Same definition in every arm.** Compute each metric per randomization unit, with the same numerator, denominator and trigger in all arms. A metric that depends on an element present in only one arm (a click on a new component) cannot compare arms; if you need it, restrict both arms to the same triggered population and say so.

### 3. Power reality check (do this before designing variants)
Rule of thumb for two arms, 80% power, 5% two-sided significance (Lehr's "16 s² / d²"):

```
n per arm ≈ 16 × p × (1 − p) / d²
```
where *p* is the baseline rate and *d* the absolute effect to detect. Solved for the detectable effect: `d ≈ SQRT(16*p*(1-p)/n)`.

Spreadsheet: `=SQRT(16*B1*(1-B1)/B2)` with baseline in B1 and sample per arm in B2.

Compare the detectable effect with what is realistic. Typical winning product changes move metrics by a few percent relative; if your test can only detect +15% relative, it will most likely end inconclusive.

### 4. If power is insufficient
Choose, in this order:
1. **Pool surfaces**: test a pattern across all comparable pages or flows at once, not one page. Sample size is the lever you control most directly.
2. **Two arms only.** Every extra arm divides the sample.
3. **Reduce variance** with pre-experiment data (CUPED-style covariate adjustment) if your platform or analyst supports it. It can cut the required sample substantially when the metric correlates with pre-period behaviour.
4. **Move the primary metric upstream** to a faster, more frequent signal that is known to predict the outcome, and keep the downstream outcome as a non-inferiority guardrail. Validate the proxy: a leading metric that doesn't predict the outcome is noise.
5. **Bigger swings.** A small tweak needs more sample than a substantive change.
6. **Longer window**, if seasonality and novelty effects allow it.
7. **Quasi-experimental read** (before/after with a comparison group, difference-in-differences). The result is grade B, not A; label it.
8. **Don't test; decide.** If the change is cheap and reversible, ship it with a monitoring plan and kill criteria.

### 5. Design: unit and timing
- **Randomization unit.** Choose what gets assigned to an arm: user or account, device, session, or a cluster (a team, a store, a region). Use the unit at which the experience must stay consistent: if users switch devices, randomize by account, not device. Analyse on the same unit you randomized; computing per-session rates on user-level assignment understates the variance.
- **Timing for delayed outcomes.** Enrollment window plus the longest metric window gives the readout date. A 14-day conversion metric with 8 weeks of enrollment reads out at week 10, not week 8; a day-30 retention guardrail pushes it further. Users who haven't completed their window are excluded or the readout waits.
- **Duration** covers at least one full weekly cycle, and preferably two.

### 6. Pre-launch gates (all must pass)
- [ ] **Decision criteria pre-specified**: baseline (value, period, definition), primary metric, guardrails and their thresholds, agreed in writing **before launch** with the people accountable for those outcomes. Criteria chosen after seeing data invite rationalization.
- [ ] **Instrumentation verified in every arm and platform**: each metric fires with the same definition (see Metrics).
- [ ] **Trustworthiness checks planned**: an A/A test or invariant metrics that should not move. Implementation defects in one arm (layout breaks, slower loading, missing elements) produce effects indistinguishable from a treatment effect.
- [ ] **QA on the devices and browsers your users actually use**, including physical mobile devices for user-facing changes; emulators miss rendering and performance defects.
- [ ] **Experiment registered** with a unique ID, hypothesis and owner, so results stay traceable and IDs are never reused for differently scoped tests.
- [ ] **Interactions with concurrent tests assessed**: overlapping experiments with independent randomization are normal practice, but tests on consecutive steps of the same journey can interact (the upstream test changes who reaches the downstream one). Check for interaction, or sequence them. Don't merge changes on different steps into one arm unless the combination is what you mean to test.
- [ ] **Release rule written** (below).

### 7. Release rule (write before launch)
```
Ship if: primary significantly positive AND every guardrail holds.
Iterate if: primary positive but not significant, guardrails hold.
Stop if: any guardrail breached, or primary significantly negative.
Inconclusive: record it in the decision log as a result, not as a failure.
```
- **A guardrail holds** when the whole confidence interval of its change stays on the safe side of the threshold (a non-inferiority check), not when only the point estimate does. If the point estimate is inside but the interval crosses the threshold, the result is unclear for that guardrail: extend the test, or ship only with an explicit kill criterion on that metric.
- For tests whose primary metric is upstream: ship only if the reading metric and the downstream outcome did not get worse.

### 8. During the test
- **Sample ratio mismatch** (observed split vs planned allocation, chi-square test) in the first days and at readout. An SRM invalidates the comparison until its cause is found.
- **No peeking-driven decisions.** Repeatedly checking significance and stopping, declaring or ramping to 100% when it looks good inflates false positives well above the nominal 5%. Decide at the planned sample, or use a sequential method designed for continuous monitoring. Interim "directional" readings from any tool are not results.
- **Guardrail checks** at pre-agreed points, with pre-agreed stop thresholds.
- **Twyman's law**: a result that looks surprisingly good is more likely a bug than a breakthrough. Check before celebrating.

## Output template

```markdown
# Experiment <ID>: <name>
**Owner:** · **Status:** draft / gated / running / read out
## Hypothesis
## Metrics
| Role | Metric | Baseline (source, period) | Threshold |
|---|---|---|---|
## Power check
p = , n/arm = , detectable d = pp (relative %). Realistic effect: (grade). Verdict: powered / underpowered → mitigation:
## Design
Audience, randomization unit, allocation, arms, enrollment window, readout date (enrollment + longest metric window; confirm with calculator), concurrent tests and interactions.
## Gates
(checklist above, each with name and date)
## Release rule
## Risks
| Risk | Likelihood (estimate) | Mitigation | Owner |
```

## Anti-patterns

- Designing variants before checking power.
- Declaring a win on a click metric that only the variant has.
- Five arms on a page with a few thousand visitors a month.
- Treating an inconclusive test as "no effect" rather than "not detectable at this sample".

## Sources

Kohavi, Tang, Xu, *Trustworthy Online Controlled Experiments* (2020). Lehr, "Sixteen S-squared over D-squared" (Statistics in Medicine 1992). Deng et al., CUPED (WSDM 2013). Johari et al., "Peeking at A/B tests" (KDD 2017). Fabijan et al., sample ratio mismatch (KDD 2019). Tang et al., overlapping experiment infrastructure (KDD 2010). Gothelf and Seiden, *Lean UX* (2013) for the hypothesis format.
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
