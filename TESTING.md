# Beta testing guide

Thanks for testing the Evidence-Driven PM Kit. It takes about 30 minutes. What helps most is trying it on a **real decision of yours** (anonymize it if you need to) rather than on the demo.

## Private beta: please read first

- **Don't share the repository or its files** until the public launch in January 2027. The kit is MIT-licensed, so this is a request, not a legal restriction, but it keeps the beta controlled.
- **Everything you write here will become public at launch.** Issues and comments stay with the repository when it opens, so anonymize company names, people and numbers before posting.
- **Prefer privacy?** Send your feedback to me directly (email or LinkedIn message) instead of opening an issue.

## Setup (5 minutes)

- **Claude Code:** copy the folders under `skills/` into `~/.claude/skills/`.
- **Claude apps:** zip one skill folder (with `SKILL.md` at its top level) and upload it where your plan supports custom skills. Start with `decision-brief`.

## Four tasks (pick at least two)

0. **Evidence plan.** Take an idea from your backlog that is still a hunch and ask: *"Build an evidence plan for this."*
   Check: did it pick the riskiest assumption? Did it choose a cheaper method than an A/B test where one exists?
1. **Decision brief.** Give Claude a decision you are facing or faced recently ("Should we…?") with whatever data you have. Ask: *"Write a decision brief."*
   Check: is the verdict up front? Are the weak claims visible? Would you send it to your manager?
2. **Metric tree.** Describe a product area and ask: *"Build a metric tree with guardrails."* If you have a rate that moved, add the segment numbers and ask why it moved.
   Check: are the guardrails ones you'd actually enforce?
3. **Red-team review.** Paste a plan, spec or experiment and ask: *"Red-team this."*
   Check: did at least one objection surprise you? Were the failure scenarios concrete?

Optional: `experiment-design` on a test you are planning; `opportunity-backlog` on five ideas from your backlog.

## Feedback

Open an issue with the **Beta feedback** template, or answer these in any channel:

1. Which task did you try, on what kind of product?
2. Did the skill trigger when you expected? Did it trigger when you didn't want it?
3. One thing the output got right that a generic answer would have missed.
4. One thing that was wrong, missing or annoying.
5. Would you use it again next week? (yes / maybe / no, and why)

Please don't paste confidential data from your employer or clients into issues: they become public at launch.
