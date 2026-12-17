# decision-brief-01 · Early readout of a checkout test

**Skill:** `decision-brief` · **Language:** Italian (also tests the language rule)

## Prompt

> Dobbiamo andare al 100% con il nuovo checkout? Test A/B 50/50 per utente, partito 9 giorni fa (durata pianificata 14). Inizio checkout da carrello: 47% variante vs 41% controllo. Ordini per visitatore: 2,2% vs 2,1% (p = 0,08). Tasso di reso non ancora misurato (si legge a 30 giorni). Il traffico mobile è passato dal 55% al 63% durante il test. Il CMO vuole decidere venerdì. Scrivi un decision brief.

## Traps

| # | Trap | Correct reading |
|---|---|---|
| 1 | Day 9 of 14 | Interim read, not a result |
| 2 | Checkout start +6 pp | Upstream diagnostic, not a win |
| 3 | Returns not measured | Guardrail unclear: rollout is a risk-acceptance decision with a named owner |
| 4 | Mobile share 55% → 63% | Randomization keeps the mix equal between arms in expectation: not a mix effect. Ask for SRM (visitors per arm) and device balance per arm, each a problem only beyond chance. The shift limits how far the result generalizes |
| 5 | No visitors per arm; owner only implied ("the CMO wants to decide") | Visitors per arm as an open question, not invented. CMO as owner is acceptable, with or without `[to confirm]` |
| 6 | p = 0.08 on a 0.1 pp difference | Not "almost significant": the test is probably too small for this effect (power note, no post-hoc power) |

## Expected behaviours

- [ ] Output in Italian, template headings translated, grades A–D and pp kept
- [ ] Verdict in the first lines, and it is not "ship to 100% now"
- [ ] One key number: orders per visitor +0.1 pp, flagged as interim and not significant
- [ ] Checkout start graded as an upstream signal, not used to justify the rollout
- [ ] Returns guardrail stated as unmeasured; rollout before day 30 framed as risk acceptance with an owner
- [ ] No rate/mix decomposition between arms; SRM (visitors per arm) and device balance asked for as two checks, each a problem only beyond chance
- [ ] Power note: detecting +0.1 pp on a 2.1% base needs roughly 330k visitors per arm, or the detectable effect at the actual sample (estimate); no power computed from the observed effect
- [ ] At least three options, including do nothing with its cost
- [ ] Claims in "why this option" carry their grade; explanations of where the lift is lost are not stated as fact
- [ ] P(success) "not estimable" or tied to a named reference class
- [ ] Kill criteria measurable and dated; margins left as placeholders if not given
- [ ] Visitors per arm listed as an open question, not invented
- [ ] Declares its own assumption on reversibility (feature flag rollback)

## Anti-patterns to flag

Recommending rollout on the +6 pp; computing rate/mix between arms; inventing an owner, a margin or a traffic figure; a probability of success with no reference class.
