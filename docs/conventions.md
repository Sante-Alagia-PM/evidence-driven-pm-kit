# Shared conventions

Every skill in the kit applies these rules. They are repeated in short form inside each `SKILL.md` so that a skill still works when installed alone.

## Evidence grades

| Grade | Meaning | Typical source |
|---|---|---|
| **A: Causal** | A controlled comparison, read out after a clean window, for the effect on the metric it measured | Randomized experiment; well-run holdout |
| **B: Measured** | Observed in data with a named source and period, but not causal | Dashboard, cohort query, before/after with a comparison group |
| **C: Estimated** | Derived by a model, benchmark or calculation whose assumptions are stated | Sizing model, reference-class estimate, back-of-envelope |
| **D: Assumed** | Belief without data | Opinion, anecdote, "best practice", a competitor doing it |

Rules:

1. A conclusion is only as strong as its weakest decision-critical claim.
2. "Best practice" is grade D until it is tested in your context.
3. Agreement among reviewers, human or AI, does not upgrade a grade. Several instances of the same model agreeing is one opinion.
4. A grade-B finding from a single short window is reported with its window, not as a trend.
5. What people say they will do (interviews, surveys about intent) is grade D. What they did, observed in data, sessions or interviews about specific past events, is grade B.
6. The grade says how the evidence was produced, not how precise it is. A randomized result whose interval includes zero is grade A **and inconclusive**: report the interval next to the grade.
7. A test result is grade A for the effect it measured, not for the explanation of why. A mechanism ("users had lower intent") stays C or D until tested.

## Numbers

- Every number has a source and a period, or is labelled **estimate** with its assumptions.
- Differences between rates are in **percentage points (pp)**. Relative changes are labelled **relative**.
- Ranges beat point estimates when the uncertainty is real.
- Spreadsheet formulas are written in English with comma separators, e.g. `=SUMPRODUCT(B2:B5,C2:C5)`.

## Structure of any recommendation

1. Verdict in one sentence.
2. The single number that best defends it, with grade.
3. Supporting evidence, strongest first.
4. Risks, what would change the verdict, and who owns each risk.

## Rate vs mix

Decompose a rate change into rate, mix and interaction only for comparisons over time or between groups that were not randomized. Between the arms of a randomized test the mix is equal in expectation; a mix difference between arms beyond chance (SRM test) is a sample ratio mismatch to investigate, not a mix effect.

## Missing inputs

Ask only for what would change the verdict. For everything else, proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date to fill a gap.

## Language

Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit so that outputs stay comparable across languages.

## Ownership of risk

When an analytical choice (a window, a filter, a model assumption) creates a risk, name who made the choice. If the assistant made it, the assistant says so.
