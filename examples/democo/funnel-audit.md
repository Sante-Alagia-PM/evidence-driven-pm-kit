# Auditing the trial sign-up page

> **Fictional.** DemoCo, its pages and its numbers are invented. The funnel counts
> below are consistent with the other DemoCo examples (about 4,000 trials a month,
> trial → paid 11.0%) but were not used in them.

The Head of Growth asks: *"Our trial sign-up page converts worse on mobile. Audit it
and tell us what to fix first."* Inputs: mobile and desktop screenshots of the sign-up
page, form and confirmation (captured 1 December), and November counts from product
analytics.

Skill used: `funnel-audit`, handing off to `evidence-plan`, `experiment-design` and
`opportunity-backlog`.

---

# Funnel audit: trial sign-up · 2 December 2026

**Verdict:** ship the two cheap fixes at the top this sprint (say what happens when
the trial ends, L-04; put visible labels on the form, F-01), then work on the mobile
form, where mobile converts 21.9 pp worse than desktop at the same step.
Mode: data-weighted · Count reliability: ok (all seven M heuristics pass).

## Funnel map

| Device | Visitors | Form starts | Trials | Visitor → start | Start → trial | Source, period |
|---|---|---|---|---|---|---|
| Desktop | 26,000 | 6,900 | 3,300 | 26.5% | 47.8% | Product analytics, Nov 2026 |
| Mobile | 14,000 | 2,700 | 700 | 19.3% | 25.9% | same |
| All | 40,000 | 9,600 | 4,000 | 24.0% | 41.7% | same |

Focus step: **form start → trial on mobile**, 21.9 pp below desktop (25.9% vs 47.8%).
The gap at visitor → start is 7.3 pp. The landing page loses more visitors in
absolute numbers (30,400 vs 5,600 in the form), but that comparison says nothing
about where the page is broken.

## Scorecard

| Zone | Device | Fail | Partial | Pass | Cannot verify | IDs |
|---|---|---|---|---|---|---|
| Measurement | all | 0 | 0 | 7 | 0 | — |
| Ad continuity | all | 0 | 0 | 3 | 0 | — |
| Landing page | all | 1 | 1 | 11 | 1 | L-04, L-06; L-13 not verified |
| Landing page | mobile | 1 | 0 | 0 | 0 | L-02 |
| Form | all | 3 | 2 | 8 | 0 | F-01, F-04, F-07; F-02, F-09 |
| Form | mobile | 2 | 0 | 0 | 0 | F-05, F-15 |
| Confirmation | all | 0 | 1 | 2 | 1 | T-01; T-03 not verified; T-02 N/A (no call to book) |
| Response | all | 0 | 0 | 0 | 0 | R-01 to R-03 N/A: self-serve trial, no sales contact |

## Ranked findings

Observations are grade B (screenshots, 1 Dec). The effect of each fix on trials or
paid accounts is grade D until tested here. Priority factors as defined in the skill.

| # | ID | Device | Observation | Sev | Status | Reach | Headroom | Basis | Effort | Priority | Vol/Qual | Route |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | L-04 | all | Nothing says what happens when the 14 days end: charged, downgraded, or deleted | 2 | Fail | 1.00 | 0.76 | Practice | S | 106.4 | +/+ | Fix and monitor |
| 2 | F-01 | all | All 8 fields use placeholders as their only label | 2 | Fail | 1.00 | 0.58 | Research | S | 105.0 | +/0 | Fix and monitor |
| 3 | T-01 | all | Confirmation says "Check your inbox" with no timeframe or next step | 2 | Partial | 1.00 | 0.89 | Practice | S | 62.3 | 0/+ | Fix and monitor |
| 4 | F-07 | all | Password rules appear only after a failed submit, and the password and VAT fields are cleared | 2 | Fail | 1.00 | 0.58 | Standard | M | 58.3 | +/0 | Fix |
| 5 | L-06 | all | "Trusted by thousands of businesses", with no number, date or source | 2 | Partial | 1.00 | 0.76 | Practice | S | 53.2 | +/0 | Fix and monitor |
| 6 | F-09 | all | Phone is required with no reason given; formats are accepted | 2 | Partial | 1.00 | 0.58 | Research | S | 52.5 | +/+ | Fix and monitor |
| 7 | F-05 | mobile | VAT number and phone fields open the full text keyboard | 2 | Fail | 0.28 | 0.74 | Standard | S | 41.7 | +/0 | Fix |
| 8 | F-02 | all | VAT number is required to start the trial, though it is only needed for the first invoice | 2 | Partial | 1.00 | 0.58 | Practice | S | 40.8 | +/? | Test with an outcome guardrail |
| 9 | L-02 | mobile | The "Start free trial" button is below the first screen | 2 | Fail | 0.35 | 0.81 | Practice | S | 39.5 | +/0 | Fix and monitor |
| 10 | F-15 | mobile | Inputs at 14 px: iOS zooms in on focus | 1 | Fail | 0.28 | 0.74 | Practice | S | 14.6 | +/0 | Fix and monitor |
| 11 | F-04 | all | 8 fields on one screen, no steps | 1 | Fail | 1.00 | 0.58 | Judgement | M | 11.7 | +/0 | Validate first |

Headroom for T-01 is 1 − trial → paid (11.0%, product analytics, last 6 months, from
the onboarding example).

**Why L-04 and F-01 come first, close together.** Both are copy or markup changes, both
touch every visitor, and L-04 also has a quality upside: people who know they won't be
charged are more likely to start a real trial. The mobile form gap is the biggest
problem but no single finding explains it; F-01, F-07, F-05 and F-15 all hit it, which
is why fixing the form as a batch comes next.

**Fix and monitor, as one release.** Items 1–7, 9 and 10 can ship together because each
is cheap and reversible. The read is before/after against October and November (grade B
at best; it can't say which fix did what). Monthly chance variation, estimate: about
±0.29 pp on trials per visitor (10.0% on 40,000 visitors) and ±0.10 pp on paid accounts
per visitor (1.1%). Kill criterion: paid accounts per visitor below 1.1% by more than
that for two consecutive monthly cohorts. Owner: Head of Growth `[to confirm]`.

## Hypotheses

**H1, F-02 (test with an outcome guardrail).** We believe that dropping the VAT number
from sign-up (asking for it at the first invoice) will result in more trials per
visitor, because one fewer field that most people have to look up cuts effort at the
leakiest step (grade D). We will know when trials per visitor rise without paid
accounts per visitor getting worse. Sales argues the field keeps out non-businesses:
that is the quality risk, and why this is a test, not a fix.

The guardrail is **paid accounts per visitor**, because randomization happens at the
page visit. Trial → paid would be wrong here: the change alters who starts a trial, so
that rate could fall with nobody harmed. A quick power check for `experiment-design`
(estimate): proving paid per visitor (1.1%) doesn't fall by more than 0.1 pp needs about
174,000 visitors per arm (`16 × 0.011 × 0.989 / 0.001²`), almost 9 months at 20,000 per
arm a month. The guardrail can't be powered at this volume; `experiment-design` has to
decide how that is handled before launch. The 0.1 pp margin is a placeholder for the
owner of the revenue forecast to set.

**H2, F-04 (validate first).** We believe that splitting the form into two steps will
result in more trials per visitor on mobile, because the first screen would ask for
less (grade D, judgement only). Route: `evidence-plan`, starting with a usability test
with five mobile users on both versions before anyone builds it.

## Unlisted observations

- The country field defaults to the United States for visitors from Italy and Spain.
  Worth checking whether it causes errors in the VAT field (grade D).

## Not audited / cannot verify

| ID or area | Why | What would check it |
|---|---|---|
| L-13 | Screenshots only | Field Core Web Vitals for the sign-up page, mobile |
| T-03 | No access to the verification email | A test sign-up on mobile and desktop, timing the email |

## Open questions

- Who owns the margin on paid accounts per visitor? `[to confirm]`
- Does the pricing-page test running upstream change who reaches this page? Check
  before reading the before/after.

---

**Next step.** The fix batch and H1 go to `opportunity-backlog`: reach is visitors per
month on the affected device, confidence follows grade D (20%) for every effect claim.
