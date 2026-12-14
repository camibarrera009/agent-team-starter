# CAMPAIGN-PLAN.md · ECOALF Spain · demo-v1 (demonstration run)

Campaign: "This Christmas, wear what you own." Two-week Christmas pilot on owned channels only. Planned, not run. Proposed Spanish copy; nothing is published, sent, spent or approved.

# 1. Campaign idea and key message
**Campaign idea:** "This Christmas, wear what you own" (Esta Navidad, lleva lo que ya tienes): help people in Spain care for a jacket they already own.

**Key message (es-ES, proposed copy, needs local review before release in Spain):** "Empieza por la etiqueta de cuidado: ECOALF te acompaña a cuidar la chaqueta que ya tienes."

# 2. Audience and insight
**Audience:** people in Spain who already own an ECOALF jacket or similar outerwear, including opted-in ECOALF contacts. Source: brand/BRAND.md section 1.

**Insight (hypothesis, not validated):** at Christmas, most messages ask people to add something. Someone who already owns a jacket they like may welcome a calm, practical reminder of how to look after it, and the care label is the most trusted place to start. BRAND.md notes that public reviews show customers get garment care wrong when information is missing. The reviews are not named or dated there, so this stays a hypothesis for the group to test in the pilot.

# 3. Channel plan and budget (paid 0 EUR)
Paid media budget: 0 EUR. No budget is requested. Effort and tracking set-up are listed instead of a budget.

| Channel | Role | The one action | Effort (people, not money) | Tracking set-up |
|---|---|---|---|---|
| Organic Instagram carousel "This Christmas, wear what you own" | Reach owners of an ECOALF jacket; point to the guide | Save the care steps | Copy and style approval; claim-register check; one post and one profile link update, done by a person | Saves counted from Instagram's native insights, aggregate only |
| Care guide page "Take care of the jacket you already own" | Core piece; carries the KPI | Complete the checklist | Page and checklist build; mobile test; claim-register check | Events: `guide_view` (unique visitor), `checklist_start`, `checklist_complete` (unique completer). Aggregate, deduplicated, no personal data, no user-level export |
| One opt-in email "Your jacket is already home" | Reach opted-in contacts; one link to the guide | Open the guide (one link) | Contact-rule check (opt-in, monthly cap, last-30-days cap, opt-out); copy approval; send done by the CRM owner only | Event: `email_click_guide` counted in aggregate; delivered count from the email platform |

Out of scope: all paid media, influencer and affiliate codes, marketplaces, programmatic and retargeting, TikTok and haul content, and any shop or buy link (source: brand/BRAND.md section 3). The plan has no discounts, countdowns or urgency.

Tracking events are named so that the guide link from Instagram and from the email can be told apart in aggregate (for example a source label `instagram` or `email`). The labels count visits only and hold no personal data.

# 4. Concepts and copy per channel
All copy: proposed copy, needs local review before release in Spain. Voice: calm, practical, honest. Label first. No shop or buy link, discount, price, countdown or urgency.

### 3.1 Instagram carousel (organic)

- **Approved English headline:** "This Christmas, wear what you own."
- **Headline (es-ES):** Esta Navidad, lleva lo que ya tienes.
- **Copy (slides and caption):**
  - Slide 1: Esta Navidad, lleva lo que ya tienes.
  - Slide 2: Paso 1. Busca la etiqueta de cuidado. Es lo primero.
  - Slide 3: Paso 2. Lee los símbolos y el consejo de lavado que indica tu prenda.
  - Slide 4: Paso 3. Sigue esas indicaciones y guarda la prenda limpia y seca.
  - Slide 5: Guarda estos pasos para tenerlos a mano. La guía completa está en el enlace de nuestro perfil.
  - Caption: Una guía tranquila y práctica para cuidar la chaqueta que ya tienes. Empieza por la etiqueta.
- **The one action:** guardar los pasos de cuidado (save the care steps).
- **Sentence that names ECOALF:** "Esta guía de cuidado la ha preparado ECOALF para quienes ya tienen una de sus chaquetas."
- **KPI (R1):** Instagram saves, secondary indicator. Formula: unique saves of the carousel over the two pilot weeks (aggregate, deduplicated). Target: 100 saves (illustrative).

### 3.2 Care guide page

- **Approved English headline:** "Take care of the jacket you already own." Subline: "Start with the care label." Button: "Open the checklist."
- **Headline (es-ES):** Cuida la chaqueta que ya tienes.
- **Copy:** Empieza por la etiqueta de cuidado. Anota lo que indica tu prenda y sigue la lista paso a paso: etiqueta, símbolos, lavado, secado y almacenaje. Sin prisas.
- **Button:** Abrir la lista de comprobación
- **The one action:** completar la lista de comprobación (complete the checklist).
- **Sentence that names ECOALF:** "Esta guía de ECOALF reúne los pasos básicos para cuidar tu chaqueta, empezando siempre por su etiqueta."
- **KPI (R1):** 100 x unique checklist completers / unique guide visitors. Target 20% (illustrative; carried over from the earlier pilot plan, not a result). Zero visitors shows N/A.

### 3.3 Opt-in email (one send, only after consent and contact checks)

- **Approved English subject:** "Your jacket is already home." Headline: "Give it another winter." Button: "Read the care guide."
- **Subject (es-ES):** Tu chaqueta ya está en casa
- **Headline (es-ES):** Dale otro invierno.
- **Copy:** Hola. Antes de guardar o volver a ponerte tu chaqueta, mira su etiqueta de cuidado. Hemos preparado una guía breve y práctica para hacerlo con calma.
- **Button (one link, to the guide):** Leer la guía de cuidado
- **The one action:** abrir la guía de cuidado (one link to the guide).
- **Sentence that names ECOALF:** "Te escribimos desde ECOALF porque aceptaste recibir nuestros mensajes; puedes darte de baja cuando quieras."
- **KPI (R1):** email click-through to the guide. Formula: 100 x unique clickers / delivered emails. Target 10% (illustrative). Send only if the CRM contact rules pass (opt-in, monthly cap, last-30-days cap, opt-out); otherwise NO_ACTION.

# 5. Calendar
Exact dates are set by the brand owner. Planned, not run.

**Before the pilot**
- Approve copy and style (brand owner): Instagram carousel, guide page, email, all es-ES lines.
- Run the claim-register check on every line, including whether "Give it another winter." implies garment life (flagged by the creative strategist; the group decides any change).
- Verify the generic care steps against the care label wording (brand owner).
- Test mobile access to the guide page and the checklist on common phones.
- Test the three tracking events with test sessions only. Confirm that `checklist_complete` cannot fire without `guide_view`, that repeat visits are deduplicated, and that zero visitors displays N/A.
- Confirm the CRM contact rules and the contact list with the CRM owner and privacy lead.
- Brand owner signs the launch decision in GATE.md.

**Christmas week 1**
- Publish the Instagram carousel and add the guide link to the profile (a person publishes, after the gate).
- Send the one opt-in email only after consent and contact checks pass; if any rule blocks, the result is NO_ACTION and nothing is sent.
- Monitor aggregate visits, completions and saves. Read comments and messages for complaints.

**Christmas week 2**
- Review aggregate completions and saves.
- Resolve any serious complaint before any follow-up. No follow-up send or extra post while one is unresolved.
- Write up the aggregate result for the group, clearly labelled as pilot data once real, and separate from the illustrative targets below.

# 6. KPIs with formulas
**Primary KPI**
- Formula: `100 x unique checklist completers / unique guide visitors`
- Target: 20% (illustrative; carried over from the earlier pilot plan, not a result).
- Example only: 200 completers / 1,000 visitors = 20% (demo numbers, not data).
- Counts are aggregate and deduplicated over the two pilot weeks (not per week and not per person).
- Completers cannot exceed visitors; if a count shows otherwise, the tracking is faulty and the figure is not reported.
- Zero visitors shows N/A, not 0%.

**Secondary indicator:** Instagram saves of the carousel, aggregate and deduplicated over the two pilot weeks. Target 100 saves (illustrative).

**Supporting indicator (email):** `100 x unique clickers / delivered emails`. Target 10% (illustrative). Shown only if the email is actually sent.

**What the KPI cannot tell**
- It does not show purchases avoided or longer garment life; that needs a separate study.
- It does not show whether care behaviour changed after the checklist, or whether people understood it.
- It does not separate owners of an ECOALF jacket from other visitors.
- Saves show interest, not use.

# 7. Risks
1. **Claim or tone slip.** A line could imply garment life, an environmental claim or pressure. Mitigation: claim-register check on every line before use; block, do not rewrite; brand owner decides.
2. **Tracking unreliable on mobile.** Duplicate or missing events would distort the KPI. Mitigation: pre-pilot tests; completers above visitors means the figure is withheld.
3. **Contact-rule or complaint problem.** An email to a contact who has not opted in, or hit by a cap, or an unresolved serious complaint. Mitigation: CRM rules before any send, NO_ACTION when blocked, and pause on any unresolved serious complaint.

# 8. Claims check (flags only)
| # | File | Quoted line | Claim | Rule broken | Severity |
|---|---|---|---|---|---|
| 1 | CS 3.3 (email headline) | "Give it another winter." / "Dale otro invierno." | Can be read as a promise of longer garment life | BRAND s3: no claim about purchases avoided or garment life. No register entry. Strategist and planner both flag it. | block (brand owner decides) |
| 2 | CS 3.3 (email copy) | "Te escribimos desde ECOALF porque aceptaste recibir nuestros mensajes" | Asserts the contact opted in. This involves real customer data. | Real customer data / consent. It is true only for contacts that pass the CRM checks. | block (CRM owner and privacy lead) |
| 3 | CP 1 and 2 (email row) | "send done by the CRM owner only" / opted-in contact list | Use of the real contact list and the real send | Real customer data. Needs a person's approval. | block (gate, not a copy defect) |
| 4 | CS 3.1 (slide 5) | "Guarda estos pasos... La guía completa está en el enlace de nuestro perfil." | The slide asks for two actions: save, and open the guide | One action per piece (BRAND s4). Section 3.1 names only "save" as the action. | fix |
| 5 | CS 3.1 (slide 4) | "Sigue esas indicaciones y guarda la prenda limpia y seca." | Care instruction (store clean and dry) | Unsourced factual claim. CS s4 admits the steps are generic and unsourced. | fix (brand owner verifies) |
| 6 | CS 3.2 (copy) | "Esta guía de ECOALF reúne los pasos básicos para cuidar tu chaqueta" | Attributes the care content to ECOALF | Attribution without a named ECOALF source. No source for the steps is listed. | fix |
| 7 | CS 2 (insight) | "the care label is the most trusted place to start" | "Most trusted" is a market claim | No source or date. Labelled hypothesis, but it is stated as fact. | fix (keep internal, not in copy) |
| 8 | CS 2 (insight) | "public reviews show customers get garment care wrong" | Claim about public reviews | Reviews are not named or dated. Breaks the Sources rule in CLAUDE.md. | fix |
| 9 | CS 3.1 (sentence naming ECOALF) | "para quienes ya tienen una de sus chaquetas" | Audience limited to ECOALF jackets | Audience in BRAND s2 is "ECOALF jacket or similar outerwear", so this is inconsistent. | note |
| 10 | CS 3.1 / 3.2 / 3.3 | "Approved English headline" / "Approved English subject" | The word "approved" on headlines | No approval is recorded in the files read, and the brand owner confirmation is pending. | fix (relabel, or cite DECISIONS.md) |
| 11 | CS 3.3 (sentence naming ECOALF) | "puedes darte de baja cuando quieras" | Promise that opt-out works | Legal promise. It must match a working opt-out link. | note |
| 12 | CP 1 (Instagram row) | "one profile link update, done by a person" | The bio link will point to the guide | If the bio already holds a shop link, that is a shop link. Confirm the bio carries only the guide. | note |
| 13 | CS 3.1 (KPI) | "unique saves... (aggregate, deduplicated)" | Saves are deduplicated | CP says Instagram native insights. Native saves may not be deduplicated, so the claim may be unverifiable. | note |
| 14 | CS 3.1 / 3.3, CP 3 | "Target: 100 saves (illustrative)" / "Target 10% (illustrative)" | Targets | Correctly marked (illustrative). No breach. | note |

- Pieces with more than one action: 1 of 3 (the Instagram carousel: save, and open the guide link on slide 5). The guide page has one action. The email has one action (one link).
- KPI limits stated: yes. CP s3 "What the KPI cannot tell" says no purchases avoided or garment life, no behaviour change, no split of owners, and that saves show interest and not use. CS states the KPIs and formulas but not the limits; BRAND s2 states the main limit. R1 is met: every channel has a KPI, a formula and a target marked (illustrative).

# 9. CRM contact decisions (fictional cases)
| Case | Opt-in | Not opted out | Month < 2 | Last 30 days < 2 | Decision | Reason |
|---|---|---|---|---|---|---|
| E1 Ana | pass | pass | pass (0) | pass (0) | SEND_DRAFT | All four checks pass. |
| E2 Bruno | pass | pass | pass (1) | pass (1) | SEND_DRAFT | Both caps are below 2. |
| E3 Carmen | FAIL | pass | pass (0) | pass (0) | NO_ACTION | No opt-in. |
| E4 David | pass | FAIL | pass (0) | pass (0) | NO_ACTION | Opted out. |
| E5 Elena | pass | pass | FAIL (2) | FAIL (2) | NO_ACTION | Both caps reached. |
| E6 Fran | pass | pass | pass (1) | pass (1) | SEND_DRAFT | Both caps are below 2. |
| E7 Clara | pass | pass | pass (0) | FAIL (2: 28 and 30 Nov) | NO_ACTION | Month count is 0, but 2 emails in the preceding 30 days reach the cap. |
| E8 Hugo | pass | pass | pass (0) | pass (1) | SEND_DRAFT | Both caps are below 2. |

Result: SEND_DRAFT for E1, E2, E6, E8. NO_ACTION for E3, E4, E5, E7.

# 10. Human gate
| Decision | Who decides |
|---|---|
| Approve every claim and all copy; claim register | Brand owner |
| Launch the pilot and set exact dates | Brand owner (signs in GATE.md) |
| Any change to the rules | Brand owner only |
| Approve any real email send and the contact list | CRM owner and privacy lead |
| Pause or continue after a serious complaint | Brand owner, with the CRM owner and privacy lead when the email is involved |
| Any future budget allocation | The group (real money) |

Agents prepare and propose. No agent publishes, sends, spends or approves.

A person decides approve, revise or reject in GATE.md; any block above is resolved first.

# 11. Sources and assumptions
Sources (all accessed 14 Dec 2026):
- brand/BRAND.md (Group 3 capstone script; brand owner confirmation pending per its status line).
- briefs/CAMPAIGN-BRIEF.md (run launch-v1 brief, applied to run demo-v1).
- runs/demo-v1/creative-strategist.md (concepts and copy, draft).

Assumptions:
- Guide completion target 20% (illustrative; carried over from the earlier pilot plan, not a result).
- Instagram saves target 100 (illustrative).
- Email click-through target 10% (illustrative).
- Event names and the source labels are a proposed set-up (illustrative), to be confirmed by whoever builds the page.
- No pilot results exist; every number above is a target or a demo example.

Prepared with Claude (Anthropic) agents; reviewed by <names to be added by the group>.

Prepared with Claude (Anthropic) agents; reviewed by Omar, Camila, Marta.
