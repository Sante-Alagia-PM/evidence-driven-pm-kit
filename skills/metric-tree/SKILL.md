---
name: metric-tree
description: Defines a product metric tree (north star, driver metrics, a fast reading metric for tests and quality guardrails) and diagnoses why a metric moved, including rate-versus-mix decomposition. Use when choosing success metrics, setting guardrails for a test or launch, translating impact into money, or explaining a change in a conversion rate.
license: MIT. Complete terms in LICENSE.txt
---

# Metric Tree

A metric tree says what "better" means before anyone ships anything, and stops a team from winning on a number that doesn't matter.

## When to use

- Choosing the success metric for a product area, launch or experiment.
- Setting guardrails so that a gain in one metric can't hide a loss in another.
- A rate went up or down and someone wants to know why.
- Translating an impact into money for a business case.

## Conventions (short form)

- Grades: **A** causal, **B** measured, **C** estimated, **D** assumed. No number without a source and period or an **estimate** label. Rate differences in **pp**.
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## The four layers

| Layer | Role | Speed | Example (B2B SaaS) |
|---|---|---|---|
| **North star** | The outcome that represents delivered value and drives the business | Slow, often delayed by weeks | Trials that become paying accounts |
| **Drivers** | The few behaviours that cause the north star | Medium | Activation (first meaningful action), team invites |
| **Reading metric** | What a test is read on, because the north star is too slow or too rare to reach significance | Fast | Activation within 7 days |
| **Guardrails** | What must not get worse | Varies | Paid accounts per trial started, support tickets per trial, refund rate, load time |

### Rules

1. **The reading metric is never the goal.** It is chosen because it is fast and expected to predict the north star. Historical correlation is weak support (grade B); the best support is past changes that moved both. If a change moves the reading metric but not the north star, it is not a win.
2. **Every reading metric gets a quality guardrail**: the north star (or the closest downstream outcome) **per randomized unit**, e.g. paid accounts per trial started. Agree its non-inferiority margin with the person who owns the downstream outcome **before** the test or launch, in writing. It is often too rare to be powered: say so before launch (see `experiment-design`).
   The conversion from reading metric to north star (e.g. activated → paid) is a **diagnostic**, not a guardrail. A change that lifts the reading metric brings in new, marginal users, so this rate can fall even when nothing is wrong, or hold while paid accounts fall. Any rate whose denominator the change can alter has the same problem (retention among free users, conversion among trials).
3. **Upstream signals are not outcomes.** Clicks, page views, step entries and form starts are diagnostics. A test whose primary metric is upstream is released only if the reading metric and the guardrails did not get worse.
4. **One definition per system.** If two systems (e.g. product analytics and CRM) define "conversion" differently, never add up or substitute one system's number for the other's. To follow users from one system to the other (test arm → revenue), reconcile them at record level with a shared identifier, and document the join rate, deduplication and windows.
5. **Money is a proxy until it is cash.** Translate impact with one of two models and label it:
   - **Avoided cost**: Δoutcomes × marginal cost per outcome (what you would have paid to buy those outcomes through your current cheapest scalable channel).
   - **Revenue per outcome**: Δoutcomes × expected revenue per outcome over a stated horizon.
   Both are efficiency proxies, grade C, not realized cash. Avoided cost becomes a saving only if acquisition spend is actually cut; until then call it acquisition-equivalent value.

## Building a tree

1. Write the north star in one sentence and check: does it go up only when customers get value?
2. List candidate drivers and keep three at most. For each, say why you believe it drives the north star, with grade.
3. Pick the reading metric: the fastest driver that is still close to the north star. Check that there is enough volume for it to move detectably (see `experiment-design`).
4. Add guardrails, each per unit of the population you randomize or report on: one for quality (north star per unit), one for cost, one for customer experience. Keep conditional rates (reading → north star) as diagnostics.
5. Write definitions: numerator, denominator, window, system of record, owner.
6. **Delayed metrics:** if a metric needs time to mature (conversion within 14 days, retention at day 30), define its window from each user's start date and report it **by start cohort**. Exclude cohorts whose window hasn't closed yet; otherwise recent periods always look worse.

## Diagnosing a change: rate vs mix

When an overall rate changes, decompose it before attributing it to anything you did.

For segments *i* with weight *w* (share of volume) and rate *r*:

- **Rate effect** = Σ (r_new − r_base) × w_base, meaning conversion changed within segments, at the old mix.
- **Mix effect** = Σ (w_new − w_base) × r_base, meaning volume shifted toward segments that already converted better or worse, at the old rates.
- **Interaction** = Σ (w_new − w_base) × (r_new − r_base).

The three add up to the total change. Spreadsheet version, with base weights in B, new weights in C, base rates in D and new rates in E:

```
Rate effect:  =SUMPRODUCT(E2:E5-D2:D5,B2:B5)
Mix effect:   =SUMPRODUCT(C2:C5-B2:B5,D2:D5)
Interaction:  =SUMPRODUCT(C2:C5-B2:B5,E2:E5-D2:D5)
```

Choose segments that plausibly differ in rate: acquisition channel, device, plan, country, new vs returning.

The decomposition is **descriptive**: it shows where the change happened, not what caused it. If most of the change is mix, don't credit a product change unless you have evidence it caused the mix shift. If the rate effect is negative, conversion within segments did not improve. Causes need a comparison (a test, or a comparison group), grade B at best without one.

**Don't decompose between the arms of a randomized test.** Randomization makes the segment mix equal in every arm in expectation, so there is no mix effect to separate. Small differences are chance. If the mix differs between arms beyond what chance allows (an SRM test on that segment's split), assignment is broken: find the cause before reading any result. Rate/mix decomposition is for comparisons over time or between groups that were not randomized: this month vs last, before vs after a launch, one market vs another.

## Output template

```markdown
# Metric tree: <area>
| Layer | Metric | Definition (num / den / window) | System | Owner | Current value (source, period) |
|---|---|---|---|---|---|
| North star | | | | | |
| Driver | | | | | |
| Reading | | | | | |
| Guardrail: quality | | | | | |
| Guardrail: cost | | | | | |
| Guardrail: experience | | | | | |

Guardrail thresholds agreed with: <name>, on <date>.
Value model: avoided cost / revenue per outcome. Inputs: <values, source>. Label: proxy, grade C.
```

## Anti-patterns

- A north star that can rise while customers get less value (raw sign-ups, time on page).
- Celebrating a rate increase that the mix explains.
- Joining two systems' numbers because the metric has the same name.
- Reporting avoided cost as savings in the P&L.
- Using a conditional rate (activated → paid) as a guardrail in a test that changes who activates.

## Sources

Kohavi, Tang, Xu, *Trustworthy Online Controlled Experiments* (2020) for evaluation criteria and guardrail metrics. Athey et al., "The surrogate index" (NBER 2019) for proxy metrics. Kitagawa, "Components of a difference between two rates" (JASA 1955) for rate/mix decomposition.
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
