---
name: decision-log
description: Keeps a durable, searchable log of product decisions, outcomes (including losses and inconclusive results), learnings, pitfalls and open questions, so context survives team changes. Use when closing a test or a decision, when someone asks "have we tried this before?", "why did we drop X?" or "what did we decide about Y?", or when a lesson risks being forgotten.
license: MIT. Complete terms in LICENSE.txt
---

# Decision Log

Teams remember their wins and forget everything else. The losses, the inconclusive results, the reasons an idea was dropped and the measurement traps are what stop the next person from repeating them. This skill captures them in a form that can be searched later.

## When to use

- A test or analysis has been read out.
- A decision was made, especially one with a non-obvious reason.
- Someone hit a measurement or tooling trap.
- Questions like "did we test this?", "why did we stop doing X?", "what did we decide?".

## Conventions (short form)

- Grades: **A** causal, **B** measured, **C** estimated, **D** assumed. No number without a source and period. Rate differences in **pp**.
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## Entry types

| Type | Captures | Example |
|---|---|---|
| **Decision** | What was decided, by whom, why, and what was rejected | "Kept the 14-day trial; 30-day option rejected because…" |
| **Outcome** | The result of a test or launch: win, loss or inconclusive | "Inconclusive at the sample available; detectable effect was 3.1 pp" |
| **Learning** | A generalizable insight, with the evidence behind it | "An annual-plan discount badge didn't change plan mix" |
| **Pitfall** | A measurement, tooling or process trap | "Sample ratio mismatch traced to a redirect that dropped users in one arm" |
| **Open question** | Something unresolved that future work should answer | "Does activation predict paid equally across plans?" |

## Entry format

Store entries in one Markdown file (e.g. `decision-log.md`) in the repository or project space the team already uses, newest first. If you can't write to that file in this session, return the entry ready to paste and say plainly that it was not saved. Don't conclude that a past decision doesn't exist from a search you couldn't complete.

```markdown
### <YYYY-MM-DD> · <Type> · <short title>
- **Context:** <one line: what was going on>
- **Content:** <the decision / result / learning / trap, max 3 lines>
- **Evidence:** <grade> — <source, period, numbers>
- **Owner:** <who decided or found it>
- **Links:** <experiment ID, brief, dashboard>
- **Tags:** <area, metric, surface>
- **Status:** active / superseded by <date + title>
```

## Rules

1. **Losses and inconclusive results are first-class entries.** Record what the test could detect, so nobody later reads "no effect" into "not detectable".
2. **Record the rejected options** and why. That is usually what people ask about six months later.
3. **Never delete; supersede.** When a decision changes, mark the old entry superseded and link the new one.
4. **One fact per entry.** If you need "and also", write two entries.
5. **Write the evidence grade.** A learning from a grade-B observation is a hypothesis for the next test, not a rule.
6. **Keep sensitive content out** (personal data, legal matters, individual performance). Log that a decision exists and where the restricted record lives.

## Retrieval

When asked "have we tried X?":
1. Search the log by tags and keywords, including synonyms.
2. Answer with the matching entries, newest first, with their status and grade.
3. If entries conflict, show both and say which is current.
4. If nothing matches, say so plainly and suggest logging the question as an **Open question**.

## Closing ritual (after every readout)

Write at least: one **Outcome**, one **Decision** (what happens next), and any **Pitfall** found during setup or analysis. Five minutes now saves a repeated test later.

## Sources

Nygard, "Documenting architecture decisions" (2011), adapted from architecture to product decisions. Kohavi, Tang, Xu (2020) on reporting inconclusive results.
Full list and principle-by-principle mapping: `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
