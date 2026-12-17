# Contributing

Feedback, bug reports and proposals are welcome.

## Ways to contribute

- **Beta feedback:** try the kit following [TESTING.md](TESTING.md) and open an issue with the *Beta feedback* template.
- **Bug:** a skill triggered wrongly, gave a wrong formula, or contradicted the conventions. Use the *Bug* template.
- **Proposal:** a new skill, lens or template. Open an issue first, so we can agree on scope before you write it.

## Rules for content

- Follow [docs/conventions.md](docs/conventions.md): evidence grades, no number without a source, verdict first, pp for rate differences.
- Examples use **fictional** companies and data only. Never contribute material, numbers or names from an employer or client.
- Keep skills tool-agnostic. Vendors may appear only as interchangeable examples.
- One skill, one job. If a change makes a skill do two things, propose a new skill instead.

## Pull requests

1. Fork, branch, change.
2. Explain in the PR what problem the change solves and how you tested it (paste a short before/after output). If you change a `SKILL.md`, run the matching fixture in [`evals/`](evals/); if you fix a new trap, add a fixture for it.
3. Keep `SKILL.md` front matter valid: `name` matches the folder, `description` says what the skill does and when to use it.
