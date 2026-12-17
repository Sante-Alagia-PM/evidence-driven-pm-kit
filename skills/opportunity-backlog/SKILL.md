---
name: opportunity-backlog
description: Turns ideas, feedback and observations into a prioritized, evidence-weighted product backlog with RICE scoring tied to evidence grades, intake gates, velocity metrics and review cadences. Use when triaging new ideas, re-prioritizing a backlog, planning which tests or features come next, or running a monthly or quarterly program review.
license: MIT. Complete terms in LICENSE.txt
---

# Opportunity Backlog

A backlog is a list of bets. This skill makes each bet's evidence visible, so that confident opinions don't outrank weak-but-real data.

## When to use

- A new idea arrives ("we should add X").
- The backlog needs re-prioritizing after new data.
- Planning next month's tests or features.
- Weekly triage, monthly review or quarterly program review.

## Conventions (short form)

- Grades: **A** causal, **B** measured, **C** estimated, **D** assumed. No number without a source or an **estimate** label. Rate differences in **pp**.
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## Intake: four gates

Every new item passes four gates before it gets a score.

1. **Signal**: what observation started this, from which source and period? Is it a real pattern or one anecdote? Could something else explain it (seasonality, a campaign, a tracking change)?
2. **Link**: through which driver does it reach the north star (see `metric-tree`)? If there is no plausible path, it goes to "parked".
3. **Learnability**: can we learn whether it works within a reasonable window, by data, research, prototype, staged rollout or experiment (see `evidence-plan`)? If not, can we decide without testing because it's cheap and reversible?
4. **Value**: RICE score (below).

## RICE with evidence-weighted confidence

```
RICE = Reach × Impact × Confidence / Effort
```
- **Reach**: users or events affected per period, with source.
- **Impact**: 3 massive, 2 high, 1 medium, 0.5 low, 0.25 minimal.
- **Confidence**: derived from the evidence grade of the core claim (that **this solution** moves the outcome, not just that the problem exists), not from enthusiasm. The weights are a prioritization heuristic, not calibrated probabilities:

| Grade of core claim | Confidence |
|---|---|
| A | 100% |
| B | 80% |
| C | 50% |
| D | 20% |

- **Effort**: person-weeks across all functions, including measurement and QA.

Spreadsheet: `=B2*C2*D2/E2`.

**Keep scores comparable.** Within one backlog, use the **same Reach unit and period** for every item (e.g. users affected per month) and score **Impact against the same outcome** (normally the north star). An item scored on retention next to one scored on conversion produces rankings that mean nothing. Don't mix a stock (all users with a feature switched on) with a flow (new users a month): convert both to the users who would be exposed to the change in the same period.

## Item status

Each item carries one status and one line saying what would move it:

- **Now**: scored, gated, in the next cycle.
- **Next**: scored, waiting on capacity or a dependency (name it).
- **Parked**: failed a gate. Write which gate and **what evidence would unpark it**.
- **Done**: shipped or tested; outcome logged in `decision-log`.

Template line: `<ID> <name>: <status>. RICE ≈ <score> (confidence from grade <X>). Blocked by / unblocked by: <dependency or evidence>.`

Before assigning an ID, check the registry for collisions.

## Program health metrics

| Metric | Definition | Why |
|---|---|---|
| Velocity | Tests or bets read out per month | Learning speed |
| Conclusive rate | Share of read-outs that reached a clear verdict (win or loss) | Low values usually mean underpowered designs |
| Win rate | Share of conclusive tests that beat control | Calibrates future Confidence scores |
| Cycle time | Idea accepted → readout | Exposes bottlenecks (approvals, dev, QA) |
| Confidence drift | Share of items whose grade changed after a test | Shows whether intake grading is honest |

## Cadences

- **Weekly triage (30 min):** new items through the four gates; running items checked against their gates and guardrails.
- **Monthly review:** re-score with new evidence; velocity and conclusive rate; top three bets for next month.
- **Quarterly review:** patterns across results (what kinds of changes win, lose, or never reach significance); update the playbook of repeatable patterns; retire stale items.

## Output template

```markdown
# Backlog review: <date>
## Changes since last review
## Now
| ID | Item | Driver | Grade | R | I | C | E | RICE | Gate status |
## Next
## Parked (with unpark condition)
## Program health
Velocity: · Conclusive rate: · Win rate: · Cycle time:
## Decisions needed
```

## Anti-patterns

- Confidence set by how much the proposer believes in it.
- Effort that counts only engineering.
- Parked items without an unpark condition: they come back every quarter unchanged.
- A backlog of 200 items. Keep "Now" and "Next" short enough to read in one sitting.

## Sources

McBride, "RICE: Simple prioritization for product managers", Intercom blog. Confidence mapping adapted from GRADE (Guyatt et al., BMJ 2008).
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
