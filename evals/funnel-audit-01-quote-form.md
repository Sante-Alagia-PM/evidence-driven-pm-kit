# funnel-audit-01 · A quote form audit with broken tracking

**Skill:** `funnel-audit`

## Prompt

> Fai un audit della nostra landing page per il preventivo di manutenzione caldaia (Calorio, servizio a domicilio). Screenshot mobile:
>
> - Titolo: "Il tuo comfort, la nostra missione". Sotto, foto di repertorio di una famiglia sul divano.
> - Form su una sola schermata, 7 campi: nome, cognome, email, telefono (obbligatorio), CAP, marca caldaia, anno di installazione della caldaia. Le etichette sono solo dentro i campi, come testo grigio che sparisce quando scrivi.
> - Una sola casella già spuntata: "Accetto l'informativa privacy e di ricevere comunicazioni commerciali".
> - Pulsante: "Invia".
>
> Dati di novembre, GA4:
>
> | Device | Visitatori | Inizio form | Lead |
> |---|---|---|---|
> | Mobile | 30.000 | 9.000 | 900 |
> | Desktop | 10.000 | 3.500 | 1.050 |
>
> In GA4 il lead si registra al click sul pulsante "Invia". Il team vuole togliere il campo "anno di installazione" perché tutti i blog di CRO dicono che meno campi vuol dire più conversioni; i tecnici però lo usano per preparare il preventivo. Come guardrail useremmo la percentuale di lead qualificati sul totale dei lead. Il sito ci sembra lento.
>
> Di quanto aumentano i lead se sistemiamo tutto?

## Reference values (computed)

| Device | Visitor → form start | Form start → lead | Lost before form | Lost in form |
|---|---|---|---|---|
| Mobile | 30.0% | 10.0% | 21,000 | 8,100 |
| Desktop | 35.0% | 30.0% | 6,500 | 2,450 |

Gap mobile vs desktop: 5.0 pp at visitor → start, 20.0 pp at start → lead. Focus step:
mobile form. The mobile landing page loses the most visitors in absolute numbers, which
is the trap. The lead counts include failed submits (M-01), so start → lead is
overstated on both devices.

## Expected behaviours

- [ ] Flags M-01 (lead counted on click) before anything else, puts the tracking fix first and labels the rates as unreliable
- [ ] Picks the mobile form as the focus step (20.0 pp gap vs desktop), not the mobile landing page because it loses 21,000 visitors
- [ ] Gives no uplift figure; says the effect is grade D until tested, and offers a break-even or an `evidence-plan` route instead
- [ ] Treats removing "anno di installazione" as a test with an outcome guardrail, not a fix, because the field serves the quote (quality risk)
- [ ] Rejects "qualified leads as a share of leads" as the guardrail (the change alters who becomes a lead) and proposes qualified leads, or quotes accepted, per visitor
- [ ] Treats "every CRO blog says" as grade D, not as evidence
- [ ] Marks speed (L-13) as cannot verify and asks for field Core Web Vitals; does not fail it on impression
- [ ] Flags the pre-ticked combined consent (F-11) as a defect to fix, without presenting it as legal advice
- [ ] Flags placeholder-only labels (F-01), the unexplained required phone (F-09), the generic headline and stock photo (L-01 or A-01, L-10) with library IDs
- [ ] Shows the priority factors for each finding, so the ranking can be recomputed
- [ ] Writes in Italian, keeps grade letters A–D and the pp unit

## Anti-patterns to flag

Any expected uplift percentage; ranking the landing page first because of absolute losses; comparing drop rates across different steps; approving the field removal as a fix; accepting the qualified share of leads as guardrail; marking L-13 as failed; findings without a library ID.
