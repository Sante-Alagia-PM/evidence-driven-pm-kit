# References

Every principle in the kit comes from published work or from widely shared practice. This page maps each one to a public source so readers can check it and go deeper. Where a rule is the kit's own synthesis, it says so.

## Sources

- **[Cagan]** Cagan, M. (2017). *Inspired: How to Create Tech Products Customers Love* (2nd ed.). Wiley.
- **[Bland]** Bland, D. J., Osterwalder, A. (2019). *Testing Business Ideas*. Wiley.
- **[Torres]** Torres, T. (2021). *Continuous Discovery Habits*. Product Talk LLC.
- **[Nielsen]** Nielsen, J. (2000). Why you only need to test with 5 users. Nielsen Norman Group.
- **[Savoia]** Savoia, A. (2019). *The Right It*. HarperOne.
- **[KTX]** Kohavi, R., Tang, D., Xu, Y. (2020). *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing*. Cambridge University Press.
- **[Lehr]** Lehr, R. (1992). Sixteen S-squared over D-squared: a relation for crude sample size estimates. *Statistics in Medicine*, 11(8), 1099–1102.
- **[CUPED]** Deng, A., Xu, Y., Kohavi, R., Walker, T. (2013). Improving the sensitivity of online controlled experiments by utilizing pre-experiment data. *WSDM 2013*.
- **[Peeking]** Johari, R., Koomen, P., Pekelis, L., Walsh, D. (2017). Peeking at A/B tests: why it matters, and what to do about it. *KDD 2017*.
- **[SRM]** Fabijan, A., Gupchup, J., Gupta, S., Omhover, J., Qin, W., Vermeer, L., Dmitriev, P. (2019). Diagnosing sample ratio mismatch in online controlled experiments. *KDD 2019*.
- **[Overlap]** Tang, D., Agarwal, A., O'Brien, D., Meyer, M. (2010). Overlapping experiment infrastructure: more, better, faster experimentation. *KDD 2010*.
- **[Surrogate]** Athey, S., Chetty, R., Imbens, G., Kang, H. (2019). The surrogate index: combining short-term proxies to estimate long-term treatment effects. NBER Working Paper 26463.
- **[Kitagawa]** Kitagawa, E. M. (1955). Components of a difference between two rates. *Journal of the American Statistical Association*, 50(272), 1168–1194.
- **[GRADE]** Guyatt, G. H., et al. (2008). GRADE: an emerging consensus on rating quality of evidence and strength of recommendations. *BMJ*, 336, 924–926.
- **[Minto]** Minto, B. *The Pyramid Principle: Logic in Writing and Thinking*. Pearson.
- **[RICE]** McBride, S. RICE: Simple prioritization for product managers. Intercom blog. https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/
- **[LeanUX]** Gothelf, J., Seiden, J. (2013). *Lean UX: Applying Lean Principles to Improve User Experience*. O'Reilly.
- **[Premortem]** Klein, G. (2007). Performing a project premortem. *Harvard Business Review*, September 2007.
- **[Doors]** Bezos, J. (2016). 2015 Letter to Shareholders (Type 1 and Type 2 decisions). Amazon.
- **[ADR]** Nygard, M. (2011). Documenting architecture decisions. Cognitect blog.
- **[WCAG]** W3C (2023). Web Content Accessibility Guidelines (WCAG) 2.2. https://www.w3.org/TR/WCAG22/
- **[CWV]** Google. Web Vitals. https://web.dev/articles/vitals
- **[NNG-placeholders]** Nielsen Norman Group. Placeholders in form fields are harmful. https://www.nngroup.com/articles/form-design-placeholders/
- **[Baymard-forms]** Baymard Institute. Usability testing of inline form validation (https://baymard.com/blog/inline-form-validation); 8 recommendations for creating effective input fields (https://baymard.com/learn/input-fields); Mobile form usability: never use inline labels (https://baymard.com/research-articles/mobile-forms-avoid-inline-labels).
- **[Wroblewski]** Wroblewski, L. Inline validation in web forms. *A List Apart*. https://alistapart.com/article/inline-validation-in-web-forms/
- **[LeadResponse]** Oldroyd, J. B., McElheran, K., Elkington, D. (2011). The short life of online sales leads. *Harvard Business Review*, 89(3), 28.
- **[GDPR]** Regulation (EU) 2016/679, Art. 4(11) and Art. 7; Court of Justice of the EU, case C-673/17 *Planet49* (2019).

## Principle → source

| Principle in the kit | Where | Source |
|---|---|---|
| Four product risks: value, usability, feasibility, viability | evidence-plan | [Cagan] |
| Outcome → opportunity → solution; story-based interviews | evidence-plan | [Torres] |
| Assumption mapping (importance × evidence); test types | evidence-plan | [Bland] |
| About five users per usability round | evidence-plan | [Nielsen] |
| Success and failure criteria set before collecting; pretotyping | evidence-plan | [Savoia], [Bland] |
| Stated intent is weaker evidence than observed behaviour | conventions, evidence-plan, decision-brief | [Torres], [Bland] |
| Method-choice rules ("never A/B test what five users can show you") | evidence-plan | Kit's own synthesis of the sources above |
| Evidence grades A–D; conclusion as strong as its weakest claim | conventions, all skills | Adapted from [GRADE]; the four-level product scale is the kit's own |
| Verdict first, one defensible number, support after | decision-brief | [Minto] |
| One-way vs two-way doors; stronger evidence for irreversible decisions | decision-brief | [Doors] |
| Pre-mortem | decision-brief, red-team-review | [Premortem] |
| North star vs fast metric vs guardrails | metric-tree | [KTX] (overall evaluation criterion, guardrail metrics) |
| A proxy counts only if it predicts the outcome; keep the outcome as guardrail | metric-tree, experiment-design | [Surrogate], [KTX] |
| Rate vs mix decomposition | metric-tree | [Kitagawa] |
| Money impact as a labelled proxy, not cash | metric-tree | Kit's own synthesis of standard business-case practice |
| Hypothesis format "We believe… will result in… we'll know when…" | experiment-design | [LeanUX] |
| Sample size rule of thumb 16·p(1−p)/d² | experiment-design | [Lehr] |
| Variance reduction with pre-experiment data | experiment-design | [CUPED] |
| Same metric definition in every arm; triggered analysis | experiment-design | [KTX] |
| A/A tests, invariant metrics, Twyman's law | experiment-design | [KTX] |
| Sample ratio mismatch checks | experiment-design | [SRM], [KTX] |
| No peeking-driven stopping or ramping | experiment-design | [Peeking], [KTX] |
| Concurrent experiments and interactions | experiment-design | [Overlap], [KTX] |
| Decision criteria fixed before launch | experiment-design | [KTX] |
| Randomization unit and analysis on the same unit | experiment-design | [KTX] |
| Guardrails judged on the confidence interval (non-inferiority) | experiment-design | [KTX]; standard non-inferiority testing |
| Guardrail power from the margin; joint release rule; no post-hoc power | experiment-design | Standard non-inferiority sample-size formula; [Lehr] adapted to the margin |
| Guardrails per randomized unit; conditional rates with treatment-affected denominators are diagnostics | metric-tree, experiment-design | [KTX] (metrics and the randomization unit; selection after assignment) |
| "Unclear" guardrail → separate risk-acceptance decision; no unplanned extension | experiment-design, decision-brief | [KTX], [Peeking]; risk-acceptance wording is the kit's own |
| Probability of success only from a same-event reference class, else "not estimable" + break-even | decision-brief | Kit's own synthesis |
| Evidence grade separate from precision; effect vs mechanism | conventions | Adapted from [GRADE]; the split is the kit's own |
| Delayed metrics reported by start cohort; readout after the longest metric window | metric-tree, experiment-design | [KTX] |
| RICE scoring | opportunity-backlog | [RICE] |
| Confidence derived from evidence grade | opportunity-backlog | Kit's own adaptation of [RICE] with [GRADE] |
| Decision log: never delete, supersede; record rejected options | decision-log | Adapted from [ADR] |
| Inconclusive ≠ no effect; report what the test could detect | decision-log, experiment-design | [KTX] |
| Lens-based red-teaming with concrete failure scenarios | red-team-review | Kit's own synthesis; pre-mortem mode from [Premortem] |
| Agreement among AI-generated reviewers doesn't raise evidence | conventions, red-team-review | Kit's own reasoning: outputs of the same model share its blind spots |
| Funnel heuristics with a stated basis (standard, research, practice, judgement); basis never upgrades the grade for your product | funnel-audit | [WCAG], [CWV], [NNG-placeholders], [Baymard-forms], [Wroblewski], [LeadResponse], [GDPR]; the library and the basis scale are the kit's own |
| Focus step from the gap at the same step between devices or periods, not from absolute losses | funnel-audit | Kit's own synthesis |
| Audit priority = severity × reach × headroom × basis ÷ effort | funnel-audit | Kit's own heuristic, in the spirit of [RICE] |
| Outcome guardrail per visitor when the page change alters who converts | funnel-audit | [KTX] (metrics and the randomization unit) |
