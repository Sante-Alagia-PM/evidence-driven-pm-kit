# Changelog

## Unreleased: real clicks in `funnel-audit` (1 January 2027)

- **T13 Transitions need a real click.** In a trial audit of a live funnel, the assistant read a button's link in the page source, opened that address by hand and reported a broken path. On a real click the button led somewhere else, because the link changed after the page loaded. The skill let a link in the source pass as a grade B observation. `funnel-audit` now accepts a transition as grade B only after a recorded click; otherwise it is marked **Cannot verify** and stays out of the ranking. New fixture `evals/funnel-audit-02-unclicked-path.md`. In the first run the previous version passed it too, so the effect of the rule is not shown yet (`evals/runs.md`, run 4).

## Unreleased: new skill `funnel-audit` (21 December 2026)

- **New skill `funnel-audit`.** Audits lead and sign-up funnels (ad, landing page, form, confirmation, first contact) against a library of 48 heuristics in `skills/funnel-audit/references/heuristics.md`. Each heuristic has a pass criterion, a mechanism, the expected direction of the fix on volume and on quality, and a basis (standard, research, practice, judgement) with sources.
- **Fits the conventions.** Observations are grade B; the effect of a fix stays grade D until tested here, whatever the basis (rule 2). No uplift figures. Guardrails are the outcome per visitor, because a page change alters who converts (same reasoning as B03).
- **Ranking without a script.** Priority = severity × status × reach × headroom × basis ÷ effort, with every factor shown so it can be recomputed. The focus step comes from the gap at the same step between devices or periods, not from absolute losses or drop rates across steps. Helper scripts stay out of scope, as decided in the first external review.
- **Routes.** Each finding goes to fix first (measurement), fix (defect or obligation), fix and monitor, test with an outcome guardrail, or validate first, handing off to `evidence-plan`, `experiment-design` and `opportunity-backlog`.
- **Example and evals.** `examples/democo/funnel-audit.md` audits DemoCo's trial sign-up page. New fixture `evals/funnel-audit-01-quote-form.md` with eight traps, and three triggering prompts (13–15). First run logged in `evals/runs.md` (run 4).

## Public beta (21 December 2026)

- The repository is public. `README.md`, `TESTING.md` and the issue templates no longer ask testers to keep it private; issues and comments are public from now on.

## Unreleased: fixes from the beta test run (17 December 2026)

A test run on two fixtures built with known traps (`evals/`) found four gaps. Formulas were checked numerically: rate/mix decomposition sums exactly to the total change; Lehr's rule underestimates the exact two-proportion sample by 0.4–0.8% for small effects and by about 7% for a +20% relative effect, which the existing "confirm with a calculator" note covers.

- **T01 Rate vs mix in randomized tests.** `decision-brief` and `metric-tree` asked to decompose any rate that moved, including between the arms of an A/B test, where the mix is equal by design. Decomposition is now limited to comparisons over time or between non-randomized groups; a mix difference between arms is treated as a sample ratio mismatch. `experiment-design` checks SRM within the main segments too. Added to `docs/conventions.md`.
- **T02 Missing inputs.** "Ask for if missing" did not say whether to stop or proceed. Every skill now asks only for what would change the verdict, uses visible placeholders for the rest and never invents a number, owner or date.
- **T03 Output language.** Every skill now writes in the user's language, translating template headings and keeping grade letters and pp.
- **T04 B2B pricing.** `evidence-plan` covered consumer rules only. Added the evidence of demand for business buyers (signed pilot, priced letter of intent, paid pre-order) and the checks on contracts, invoicing and buyer-side sign-off. Platform commissions added to the consumer rule.
- **T05 Lens count.** The `red-team-review` description listed "risk and compliance" so that the five lenses read as six; now "risk & compliance", matching the lens table.
- **T06 Power in decision briefs.** In the first independent eval run (`evals/runs.md`), `decision-brief` read a non-significant 0.1 pp difference without saying the test was likely too small. It now states the detectable effect at the actual sample, or the sample needed for the smallest effect worth shipping, and never computes power from the observed effect.
- **T07 SRM on the segment that moved.** `decision-brief` asks for the per-arm split of a segment whose share shifted during the test.
- **T08 Evidence plan bars and order.** Stated-intent grades carry the sample's recruitment bias in the same sentence; one riskiest assumption is named and its test is row 1; every threshold states its basis, with an unclear band, a denominator of everyone exposed and a check that small-sample thresholds can be told apart.
- **T09 Optional stopping in evidence plans.** The second eval run produced a plan that stopped collecting as soon as an interval cleared the threshold. `evidence-plan` now freezes every bar before collection and reads once at a planned point, or uses a sequential method.
- **T10 Chance imbalance.** T01 said any mix difference between arms means broken assignment. Randomization equalizes the mix in expectation only: a difference counts as SRM when it exceeds chance. Fixed in `decision-brief`, `metric-tree`, `experiment-design` and conventions.
- **T11 Smaller items.** Thresholds with a basis in every test row, not only the first; grades on claims in the "why this option" section of a decision brief; recruitment bias next to the grade in the same sentence or table cell.
- **T12 Fixes from eval run 3.** `decision-brief`: SRM and segment balance are two checks, each a problem only beyond chance (the T10 fix had missed one sentence); grades follow the method, with significance stated apart; guardrails judged on intervals; impact ranges from the confidence interval; kill criteria that cannot fire are named; unstated context marked `[to confirm]`. `evidence-plan`: extending after an unclear result is allowed only as a pre-planned two-stage design. `metric-tree`: one-line meanings of the rate and mix effects clarified.
- **Evals.** New `evals/` folder with three fixtures (traps and expected behaviours) and a set of triggering prompts. First step toward the benchmark deferred below.

## Unreleased: fixes from the first external review (December 2026)

An external review of the beta found method errors in the skills and the worked examples. Each finding was checked against the files before changing anything. IDs refer to the review.

### Accepted and fixed

- **B01 Release rule.** `experiment-design` allowed shipping, or extending the test, when a guardrail's interval crossed its threshold, which contradicted "ship only if every guardrail holds". Added an explicit **Unclear** outcome: the rule has not passed, and rolling out anyway is a separate risk-acceptance decision with an owner, a staged rollout and a kill criterion. Unplanned extensions after seeing results are no longer allowed. DemoCo now reports the support-ticket guardrail, which was missing.
- **B02 Guardrail power.** Added a non-inferiority power check (same rule of thumb with *d* = margin − expected effect), a note that the release rule is joint, and a warning against post-hoc power. DemoCo and Fronda show the guardrail power table. Not accepted: the review's 54% power figure for Fronda, which was computed from the observed effect (post-hoc power). At planning, with no expected harm, power is about 99%.
- **B03 Treatment-affected denominators.** Guardrails are now the outcome per randomized unit (paid accounts per trial, active users per new user). Conditional rates such as activated → paid and free-user retention became diagnostics in `metric-tree`, `experiment-design` and both examples.
- **B04 Probability of success.** `decision-brief` now requires a definition of success and a reference class that measures the same kind of event. Otherwise it writes "not estimable" and gives a break-even or scenarios. The 75% and 70% figures in the examples are gone.
- **B05 Causal overreach.** Rate/mix decomposition is described as descriptive in `metric-tree`. Mechanisms ("lower-intent trials") are graded separately from effects. The DemoCo sunset "learning" became an open question, because actual churn had not been observed yet.
- **B06 RICE units in Fronda.** Reach is now new users exposed per month for every item, and Confidence follows the grade of the solution claim. Metered diagnosis now ranks first. The example says openly that an earlier version claimed this fix without applying it.
- **Not in the review: DemoCo revenue projection.** The €127k business case went through activated → paid and assumed new activators convert like existing ones (the B03 error). It is replaced by the direct effect on paid conversion: about €96k, range −€169k to +€361k, with the verdict changed to "revenue effect not proven".

### Smaller changes

- I01: smallest effect worth shipping is kept separate from the detectable and the observed effect.
- I02: evidence grade is separate from precision (conventions, rule 6); a test is grade A for the effect, not for the explanation (rule 7).
- I03: RICE confidence weights are labelled as a heuristic and refer to the solution claim.
- I04: avoided cost is "acquisition-equivalent value" until spend is actually cut.
- I05: power mitigations are ordered by typical cost, not as a fixed sequence; pooled surfaces count unique users.
- I09: analytics and CRM can be reconciled at record level with a documented join.
- I10: the sunset example separates released engineering capacity from savings.
- I11: `decision-log` says plainly when an entry could not be saved.
- I14: a proxy needs more than correlation with the outcome.
- Fronda decision-log chronology fixed: the January pitfall is now graded D (anticipated), and the March learning carries the measured result.

### Not accepted

- "Interviews prove price or demand": already covered in `evidence-plan`.
- "Activation and paid percentages don't reconcile" in DemoCo: they do, with 3% conversion for non-activated trials in both arms.
- Helper scripts (`power_check.py` and others): out of scope for a skill kit.

### Deferred (still open)

- I06 (SRM threshold and reporting, clustered inference), I07, I08, I12, I13 and the minor schema items.
- A benchmark comparing Claude without the kit, Claude with a structured prompt and Claude with the kit, on the same fixtures.
