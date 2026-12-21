# Evidence-Driven PM Kit

Claude skills for product managers who decide under uncertainty, with whatever evidence they can get.

Most PM tooling produces artifacts: specs, roadmaps, sprint plans. This kit works on the step before the artifact, the decision. It helps you name the riskiest assumption, pick the cheapest way to test it (often an interview, a usability session or a data query, sometimes an experiment), define metrics that can't be gamed by accident, and write recommendations a skeptical leader can check.

## Skills

| Skill | Use it when you need to… |
|---|---|
| [`evidence-plan`](skills/evidence-plan/SKILL.md) | Turn a hunch into a plan: map assumptions across value, usability, feasibility and viability, and choose the cheapest method that can answer each one |
| [`decision-brief`](skills/decision-brief/SKILL.md) | Turn a question ("should we ship X?") into a verdict-first recommendation with graded evidence, options, risks and kill criteria |
| [`metric-tree`](skills/metric-tree/SKILL.md) | Define the outcome, the fast reading metric and the guardrails, and diagnose a metric that moved |
| [`opportunity-backlog`](skills/opportunity-backlog/SKILL.md) | Turn ideas into a prioritized, evidence-weighted backlog and run review cadences |
| [`experiment-design`](skills/experiment-design/SKILL.md) | When a controlled test is the right method: check power, set pre-launch gates and a release rule |
| [`decision-log`](skills/decision-log/SKILL.md) | Record decisions, outcomes (losses and inconclusive results included), learnings and pitfalls so they survive team changes |
| [`red-team-review`](skills/red-team-review/SKILL.md) | Stress-test a plan from five lenses before it reaches stakeholders |
| [`funnel-audit`](skills/funnel-audit/SKILL.md) | Audit a lead or sign-up funnel against 48 heuristics, rank problems by where the funnel leaks, and route each to a fix, a test or validation |

## How they fit together

```
                 metric-tree: what "better" means
                              │
idea ──► opportunity-backlog ──► evidence-plan ──┬──► research, data, prototypes, staged rollout ──┐
              ▲                                  └──► experiment-design (when an A/B test fits) ────┤
              │                                                                                    ▼
 funnel-audit: problems found in a funnel                          decision-brief ──► decision-log
                         red-team-review can challenge any step
```

Each skill works on its own. Together they share one set of conventions (see [`docs/conventions.md`](docs/conventions.md)):

- **Evidence grades A–D** on every claim that matters. What people did beats what they say they'll do.
- **No number without a source.** Estimates are labelled as estimates.
- **Verdict first**, then support.
- **Percentage points (pp)** for differences between rates.
- **A proxy is not an outcome.** Moving an upstream metric counts only if the outcome does not get worse.

Every principle is mapped to a public source in [`docs/references.md`](docs/references.md): product discovery (Cagan, Torres, Bland and Osterwalder), experimentation practice (Kohavi, Tang and Xu), evidence grading (GRADE), communication (Minto), prioritization (RICE) and decision records.

## Worked examples

[`examples/democo/`](examples/democo/) follows three decisions at DemoCo, a fictional B2B SaaS for small-business invoicing:

1. **Retiring a feature**: data, interviews and a usability test, then a staged sunset. No A/B test, because there aren't enough accounts for one.
2. **Adding an onboarding checklist**: a power check, a controlled experiment, a red-team review and the readout.
3. **Auditing the trial sign-up page**: a heuristic audit weighted by funnel data. Cheap fixes ship with monitoring, one change becomes a test with an outcome guardrail, one goes to a usability check.

[`examples/fronda/dry-run.md`](examples/fronda/dry-run.md) runs all seven skills on a consumer subscription app (plant care, freemium, Italy and Spain), from metric tree to decision log, and lists the gaps that the run exposed and how they were fixed.

All data is invented.

## Evals

[`evals/`](evals/) holds test fixtures with known traps and the behaviours each skill must show, plus a set of prompts for checking when each skill triggers. Run them before and after any change to a `SKILL.md`.

## Install

- **Claude Code:** copy any folder under `skills/` into `~/.claude/skills/` (personal) or `.claude/skills/` (project).
- **Claude apps:** zip a single skill folder (with `SKILL.md` at its top level) and upload it where your plan supports custom skills.
- **Other agents:** each `SKILL.md` is plain Markdown with YAML front matter and can be used as a system prompt section.

## Status: beta

The kit is in public beta: the method has been through an external review and three eval runs, but not yet through many real teams. If you try it, [TESTING.md](TESTING.md) has short tasks and five feedback questions. Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## What this kit is not

- Not a replacement for talking to customers. It helps you decide what to ask and how much to trust the answers.
- Not a statistics package. Sample-size formulas are rules of thumb for planning conversations; use a proper calculator before committing to a test duration.
- Not a replacement for legal review or finance sign-off.
- Not tied to a vendor. Tools are mentioned only as interchangeable examples.

## License

MIT. See [LICENSE](LICENSE).

All examples use fictional companies and data. Any resemblance to a real organization is coincidental.
