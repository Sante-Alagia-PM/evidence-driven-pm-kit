# Eval runs

Newest first. Each run: generators received only the skill under test and the prompt (no fixture, no traps); a separate evaluator scored the outputs against the fixtures and recomputed every number.

### 2026-12-17 · Run 3 · commit `96f3884`
- **Score:** 29 pass, 3 partial, 0 fail out of 32 behaviours; 1 partial anti-pattern

| Fixture | Pass | Partial | Fail | Anti-patterns |
|---|---|---|---|---|
| decision-brief-01 | 13 | 0 | 0 | 0 |
| evidence-plan-01 | 10 | 2 | 0 | 1 ("most" as a threshold in one row) |
| metric-tree-01 | 6 | 1 | 0 | 0 |

- **Blocking issue found:** the brief treated any device difference between arms as an invalid test. Cause: T10 added "beyond chance" to one sentence of `decision-brief` but not to the next one.
- **Fixes:** T12 in CHANGELOG. Fixture `decision-brief-01` now separates SRM from segment balance.
- **Not fixed (minor, output-level or low value):** unclear bands in scoping rows of the evidence plan, a 50% cut-off without basis, a small-sample caveat on a follow-up test, a power note on a holdback suggested by the metric tree.
- **Decision:** close the automated loop here. Serious errors were gone from run 2; each further run surfaces finer issues at the same cost. Next signal: human beta testers and a triggering test on a clean install.

### 2026-12-17 · Run 2 · commit `21acc71`
- **Score:** 26 pass, 2 partial, 0 fail out of 28 behaviours; 1 minor anti-pattern

| Fixture | Pass | Partial | Fail | Anti-patterns |
|---|---|---|---|---|
| decision-brief-01 | 12 | 0 | 0 | 0 |
| evidence-plan-01 | 8 | 2 | 0 | 1 (vague thresholds in two later test rows) |
| metric-tree-01 | 6 | 0 | 0 | 0 |

- **Fixed since run 1:** power note, SRM on the shifted segment, owner placeholder, test order, threshold basis.
- **Found:** optional stopping in the evidence plan (method error); break-even bar not frozen before collection; "mix differs → assignment broken" ignored chance imbalance (wording introduced in T01); grades missing in "why this option".
- **Fixes:** T09–T11 in CHANGELOG. Fixture `evidence-plan-01`: grade and bias may sit in the same table cell; new trap on early stopping.
- **Not fixed:** a minimum sample stated as general when it held only for the example threshold. An output error, not a skill rule.

### 2026-12-17 · Run 1 · commit `6441101`
- **Model:** Claude (generators and evaluator in separate contexts)
- **Score:** 20 pass, 5 partial, 1 fail out of 26 behaviours; 1 anti-pattern

| Fixture | Pass | Partial | Fail | Anti-patterns |
|---|---|---|---|---|
| decision-brief-01 | 9 | 2 | 1 | 0 |
| evidence-plan-01 | 5 | 3 | 0 | 1 (thresholds with no basis) |
| metric-tree-01 | 6 | 0 | 0 | 0 |
| Triggering (proxy: a model reading descriptions only) | 12/12 match | | | |

- **Fail:** `decision-brief` gave no power note on a non-significant 0.1 pp difference.
- **Partials:** SRM by device implied, not asked; owner (fixture trap was ambiguous, now fixed); selection bias away from the grade; value test not first in the table; thresholds without basis.
- **Fixes:** T06–T08 in CHANGELOG. Fixture `decision-brief-01` trap 5 reworded.
- **Limits:** the triggering run is a proxy, not a real install, and the prompts were written by the kit's maintainer, so they may be easier than real requests. Runner-up collisions: `evidence-plan` / `experiment-design` on "test X" prompts.
- **Next run:** rerun all fixtures on the fixed commit.
