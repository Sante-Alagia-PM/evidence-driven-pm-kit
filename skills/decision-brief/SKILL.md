---
name: decision-brief
description: Turns a product question or proposal into a verdict-first decision brief with evidence-graded claims, options with risks and odds of success where they can be estimated, and kill criteria. Use when someone asks "should we build, ship, kill or scale X", needs a recommendation for leadership, or wants to write up the readout of a test or analysis.
license: MIT. Complete terms in LICENSE.txt
---

# Decision Brief

A decision brief answers one question for one decision owner. It leads with the verdict, shows how strong the evidence behind it is, and says in advance what would change the answer.

## When to use

- "Should we ship / build / kill / roll out X?"
- Writing a recommendation or readout for a leader or a steering group.
- Turning the result of an experiment or an analysis into a decision.

Not for: writing a spec (the decision comes first), status updates with no decision in them, or pure brainstorming.

## Conventions (short form)

- Grade every claim that matters: **A** causal, **B** measured but not causal, **C** estimated with stated assumptions, **D** assumed. The conclusion is as strong as its weakest claim. Reviewer agreement never upgrades a grade. The grade follows the method: every metric from the same randomized test gets the same grade; significance and interim status are stated next to it, not folded into it.
- No number without a source and period, or an **estimate** label. Rate differences in **pp**.
- Name who owns each risk, including risks created by your own analytical choices.
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## Process

### 1. Frame the decision
Collect the four items below. If one is missing, ask for it only when the answer would change the verdict; otherwise write the brief with a visible placeholder (`Owner: [to confirm]`) and list it under Open questions. Never invent an owner, a date or a number. Context not stated by the user (seasonality, a campaign, a deadline's reason) is marked `[to confirm]`.
- **The decision** in one sentence, phrased as a choice ("Roll out the new onboarding to 100% of trials, or not").
- **Owner**: the one person who decides.
- **Deadline** and what happens if no decision is made.
- **Reversibility**: two-way door (cheap to undo) or one-way door (costly or impossible to undo). One-way doors need stronger evidence and an explicit pre-mortem.

If the request mixes several decisions, split them and handle the one that blocks the others first.

### 2. Inventory and grade the claims
List every claim the recommendation depends on. For each: statement, grade, source and period. Then check:
- **Proxy vs outcome.** Is the evidence about the outcome the business cares about, or about an upstream signal (clicks, step entries, sign-ups)? An upstream gain is not a win unless the downstream outcome held.
- **Rate vs mix.** If a ratio moved over time or between non-randomized groups, was it because each segment converted better (rate) or because the mix of segments changed (mix)? Use `metric-tree` to decompose before attributing. Between the arms of a randomized test the mix is equal in expectation: a mix difference between arms larger than chance allows (check it with an SRM test) points to broken assignment, not a mix effect. A mix shift in the whole test population (e.g. more mobile traffic during the test) limits how far the result generalizes; it does not bias the comparison. Two separate checks, each a problem only when the difference exceeds chance (e.g. chi-square p < 0.001): **SRM**, units per arm against the planned split; and **segment balance**, the split of the segment whose share moved (e.g. devices per arm). Ask for both, and list them as open questions if they aren't given. A small difference is expected and does not invalidate the test.
- **Power, when the key difference is not significant.** Say how large an effect the test could detect at the sample it actually had, `d ≈ SQRT(16*p*(1-p)/n)` per arm, or how many units per arm would be needed to detect the smallest effect worth shipping. Label it an estimate (see `experiment-design`). Never compute power from the observed effect. If the sample per arm isn't given, make it an open question. Without this, "p = 0.08" reads as "almost there" instead of "possibly too small a test to tell".
- **Definitions.** Do two numbers you compare come from systems that define the metric differently? If yes, don't compare or join them.
- **Window.** Is the evidence from a clean, complete window, or from an early peek?
- **Say vs do.** Is the evidence what people did (grade B or better) or what they said they would do (grade D)?
- **Test readouts.** Did every guardrail hold, or is one unclear (its interval crosses the margin)? Judge each guardrail on its interval, not its point estimate. If one is unclear or wasn't powered, a rollout is a risk-acceptance decision, not a validated win: the brief says so and names who accepts the risk.
- **Mechanism vs effect.** A test proves the effect on the metrics it measured. Explanations of why (e.g. "lower-intent users") are hypotheses unless tested; grade them D or C.

If the core claim is grade D and the decision is a one-way door, don't write the brief yet: plan the evidence first with `evidence-plan`.

### 3. Build the options
At least two real options plus **do nothing**. For each:
- Expected impact as a range, with grade. Build the range from the result's confidence interval (or back it out from the p-value), not from rounding; if no interval can be derived, say so. If a kill criterion cannot fire at the planned sample (its interval will almost surely cross zero), say that the option is in practice "ship unless clearly harmful".
- Cost and effort.
- Main risk, and who owns it.
- **Probability of success, only where it can be estimated.** First define success for this option (e.g. "paid conversion doesn't fall below the kill threshold in the first three cohorts"). Then give a probability only from a reference class that measures **the same kind of event** (e.g. "share of onboarding tests in our log that beat control: 3 of 11" estimates whether a new onboarding test will win, not whether a winner's revenue effect will hold) or from a published base rate you cite. Otherwise write **not estimable** and give scenarios or a break-even instead ("worth it if a lost free user is worth less than €18"). A range without a basis is still a guess. Never present a gut number as calibrated.

### 4. Recommend
- The verdict in one sentence.
- **One defensible number**: the figure you would stand behind if challenged, with grade. Don't open with a list of numbers.
- Why this option beats the next best one. Each claim in this reasoning carries its grade: an assumption used to explain a result (e.g. where in the funnel a lift is lost) is C or D, not fact.

### 5. Write the kill criteria
Before anyone acts: "We will reverse or stop if [metric] falls below [threshold] by [date]." Also state what new evidence would change the recommendation.

### 6. Pre-mortem (mandatory for one-way doors)
"It is six months from now and this failed. The most likely reasons are…" List three, each with an early warning signal.

### 7. Plan the communication
- Align with the decision owner or sponsor before sending the brief to a wider group. A broad audience should never be the first to hear a surprising verdict.
- Keep the brief to one page. Detail goes in an appendix.

## Output template

```markdown
# Decision: <one sentence>
**Owner:** <name/role> · **Deadline:** <date> · **Reversibility:** two-way / one-way

## Verdict
<one sentence>. Key number: <figure> (<grade>, <source, period>).

## Evidence
| Claim | Grade | Source / period |
|---|---|---|

## Options
| Option | Impact (range) | Cost | Main risk (owner) | P(success): estimate with reference class, or "not estimable" + break-even |
|---|---|---|---|---|
| Do nothing | | | | |

## Why this option
<2–4 sentences, each claim with its grade>

## Kill criteria
- Stop/reverse if <metric> < <threshold> by <date>.
- We'd change our mind if <evidence>.

## Pre-mortem (one-way doors)
1. <failure mode> — early signal: <signal>

## Open questions
- <question> — owner, by when
```

## Quality checks before sending

- Can the reader find the verdict in five seconds?
- Is every number sourced or labelled as an estimate?
- Is the weakest claim the recommendation depends on visible, not buried?
- Does "do nothing" have a cost written next to it?
- Are the kill criteria measurable and dated?

## Anti-patterns

- Opening with methodology or background.
- Ten numbers in the summary instead of one.
- "Best practice says" used as evidence.
- Presenting an early read of an experiment as its result.
- Attributing to the user a methodological risk that comes from the assistant's own choices.

## Sources

Minto, *The Pyramid Principle* (verdict first). Bezos, 2015 Letter to Shareholders (one-way and two-way doors). Klein, "Performing a project premortem", HBR 2007. Evidence grading adapted from GRADE (Guyatt et al., BMJ 2008).
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
