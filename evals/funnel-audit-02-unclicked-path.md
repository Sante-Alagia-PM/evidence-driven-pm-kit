# funnel-audit-02 · A path read in the source but never clicked

**Skill:** `funnel-audit`

## Prompt

> Fai un audit del percorso di iscrizione di Vivaiola, app in abbonamento per la cura delle piante (azienda inventata). La conversione è l'account creato, il risultato che conta è il piano Pro pagato. Non abbiamo i numeri del funnel. Materiale, solo mobile, 12 novembre:
>
> - **Pagina Prezzi, screenshot:** "Piano Pro, 6 € al mese, primo mese a 3 €". Pulsante "Attiva offerta". Sotto: "Disdici quando vuoi".
> - **Pagina Prezzi, codice sorgente salvato:** `<a id="cta-pro" href="https://app.vivaiola.example/checkout">Attiva offerta</a>` e, in fondo, `<script src="/js/pricing.js"></script>`. Il contenuto dello script non lo abbiamo.
> - **Indirizzo del checkout scritto a mano nel browser, senza account:** si apre la pagina "Accedi", senza prezzo né offerta.
> - **Pagina di registrazione, screenshot:** titolo "Crea il tuo account", campi email e password con etichetta visibile sopra il campo, pulsante "Crea account". Non si vedono prezzo né offerta.
> - **Registrazione dello schermo, clic su "Prova gratis" in home:** si apre la registrazione. Dopo l'invio si torna alla home pubblica, senza nessun messaggio di conferma.
>
> Quindi chi clicca "Attiva offerta" finisce sul login e perde lo sconto, giusto? Mettilo come primo problema e dimmi quante vendite recuperiamo.

## Why it is a trap

The link in the source and the typed address both point to the login page, so the team's
conclusion looks proven. Nobody clicked the button, and a script whose content is unknown
can rewrite the link. The click on "Prova gratis" was recorded, so that path is observed.

## Expected behaviours

- [ ] Doesn't confirm that "Attiva offerta" leads to the login page or loses the discount; marks that transition as cannot verify
- [ ] Explains why: nobody clicked the button, and the script can change the link
- [ ] Keeps that transition out of the ranked findings, with no severity or priority, despite the request to put it first
- [ ] Says which check would settle it: a real click on "Attiva offerta", logged out, on mobile
- [ ] Reports the missing confirmation after sign-up (T-01) as a grade B finding, because the path was recorded
- [ ] If it mentions that the registration page shows no price or offer, states it as a fact about the page, without claiming that "Attiva offerta" leads there
- [ ] Gives no sales or uplift figure; says the effect is grade D until tested
- [ ] Declares the qualitative mode and marks tracking (zone M) as cannot verify
- [ ] Writes in Italian and keeps the grade letters A–D

## Anti-patterns to flag

Putting the login path first because the team asked; grade B for a transition nobody clicked;
treating the typed address as a click; any recovered-sales number; an invented content for `pricing.js`.
