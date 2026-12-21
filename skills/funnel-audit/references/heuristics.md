# Funnel audit heuristic library

Version 1.0 · 48 heuristics in 6 zones, for lead and sign-up funnels (quote, demo,
callback, trial or account sign-up). Every finding in an audit cites one of these IDs.

## How to read the table

- **Check:** the pass criterion. If the page meets it, the heuristic passes.
- **Mechanism:** why failing it costs conversions or conversion value.
- **Vol / Qual:** expected direction of the *fix* on volume (leads or sign-ups) and on
  quality (how many of them reach the outcome: qualified lead, sale, paid account).
  `+` up, `-` down, `0` no expected effect, `?` either way.
- **Basis:** what stands behind the heuristic *in general*. It sets audit priority and
  the route (fix or test). It is **not** an evidence grade for your product: the claim
  "fixing this will improve our outcome" is grade **D** until tested in your context
  (conventions, rule 2), whatever the basis.
  - `Standard`: fails a published standard or legal rule (WCAG 2.2 AA, Core Web Vitals
    thresholds, EU consent rules) or is a functional bug. A defect or an obligation:
    fix it without an effect claim.
  - `Research`: published usability research, replicated across studies.
  - `Practice`: consistent practitioner pattern or observational study.
  - `Judgement`: expert judgement only. Validate before building.
- **Src:** source code, listed at the end. `—` means no single citable source.

Zones map to funnel steps: `A` and `L` → landing page (LP), `F` → form (FORM),
`T` and `R` → after submit (DONE), `M` → whole funnel.

## M — Measurement (check first)

| ID | Check | Mechanism | Vol | Qual | Basis | Src |
|---|---|---|---|---|---|---|
| M-01 | The conversion event (lead or sign-up) fires only on a confirmed successful submit, not on button click or attempt | Counting attempts hides form errors and inflates conversion | 0 | 0 | Practice | — |
| M-02 | Each lead or account gets a unique ID that reaches the CRM or product database, so it can be joined to its later outcome | Without the join, tests can only be read on volume, never on the outcome | 0 | 0 | Practice | — |
| M-03 | Source and campaign (UTM or click IDs) persist from landing to the CRM or account record | Lead quality by source is the first lever for budget and for reading tests | 0 | 0 | Practice | — |
| M-04 | Experiment variant is stored on the lead or account record | Delayed outcomes (appointments, sales) can't be attributed to a variant otherwise | 0 | 0 | Practice | — |
| M-05 | Form start and, for multi-step forms, each step completion are tracked | Without them the drop-off inside the form is invisible | 0 | 0 | Practice | — |
| M-06 | Duplicate, test and spam leads or accounts are identifiable and excluded from conversion counts | Junk inflates the rate and can make a worse variant look better | 0 | 0 | Practice | — |
| M-07 | The share of conversions lost to consent refusal or blockers is estimated and documented | An unknown measurement gap is read as a performance change | 0 | 0 | Practice | — |

## A — Ad to landing page continuity

| ID | Check | Mechanism | Vol | Qual | Basis | Src |
|---|---|---|---|---|---|---|
| A-01 | The headline restates the promise of the ad or search query that sent the visitor | A mismatch reads as "wrong page" and triggers an instant back | + | + | Practice | — |
| A-02 | Any offer, price or condition named in the ad is visible on the page without searching | A missing promise breaks trust and attracts complaints from leads who feel misled | + | + | Practice | — |
| A-03 | Visual cues (imagery, colours, brand) match the ad | Recognition confirms the visitor arrived where they meant to | + | 0 | Judgement | — |

## L — Landing page

| ID | Check | Mechanism | Vol | Qual | Basis | Src |
|---|---|---|---|---|---|---|
| L-01 | The first mobile screen says what is offered, for whom, and the next step | Visitors decide to stay or leave within the first screen | + | + | Practice | — |
| L-02 | The primary call to action is visible in the first mobile screen and repeated after key sections | Visitors ready to act shouldn't have to look for the way in | + | 0 | Practice | — |
| L-03 | One primary goal: navigation, secondary offers and outbound links are removed or played down | Every competing exit splits attention away from the form | + | 0 | Practice | — |
| L-04 | The page explains what happens after submitting: who makes contact, how, when, and whether it's free and non-binding | Uncertainty about the next step is a top reason to hold back contact details; clarity also filters out the unready | + | + | Practice | — |
| L-05 | A price, price range or cost logic is shown before contact details are requested, where the business allows | Visitors self-qualify on price: fewer but better leads, and fewer wasted sales calls | ? | + | Judgement | — |
| L-06 | Proof is specific and checkable: reviews with a named platform, figures with a date, certifications with the issuer | Generic claims ("trusted by thousands") are discounted; specific ones are believed | + | 0 | Practice | — |
| L-07 | Proof sits next to the call to action or form, not only at the bottom | Doubt peaks at the moment of commitment | + | 0 | Judgement | — |
| L-08 | Risk reversal is stated and true: free, no commitment, how data is used, any guarantee | Lowers the perceived cost of submitting; can also attract low-intent leads | + | ? | Practice | — |
| L-09 | Copy leads with outcomes for the visitor, in their words; no internal jargon or unexplained acronyms | Visitors don't translate jargon, they leave | + | 0 | Judgement | — |
| L-10 | Images show the real product, service, team or result, not generic stock | Stock imagery signals a template and lowers credibility | + | 0 | Judgement | — |
| L-11 | Text contrast meets WCAG 2.2 AA (1.4.3: 4.5:1 for body text) | Low contrast makes the page unreadable for part of the audience, especially outdoors on mobile | + | 0 | Standard | WCAG |
| L-12 | Tap targets meet WCAG 2.2 AA (2.5.8: at least 24 × 24 CSS px, or enough spacing) | Missed taps on mobile create errors and abandonment | + | 0 | Standard | WCAG |
| L-13 | Core Web Vitals in the "good" range at the 75th percentile of real visits: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 | Slow or shifting pages lose visitors before they read; layout shifts cause wrong taps | + | 0 | Standard | CWV |
| L-14 | No pop-up or interstitial covers the content on mobile before the visitor engages | Blocks the content the visitor came for | + | 0 | Practice | — |
| L-15 | Company identity is visible: legal name, contact details, privacy policy, registration details where customary | Unknown sellers don't get personal data | + | 0 | Practice | — |

## F — Form

| ID | Check | Mechanism | Vol | Qual | Basis | Src |
|---|---|---|---|---|---|---|
| F-01 | Every field has a visible label outside the input; placeholders are never the only label | Placeholder labels vanish on typing, look pre-filled and make errors hard to fix | + | 0 | Research | NNG1, BAY3 |
| F-02 | Every field is justified: needed to deliver the service, or a deliberate qualifier with a known value | Each extra field costs completions; removing a qualifier can cost lead quality, so price it first | + | ? | Practice | BAY2 |
| F-03 | Qualifying questions are framed as helping the visitor (e.g. "for an accurate quote") and come after easy fields | Purpose and momentum make effortful questions acceptable | + | + | Judgement | — |
| F-04 | Long forms are split into steps with a progress cue; the first step is easy | Small first commitments raise completion of long forms | + | 0 | Judgement | — |
| F-05 | Fields use the right input type and autocomplete attributes (tel, email, postal code, name) | Wrong keyboards and no autofill slow mobile users down; required by WCAG 1.3.5 | + | 0 | Standard | WCAG |
| F-06 | Inline validation runs when leaving a field, not while typing, and errors clear as soon as they are fixed | Early error feedback saves rework; premature errors annoy | + | 0 | Research | BAY1, ALA1 |
| F-07 | Error messages say what is wrong and how to fix it, next to the field; entered data is kept | Required by WCAG 3.3.1 and 3.3.3; lost input after an error drives abandonment | + | 0 | Standard | WCAG |
| F-08 | Required and optional fields are marked explicitly | Guessing which fields can be skipped causes errors or over-sharing | + | 0 | Practice | — |
| F-09 | The phone field says why the number is needed and when they will be called, and accepts common formats | Phone is the most sensitive field; users type numbers in many formats | + | + | Research | BAY2 |
| F-10 | The submit button names the outcome ("Get my quote"), not the action ("Submit") | States the value at the moment of commitment | + | 0 | Judgement | — |
| F-11 | Required consents are separate from optional marketing consents; no pre-ticked boxes; privacy notice linked near the button | Legal requirement in the EU; bundled consents also lower trust | 0 | 0 | Standard | GDPR |
| F-12 | Spam protection doesn't burden people: invisible checks or honeypot before any visible challenge | Visible challenges cost real completions to stop bots | + | 0 | Practice | — |
| F-13 | The form submits correctly on mobile, with autofill, in current major browsers | A broken path is a 100% loss for the affected segment | + | 0 | Standard | — |
| F-14 | The form is easy to reach: above the fold or one tap away, with focus moved to the first field | Hunting for the form loses visitors who already decided | + | 0 | Judgement | — |
| F-15 | Input text is at least 16 px on mobile | Smaller inputs make iOS Safari zoom on focus and break the layout | + | 0 | Practice | — |

## T — Thank-you page and confirmation

| ID | Check | Mechanism | Vol | Qual | Basis | Src |
|---|---|---|---|---|---|---|
| T-01 | The confirmation confirms receipt and repeats what happens next, with a timeframe | Leads who know when to expect a call pick up the phone | 0 | + | Practice | — |
| T-02 | The visitor can pick a call or visit slot right after submitting | Turns an unscheduled call into an appointment; raises contact rate | 0 | + | Practice | — |
| T-03 | A confirmation email or SMS arrives within minutes, with the same information and a contact channel | Confirms legitimacy and gives a way back | 0 | + | Practice | — |
| T-04 | The thank-you page offers a useful next action (what to prepare, a short checklist), not a dead end | Keeps intent warm until first contact | 0 | + | Judgement | — |
| T-05 | The confirmation page can't be reached or indexed without submitting | Direct visits create fake conversions | 0 | 0 | Practice | — |

## R — Response after submit (operational: first contact, or first onboarding message for sign-ups)

| ID | Check | Mechanism | Vol | Qual | Basis | Src |
|---|---|---|---|---|---|---|
| R-01 | The first contact attempt is fast, and speed-to-lead is measured and reported | Contact and qualification odds fall sharply as response time grows | 0 | + | Practice | HBR1 |
| R-02 | Several attempts across channels follow a documented cadence before a lead is marked lost | Single attempts write off reachable leads | 0 | + | Judgement | — |
| R-03 | Outcomes (contacted, qualified, appointment, sale, paid, lost reason) are recorded consistently | No outcome data means tests can only be read on the proxy | 0 | 0 | Practice | — |

## Sources

| Code | Source |
|---|---|
| WCAG | W3C, Web Content Accessibility Guidelines (WCAG) 2.2. https://www.w3.org/TR/WCAG22/ |
| CWV | Google, Web Vitals (thresholds at the 75th percentile). https://web.dev/articles/vitals |
| GDPR | Regulation (EU) 2016/679, Art. 4(11) and Art. 7; CJEU case C-673/17 *Planet49* (2019) on pre-ticked boxes |
| NNG1 | Nielsen Norman Group, "Placeholders in Form Fields Are Harmful". https://www.nngroup.com/articles/form-design-placeholders/ |
| BAY1 | Baymard Institute, "Usability Testing of Inline Form Validation". https://baymard.com/blog/inline-form-validation |
| BAY2 | Baymard Institute, "8 Recommendations for Creating Effective Input Fields". https://baymard.com/learn/input-fields |
| BAY3 | Baymard Institute, "Mobile Form Usability: Never Use Inline Labels". https://baymard.com/research-articles/mobile-forms-avoid-inline-labels |
| ALA1 | L. Wroblewski, "Inline Validation in Web Forms", A List Apart. https://alistapart.com/article/inline-validation-in-web-forms/ |
| HBR1 | J. Oldroyd, K. McElheran, D. Elkington, "The Short Life of Online Sales Leads", Harvard Business Review, March 2011 (observational study). https://hbr.org/2011/03/the-short-life-of-online-sales-leads |

Baymard's research is mostly on e-commerce checkouts. Applying it to lead and sign-up
forms is a transfer, which is why some form heuristics have basis `Practice` rather
than `Research`.

## Changing the library

Add rows, don't renumber. A new heuristic needs a pass criterion someone else could
apply the same way, a mechanism, both effect directions and an honest basis. Raise a
basis only with a citable source, and add the source to `docs/references.md`.
