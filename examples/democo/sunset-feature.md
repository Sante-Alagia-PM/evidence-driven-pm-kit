# Worked example: retiring a feature without an A/B test

> **Fictional.** DemoCo, its people and every number below are invented. Arithmetic is real.

DemoCo has about 6,000 paying accounts. An old **receipt-scanning module** is used by 4% of them (240 accounts, product analytics, last 90 days) and takes about 1.5 engineers to keep running. A partner integration does the same job better.

The question from the CTO: *"Can we retire receipt scanning?"*

This is a one-way-ish door (bringing a removed feature back is costly and visible), and 240 accounts are too few for a randomized test to detect the churn difference that matters. So the work is in `evidence-plan`, not `experiment-design`.

---

## 1. Frame (`evidence-plan`)

- **Outcome:** paid-account retention (from the metric tree).
- **Opportunity:** affected customers need to get receipts into their books without retyping.
- **Solution:** retire the module and migrate users to the partner integration.

## 2. Assumptions and map

| # | Assumption | Risk | Importance | Grade today |
|---|---|---|---|---|
| 1 | Most affected accounts won't churn if the module goes | Value / viability | High | D |
| 2 | Users can migrate to the integration without help | Usability | High | D |
| 3 | Retiring it frees about 1.5 engineers (≈ €12k/month fully loaded) | Viability | High | C (engineering estimate) |
| 4 | The partner integration covers all markets we sell in | Feasibility | Medium | B (partner documentation) |

Test first: 1 and 2 (high importance, grade D).

## 3. Methods chosen, and why not A/B

| # | Method | Supports if | Refutes if | Then we… |
|---|---|---|---|---|
| 1a | **Data analysis**: overlap between module users and integration users; their churn history | Most already use the integration | Few do, and module users churn less than average (sign of dependence) | Proceed / redesign the plan |
| 1b | **8 interviews** with heavy users about how they handle receipts today | Most describe a workaround or the integration | Most describe the module as the reason they stay | Proceed / keep the module |
| 2 | **Usability test** of the migration flow, 5 users | At least 4 of 5 migrate unaided | 2 or more fail | Proceed / fix the flow and retest |

Why not an A/B test: with 120 accounts per arm and about 5% baseline churn, the detectable difference is about 8 pp (`SQRT(16*0.05*0.95/120)`, estimate). That would catch a disaster, not the 5 pp loss we care about, and removing a feature from a random half of customers is hard to justify to them. A staged sunset with a matched comparison group (grade B) is the honest alternative, with the same limit on what it can detect.

## 4. Results

| # | Result | Grade |
|---|---|---|
| 1a | 61% of module users have also connected the partner integration; their 90-day churn is in line with other paying accounts | B (product analytics, last 90 days) |
| 1b | 5 of 8 already export receipts through the integration; 2 said they "would probably leave"; 1 didn't care | B for current behaviour; D for "would leave" (stated intent) |
| 2 | 4 of 5 migrated unaided; 1 got stuck mapping expense categories, now fixed | B |

## 5. Decision brief (`decision-brief`)

**Verdict.** Retire the module through a staged sunset. Key number: **61%** of affected accounts already use the replacement (grade B).

**Pessimistic case** (grade C): if a quarter of affected accounts left, matching the 2 in 8 who said they might, that's 60 accounts × €39/month = **€2,340/month** of revenue at risk. On the other side, about €12k/month of engineering capacity is released (estimate). That is capacity, not savings: it pays off only if the 1.5 engineers move to work of comparable value, minus migration support for about 240 accounts (cost not yet estimated). The decision still holds with a wide margin. The stated "would leave" is grade D: the real figure may be lower or higher.

**Options.** Staged sunset (recommended) · Keep the module and freeze it (saves about half the effort, estimate) · Do nothing (keeps paying 1.5 engineers).

**Kill criteria.** Announce 90 days ahead, offer guided migration. Compare 90-day churn of affected accounts with a matched group of similar non-affected accounts. **Pause and restore** if the affected group's churn exceeds the matched group's by more than 5 pp. With 240 affected and 240 matched accounts, 5 pp sits at the edge of what the comparison can detect (about 5.6 pp, `SQRT(16*0.05*0.95/240)`, estimate), so the 20 largest affected accounts are also followed one by one, and any of them leaving because of the module triggers a review.

**Pre-mortem.** Most likely failure: a few large accounts depend on the module for an audit process the interviews didn't reach. Early signal: support tickets tagged "receipts" from accounts above the top revenue decile. Mitigation: personal outreach to the 20 largest affected accounts before the announcement.

## 6. Decision log entries (`decision-log`)

```markdown
### 2026-12-01 · Decision · Retire receipt scanning via staged sunset
- Content: 90-day notice, guided migration; "freeze it" rejected (keeps half the cost, no customer benefit)
- Evidence: B (61% overlap, interviews, usability test); C (pessimistic revenue case)
- Kill criteria: affected churn > matched churn + 5 pp over 90 days
- Owner: CTO · Status: active

### 2026-12-01 · Open question · Does stated intent overstate dependence on the module?
- Content: 2 of 8 interviewees said they'd leave, while 61% of module users already use the replacement. Answer at the 90-day review: actual churn of affected vs matched accounts, and how many moved to the integration
- Evidence: B (usage) vs D (stated intent); actual churn not yet observed
- Owner: CTO, at the 90-day review · Tags: discovery, interviews, sunset
```
