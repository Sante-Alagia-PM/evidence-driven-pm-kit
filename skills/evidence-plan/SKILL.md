---
name: evidence-plan
description: Plans what evidence a product decision needs and the cheapest way to get it, choosing among data analysis, customer interviews, usability tests, prototypes, fake doors, surveys, staged rollouts and A/B tests. Maps the riskiest assumptions first and sets success criteria before collecting. Use in discovery, when an idea is still a hunch, when someone asks "how do we validate this?", or before defaulting to an A/B test.
license: MIT. Complete terms in LICENSE.txt
---

# Evidence Plan

Most product decisions don't need an A/B test. They need the right evidence for the riskiest assumption, gathered as cheaply as possible, with the bar set before anyone looks at the results. This skill picks the method; `experiment-design` takes over only when a controlled test is the right one.

## When to use

- An idea, feature or change is still a hunch.
- "How do we validate this?" / "Should we test this?"
- Discovery work: understanding a problem before choosing a solution.
- Before committing to an A/B test, to check it's the cheapest adequate method.

## Conventions (short form)

- Grades: **A** causal, **B** measured or observed, **C** estimated with stated assumptions, **D** assumed. No number without a source or an **estimate** label. Rate differences in **pp**.
- **What people say they will do is grade D. What they did is grade B.**
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## Process

### 1. Frame: outcome → opportunity → solution
Write the chain before planning any evidence:
- **Outcome**: the measurable change the team is accountable for (from `metric-tree`).
- **Opportunity**: the customer need, pain or desire that, if addressed, moves the outcome.
- **Solution**: the idea under discussion.

If the request jumps straight to a solution, ask which opportunity it serves. Several solutions per opportunity is healthy; one solution with no opportunity is a warning sign.

### 2. List the assumptions across four risks
For the solution to work, what must be true?

| Risk | Question | Example assumption |
|---|---|---|
| **Value** | Will customers want it and choose it? | "Freelancers struggle to chase late payments" |
| **Usability** | Can they figure out how to use it? | "Users can set up a reminder rule without help" |
| **Feasibility** | Can we build and run it with what we have? | "Our email provider supports scheduled sends at this volume" |
| **Viability** | Does it work for the business: cost, legal, brand, sales, support? | "Automated reminders don't breach any market's consumer rules" |

### 3. Map: importance × evidence
Plot each assumption:
- **Importance**: if this is wrong, does the decision flip? (high / low)
- **Evidence today**: its current grade (A–D).

Test first what is **high importance and weak evidence (C or D)**. Don't spend effort confirming what you already know or what wouldn't change the decision.

When an assumption rests on what people said, write the grade next to how the sample was recruited (same sentence or same table cell), never in separate sections: "12 of 15 said they would pay: grade D, from owners who agreed to an interview and were likely interested already".

Name **one** riskiest assumption. It is the one the first test addresses.

### 4. Pick the cheapest method that can reach the grade you need

| Method | Best for | Grade it can reach | Typical cost | Watch out for |
|---|---|---|---|---|
| **Existing data analysis** | How many, how often, who | B | Hours–days | Correlation read as cause; definition mismatches |
| **Customer interviews** (past behaviour, specific stories) | Whether the problem exists, how people handle it today | B for past behaviour and problems; D for predictions | 5–10 interviews, 1–2 weeks | Asking "would you use…?"; leading questions |
| **Usability test** | Whether people can use a design | B for usability problems | About 5 users per round finds most major issues | Testing desirability with it; recruiting colleagues |
| **Prototype / concierge / Wizard of Oz** | Whether a solution delivers value before it's built | B | Days–weeks | Novelty and politeness inflate enthusiasm |
| **Fake door / smoke test** | Whether people take a first step toward an offer | B (behaviour, not retention) | Days | Disclose honestly to users who click; measure action, not views |
| **Survey** | Distribution of known attributes across a population | B for facts; D for intent | Days | Intent questions; sampling bias |
| **Technical spike** | Feasibility | B | Days | Spike scope creeping into a build |
| **Financial or cost model** | Viability | C | Hours–days | Hidden assumptions; one-point estimates |
| **Staged rollout with holdout** | Real-world effect when full A/B is impractical | A or B depending on assignment | Weeks | Non-random rollout order makes it B |
| **A/B test** | Causal effect on a metric with enough volume | A | Weeks; needs volume | Underpowered designs → use `experiment-design` |

Rules of choice:
- **Never A/B test what you could learn by watching five users.**
- **Never interview to validate a price or a prediction.** Use behaviour: a fake door, a pre-order, a pilot contract.
- **If the decision is a cheap, reversible two-way door**, skip validation: ship with monitoring and kill criteria.
- **If there isn't the volume for an A/B test**, combine a weaker method with a staged rollout and say the result is grade B.
- **Price, paywall and plan changes:** before testing, check consumer-protection rules in each market and the app store or platform rules on subscriptions, trials, price differences and commissions. Removing a free feature from existing users may need notice.
- **Selling to businesses:** the evidence of demand is a signed pilot, a letter of intent with a price or a paid pre-order, not stated interest. Before testing a price, check price-change and notice clauses in existing contracts, invoicing and tax treatment, and who signs off on the buyer's side: the person who likes the product is often not the one who pays.

### 5. Set the bar before collecting
For each assumption under test, write in advance:
- What result would **support** it, what would **refute** it, and what counts as **unclear**.
- The sample or number of sessions.
- What the team will **do** in each case.

Rules for the bar:
- **Every threshold, in every row of the tests table, states its basis**: break-even, a reference rate or a prior result. A round number or a word like "most" with no basis is not a bar.
- **Freeze the bar before collecting.** If a threshold depends on a model (e.g. break-even), finish the model and write the threshold down before the test starts.
- **Read once, at a planned point.** Fix the sample or the window in advance and read the result at the end. Checking repeatedly and stopping as soon as an interval clears the threshold inflates false results well beyond the nominal 5%. If you must monitor, use a sequential method with corrected bounds. **Extending after an unclear result is another look**: allowed only if planned before launch as a two-stage design with adjusted bounds. Otherwise an unclear result is reported as directional.
- **An explicit unclear band** between support and refute, with what the team does in that case.
- **The denominator is everyone eligible who was exposed**, not only the people who already said yes.
- **Small samples:** with fewer than about 30 units, check that the support and refute thresholds are far enough apart for the sample to tell them apart (their confidence intervals should not overlap). If they overlap, enlarge the sample or say upfront that the result will only be directional.

Criteria set after seeing the results bend to fit them.

### 6. Sequence and stop
- Run the cheapest test of the most important assumption first; a refuted value assumption makes usability tests pointless. In the tests table, that test is row 1. Preparatory work it needs (a break-even model to set its bar, a compliance check) is marked "in parallel" with the test's setup rather than listed ahead of it, and is finished before collection starts.
- **Stop collecting when more evidence wouldn't change the decision.** That's the point to decide, not when certainty arrives. Make this judgement at the planned read, not by watching an interval until it looks good.
- Hand the result to `decision-brief`; record it with `decision-log`.

## Output template

```markdown
# Evidence plan: <decision>
**Outcome:** · **Opportunity:** · **Solution:**

## Assumptions
| # | Assumption | Risk | Importance | Grade today |
|---|---|---|---|---|

## Tests (riskiest first)
| # | Method | Sample / duration | Supports if | Refutes if | Then we… | Owner |
|---|---|---|---|---|---|---|

## What we're not testing, and why
## Decision point: <date or condition>
```

## Anti-patterns

- Defaulting to an A/B test because it feels most rigorous.
- Counting interview enthusiasm as demand.
- Testing the easiest assumption instead of the riskiest.
- Collecting evidence with no pre-set bar, then reading the result as support.
- Researching a decision that is cheap to reverse.

## Sources

Cagan, *Inspired* (2nd ed., 2017) for the four product risks. Bland and Osterwalder, *Testing Business Ideas* (2019) for assumption mapping and test types. Torres, *Continuous Discovery Habits* (2021) for the outcome → opportunity → solution structure and story-based interviewing. Nielsen, "Why you only need to test with 5 users" (2000). Savoia, *The Right It* (2019) for pre-set criteria and pretotyping.
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
