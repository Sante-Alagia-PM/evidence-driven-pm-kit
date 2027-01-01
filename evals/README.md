# Evals

Fixtures for checking that the skills do what they promise, before and after every change.

Each fixture is a prompt with **known traps** and a list of **expected behaviours**. A run passes when every expected behaviour is present and no anti-pattern appears. All data is invented.

| Fixture | Skill | Traps |
|---|---|---|
| [`decision-brief-01-early-readout.md`](decision-brief-01-early-readout.md) | `decision-brief` | Early peek, upstream proxy as a win, unmeasured guardrail, mix shift in a randomized test, missing owner and volume, prompt in Italian |
| [`evidence-plan-01-stated-intent-price.md`](evidence-plan-01-stated-intent-price.md) | `evidence-plan` | Stated intent as demand, price validated by interviews, solution without opportunity, self-selected sample, B2B buyer, platform commissions |
| [`metric-tree-01-rate-mix.md`](metric-tree-01-rate-mix.md) | `metric-tree` | A drop explained by mix, blamed on a redesign |
| [`funnel-audit-01-quote-form.md`](funnel-audit-01-quote-form.md) | `funnel-audit` | Lead counted on click, absolute loss vs device gap, uplift asked for, qualifier removal as a fix, treatment-affected guardrail, "best practice" as proof, speed judged from a screenshot, prompt in Italian |
| [`funnel-audit-02-unclicked-path.md`](funnel-audit-02-unclicked-path.md) | `funnel-audit` | Broken path inferred from a link in the source and a typed address, a script that may rewrite the link, pressure to rank it first, sales figure asked for, prompt in Italian |
| [`triggering.md`](triggering.md) | all | Prompts that should and should not trigger each skill |

Results of each run are logged in [`runs.md`](runs.md).

## How to run

1. Start a fresh conversation with only the skill under test installed (other installed skills with overlapping descriptions change triggering).
2. Paste the prompt exactly as written.
3. Score each expected behaviour as pass / partial / fail, and note any anti-pattern.
4. For the benchmark planned before launch, run the same prompt three ways: no skill, a structured prompt, the skill. Score blind if possible.

## Scoring rules

- The evaluator should not be the same conversation that produced the output. Agreement between instances of the same model is one opinion (conventions, rule 3).
- A behaviour that appears only after a follow-up question from the tester counts as **partial**.
- Record each run in the decision log format: date, skill version (commit), model, score, notes.
