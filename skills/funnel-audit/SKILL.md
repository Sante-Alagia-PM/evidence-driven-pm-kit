---
name: funnel-audit
description: Audits a lead or sign-up funnel (ad, landing page, form, confirmation, first contact) against a fixed library of 48 heuristics, ranks the problems by where the funnel leaks, and routes each one to a fix, a test or validation, flagging fixes that add volume but may cost quality. Use when asked to audit or review a landing page, sign-up flow, quote, demo or trial request form, or "why isn't this page converting", even from screenshots alone. Not for e-commerce product pages or checkout.
license: MIT. Complete terms in LICENSE.txt
---

# Funnel Audit

An audit is a source of hypotheses, not of results. This skill finds what is wrong
with a conversion funnel, says how sure we are that it is wrong, and sends each
problem down the cheapest route: fix it, validate it, or test it.

## When to use

- "Audit our landing page / sign-up flow / lead form."
- "Why isn't this page converting?" with URLs, screenshots or funnel numbers.
- Before a test program on a funnel, to fill the backlog with graded ideas.

Hand-offs: findings go to `opportunity-backlog` to be ranked against other work.
A finding that needs evidence goes to `evidence-plan`, which often picks a usability
test over an A/B test. When a controlled test fits, `experiment-design` plans it.
Guardrails come from `metric-tree`. Rolling out a fix with an unclear quality effect
is a risk-acceptance decision for `decision-brief`.

## Conventions (short form)

- Grades: **A** causal, **B** measured, **C** estimated, **D** assumed. No number without a source and period or an **estimate** label. Rate differences in **pp**.
- "Best practice" is grade D until tested in your context. A heuristic's basis (below) never upgrades a grade.
- A proxy is not an outcome. More leads or sign-ups count only if the outcome per visitor (qualified leads, paid accounts) does not get worse.
- Write in the user's language and translate the template headings. Keep the grade letters (A–D) and the pp unit.
- Missing inputs: ask only for what would change the verdict. Otherwise proceed with a visible placeholder (e.g. `[to confirm]`) and list it as an open question. Never invent a number, an owner or a date.

## Inputs

**Needed** (ask if missing):
- URLs or screenshots of the landing page, every form step and the confirmation page.
  Mobile and desktop if possible; a device not provided is marked "not audited".
- What counts as a conversion, the outcome that follows it (qualified lead, sale,
  paid account), and what happens after submit.

**Recommended** (switches the audit from *qualitative* to *data-weighted*):
- Counts per device for the same period, at least 4 weeks: landing page visitors,
  form starts, conversions. Source and period named.

**Also recommended** (without it, transitions between pages can't be verified):
- A walkthrough made with real clicks, logged out, on each audited device: the page each
  button reaches and what it shows. If you can browse, do it yourself and stop before
  creating an account, submitting data or paying, unless the user asks for it.

**Optional:** field-level drop-off, outcome rate by source, measured speed to first contact.

## The library

`references/heuristics.md` holds 48 heuristics in six zones: **M** measurement,
**A** ad-to-page continuity, **L** landing page, **F** form, **T** confirmation,
**R** response after submit. Each has a pass criterion, a mechanism, the expected
direction of the fix on **volume** and on **quality**, and a **basis**:

| Basis | Meaning | Route |
|---|---|---|
| Standard | Fails a published standard or legal rule, or is a functional bug | Fix: a defect or obligation, no effect claim needed |
| Research | Published usability research, replicated | Fix and monitor, or test if the quality effect is uncertain |
| Practice | Consistent practitioner pattern or observational study | Fix and monitor, or test if the quality effect is uncertain |
| Judgement | Expert opinion only | Validate first, through `evidence-plan` |

Something you notice that no heuristic covers goes under "Unlisted observations"
(at most three, grade D, not ranked).

## Process

### 1. Measurement first
Check zone **M** before anything else. If M-01, M-05 or M-06 fails, the funnel
counts themselves are unreliable: say so in the verdict, put the tracking fix first,
and label every rate below as unreliable. Other **M** failures leave the counts
usable but mean future tests can only be read on the proxy, not the outcome.

### 2. Map the funnel
With data, compute per device: visitor → form start, form start → conversion, and
the drop rate at each step. Then pick the **focus step**: compare each step with the
same step on the other device (or in an earlier period) and take the largest gap in
pp. That is where something is most likely broken.

Two comparisons to avoid:
- **Drop rates across different steps.** A landing page always loses more people than
  a form, because many visitors never meant to convert.
- **Visitors lost in absolute numbers.** The top of the funnel always wins that contest.
  A relative gain at any step moves total conversions by the same proportion, so
  position in the funnel is not a reason to prioritize.

Without data, ask where the team thinks the loss is and label it as their
assumption (grade D).

### 3. Check every heuristic
Per zone and device, mark **Fail**, **Partial**, **Pass**, **N/A** or **Cannot verify**.
- Every Fail or Partial is a finding with two claims, graded separately:
  - **Observation** (what is on the page): grade **B**, with source and date
    (e.g. "sign-up page, mobile screenshot, 3 Dec").
  - **Effect** (fixing it will improve the outcome here): grade **D**, unless a
    reference-class estimate with stated assumptions makes it C, or a test makes it A.
    Standard-basis findings need no effect claim.
- Never mark Fail without something observable: quote the copy, name the element.
- **A transition needs a real click.** What a button leads to (the page reached, the offer,
  plan or coupon carried over) is grade B only when someone clicked it and recorded the
  result. A link read in the source, or an address typed by hand, doesn't count: scripts can
  change the link on load or on click. Without a click, mark it **Cannot verify**, leave it
  out of the ranking and say which click would check it. What a page itself shows stays grade B.
- Screenshots can't show speed, tracking or post-submit messages: mark them
  **Cannot verify** and say what would check them. "It looks slow" is not a finding.
- **Severity:** 3 blocks or misleads (the visitor can't finish, or is told something
  untrue), 2 adds friction or doubt, 1 polish.
- **Effort:** S copy or setting, M design or development within a sprint, L
  cross-team or backend.

### 4. Rank
Priority is a sorting heuristic, not a forecast. Show every factor so anyone can
recompute it:

```
priority = severity weight × status × reach × headroom × basis weight / effort weight × 100
```

| Factor | Values |
|---|---|
| Severity weight | 1 → 1, 2 → 2, 3 → 4 |
| Status | Fail 1, Partial 0.5 |
| Reach | Share of the step's entrants on the affected device (1 for all devices; 1 without data) |
| Headroom | The most a fix could recover. Zones A and L: drop rate visitor → form start on that device. Zone F: drop rate form start → conversion. Zones T and R: 1 − outcome rate per conversion (e.g. 1 − trial → paid) if known, otherwise 1 flagged as an upper bound. Zone M: 1. Without funnel data: 1 |
| Basis weight | Standard 1.0, Research 0.9, Practice 0.7, Judgement 0.4 |
| Effort weight | S 1, M 2, L 4 |

Spreadsheet, factors in B2:G2 with effort weight in G2: `=PRODUCT(B2:F2)/G2*100`.

The weights are the kit's heuristic, like the RICE confidence weights. Measurement
findings go to the top regardless of score. If you disagree with the order the
formula gives, say why; don't reorder silently.

### 5. Route each finding

| Condition (first match) | Route |
|---|---|
| Zone M | **Fix first (measurement)** |
| Volume `+` with quality `-` or `?`, or volume `?` with quality `+` | **Test with an outcome guardrail** → `evidence-plan`, then `experiment-design` if a test fits |
| Basis Judgement | **Validate first** → `evidence-plan` (often five users in a usability test) |
| Basis Standard | **Fix** (defect or obligation) |
| Otherwise | **Fix and monitor**: cheap and reversible, so ship with a before/after read against a comparison period (grade B at best) and a kill criterion on the outcome |

**The guardrail is the outcome per visitor**, not the quality rate among leads.
A change to the page changes who becomes a lead, so "qualified share of leads" can
fall with no harm or hold while harm happens. Use qualified leads per visitor, or
paid accounts per visitor, with a margin agreed with whoever owns the outcome.

### 6. Hypotheses
For the top three findings routed to a test or to validation, write:
```
We believe that <change> on <step, device> will result in <more conversions per visitor>
because <mechanism> (grade D: heuristic, not yet tested here).
We will know when <conversions per visitor> rises without <outcome per visitor> getting worse.
```

## Output template

```markdown
# Funnel audit: <page or flow> · <date>
**Verdict:** <the single highest-leverage fix and its mechanism, one sentence>.
Mode: data-weighted / qualitative · Count reliability: ok / unreliable (<M finding>)
## Funnel map
| Device | Visitors | Form starts | Conversions | Visitor → start | Start → conversion | Source, period |
Focus step: <step, device, gap in pp vs the other device or period>.
## Scorecard
| Zone | Device | Fail | Partial | Pass | Cannot verify | IDs |
## Ranked findings
| # | ID | Device | Observation (grade B, source) | Sev | Status | Reach | Headroom | Basis | Effort | Priority | Vol/Qual | Route |
## Hypotheses (max 3)
## Unlisted observations (max 3, grade D)
## Not audited / cannot verify
| ID or area | Why | What would check it |
## Open questions
```

## Anti-patterns

- Stating an expected uplift ("fixing the form adds 20% leads"). The effect is grade D
  until tested; if asked for a number, give the break-even instead: how much the outcome
  per visitor could fall before the volume gain stops paying.
- Shipping a field removal as a win because sign-ups rose, without the outcome per visitor.
- Ranking by visitors lost in absolute numbers, or comparing drop rates across different steps.
- Marking speed or tracking as failed from a screenshot.
- Reporting a broken path from a link in the source or a typed address, without clicking the button.
- Treating the library's basis as proof for this product.
- Auditing an e-commerce product page or checkout with this library: out of scope.

## Sources

W3C, WCAG 2.2. Google, Web Vitals. Nielsen Norman Group, "Placeholders in Form Fields
Are Harmful". Baymard Institute, inline validation and input field research.
Wroblewski, "Inline Validation in Web Forms" (A List Apart). Oldroyd, McElheran and
Elkington, "The Short Life of Online Sales Leads" (HBR, 2011). EU GDPR Art. 7 and CJEU
C-673/17 *Planet49*. Kohavi, Tang, Xu (2020) for outcome guardrails per unit.
Full list with links: `references/heuristics.md` and `docs/references.md` in the kit repository.

---

© 2026 Sante Alagia · Released under the MIT License (see LICENSE.txt).
