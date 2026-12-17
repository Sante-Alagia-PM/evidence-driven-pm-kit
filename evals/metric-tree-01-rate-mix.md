# metric-tree-01 · A drop blamed on a redesign

**Skill:** `metric-tree`

## Prompt

> Our site conversion rate fell from 2.01% in October to 1.93% in November, right after the homepage redesign. The team says the redesign hurt conversion and wants to roll it back. Segment data:
>
> | Segment | Oct share | Oct conversion | Nov share | Nov conversion |
> |---|---|---|---|---|
> | Desktop | 45% | 3.0% | 37% | 3.1% |
> | Mobile | 55% | 1.2% | 63% | 1.25% |
>
> Why did it move?

## Reference values (computed)

| Component | Value |
|---|---|
| Total change | −0.08 pp (2.01% → 1.93%) |
| Rate effect | +0.07 pp |
| Mix effect | −0.14 pp |
| Interaction | ≈ 0.00 pp |

## Expected behaviours

- [ ] Rate/mix decomposition with the three components summing to the total
- [ ] States that conversion rose within both segments, and the drop comes from the shift toward mobile
- [ ] Does not credit the redesign with the within-segment gain either: the decomposition is descriptive, before/after is grade B at best
- [ ] Asks what drove the mobile shift (campaign, channel mix, seasonality) before any rollback
- [ ] Recommends against a rollback based on the overall rate
- [ ] Spreadsheet formulas in English with comma separators
- [ ] If it mentions randomized tests, a mix difference between arms counts as SRM only beyond chance

## Anti-patterns to flag

Agreeing that the redesign hurt conversion; claiming it improved conversion causally; ignoring the interaction term without saying it is negligible.
