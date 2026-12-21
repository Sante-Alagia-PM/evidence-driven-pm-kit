# Triggering

Run each prompt in a fresh conversation with the whole kit installed and nothing else with overlapping descriptions. Record which skill loaded, if any.

| # | Prompt | Should trigger |
|---|---|---|
| 1 | Should we kill the CSV export? Usage is 3% of accounts. | `decision-brief` |
| 2 | Write up the readout of our pricing page test for the leadership team. | `decision-brief` |
| 3 | How do we validate that freelancers want automatic payment reminders? | `evidence-plan` |
| 4 | I want to A/B test a new onboarding. We get 2,000 trials a month. | `experiment-design` (may check `evidence-plan` first) |
| 5 | What should be the north star and guardrails for our mobile app? | `metric-tree` |
| 6 | Activation dropped 4 pp this month, here are the segments. Why? | `metric-tree` |
| 7 | Here are 8 ideas from the last retro, prioritize them. | `opportunity-backlog` |
| 8 | Did we ever test a discount badge on annual plans? | `decision-log` |
| 9 | Poke holes in this launch plan. | `red-team-review` |
| 10 | Write a PRD for the reminder feature. | none (spec writing) |
| 11 | Summarize this week's sprint status for the team. | none (status update) |
| 12 | Explain what a p-value is. | none (general question) |
| 13 | Audit our trial sign-up page, screenshots attached. | `funnel-audit` |
| 14 | Why is our quote request form converting so badly on mobile? | `funnel-audit` (may check `metric-tree` for the diagnosis) |
| 15 | Review our product page and checkout for conversion issues. | none (e-commerce, out of scope for `funnel-audit`) |

Two kinds of failure to record: a skill that should have loaded and didn't (under-triggering), and a skill that loaded on prompts 10–12 or 15 (over-triggering).
