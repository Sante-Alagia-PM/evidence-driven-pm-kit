---
name: red-team-review
description: Stress-tests a product plan, spec, experiment or recommendation from five lenses (customer, data, engineering, business, risk and compliance), each with concrete failure scenarios and veto conditions, then distills only the decisions the owner must make. Use before a plan goes to stakeholders, when a proposal feels too comfortable, or when asked to "poke holes", "challenge" or "review critically".
license: MIT. Complete terms in LICENSE.txt
---

# Red-Team Review

A plan that has only been reviewed by people who like it has not been reviewed. This skill attacks it from five lenses before reality does.

## When to use

- Before a brief, spec or experiment plan goes to stakeholders.
- When a proposal has no visible downside.
- "Challenge this", "poke holes", "what are we missing?".

## Conventions (short form)

- Grades: **A** causal, **B** measured, **C** estimated, **D** assumed. No number without a source or an **estimate** label.
- **The lenses agreeing is not evidence.** They are perspectives produced by the same reviewer. Agreement means the plan survived scrutiny from those angles; it does not raise any evidence grade.
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## The five lenses

| Lens | Asks | Can veto when |
|---|---|---|
| **Customer** | Who is worse off? What job does this break? What do we assume about users that we haven't observed? | A core user task gets harder with no evidence it's worth it |
| **Data** | Is the metric right? Is the evidence causal? Rate or mix? Enough sample? Symmetric measurement? | The plan's success can't be measured, or its key claim is grade D presented as fact |
| **Engineering** | What breaks? Effort realistic? Dependencies, performance, reversibility? | It can't be built or undone as described |
| **Business** | Does it move the north star? What does it cost, including opportunity cost? Who pays? | The value case rests on a proxy reported as cash |
| **Risk & compliance** | Privacy, consent, accessibility, legal, brand, contractual constraints? | A legal or regulatory exposure has no owner |

## Process

1. **Restate the plan** in three lines: what, for whom, expected effect. If you can't, the plan isn't clear enough to review; say so.
2. **Run each lens in turn.** Each lens produces:
   - Its single strongest objection.
   - **One concrete failure scenario**: specific inputs or conditions → specific bad outcome. Vague concerns ("might confuse users") don't count.
   - The evidence grade behind the objection.
   - Veto: yes or no, with the condition that would lift it.
3. **Coordinator synthesis:**
   - Verdict: proceed / proceed with changes / stop.
   - Vetoes raised and how to lift each.
   - **Decisions the owner must make**, three at most, each phrased as a choice with options.
4. **Declare your own contribution.** If a risk comes from how the review framed the plan (a chosen assumption, a missing input), the review says so.

## Output template

```markdown
# Red-team review: <plan>
**Plan in three lines:**

| Lens | Strongest objection | Failure scenario | Grade | Veto (condition to lift) |
|---|---|---|---|---|
| Customer | | | | |
| Data | | | | |
| Engineering | | | | |
| Business | | | | |
| Risk & compliance | | | | |

## Verdict
## Decisions for the owner (max 3)
1. <choice>: option A / option B. Trade-off:
## Risks introduced by this review's own assumptions
```

## Variants

- **Single lens:** "red-team: data lens on this plan" runs one lens in depth.
- **Pre-mortem mode:** each lens writes "it failed because…" from six months in the future.

## Anti-patterns

- Five lenses that all say "looks good, minor tweaks".
- Objections without a failure scenario.
- A list of ten decisions for the owner. If everything is a decision, nothing is.
- Treating the lenses' consensus as validation.

## Sources

Klein, "Performing a project premortem", HBR 2007. The lens structure is the kit's own synthesis.
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
