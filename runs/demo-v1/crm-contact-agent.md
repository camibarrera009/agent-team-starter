# CRM contact-rule agent · ECOALF Spain · run demo-v1

Status: draft for people. Nothing is sent or approved; this agent cannot send. All contacts are fictional (briefs/CRM-CASES.md). Sandbox date: 10 December 2026.

## 1. Rules as applied (R4)

A marketing email may be drafted only if ALL of these are true:
1. The contact opted in.
2. The contact has not opted out.
3. Fewer than 2 marketing emails in the current calendar month (December).
4. Fewer than 2 marketing emails in the preceding 30 days.

Both caps are counted separately. If either cap is reached (2 or more), or opt-in is missing, or the contact opted out, the decision is NO_ACTION. The baseline rule counted only the calendar month and missed late-November emails; here the 30-day window is always checked. Counts are taken as given in CRM-CASES.md. The email drafted here would be the next send, so it is not included in the counts.

## 2. Decisions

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

## 3. Email draft (allowed cases only: E1, E2, E6, E8)

Proposed copy, needs local review before release in Spain. One action only: open the care guide. No shop link, discount, price or urgency. Source of concept: runs/demo-v1/creative-strategist.md section 3.3.

**Asunto:** Tu chaqueta ya está en casa

**Titular:** Dale otro invierno.

**Cuerpo:**
Hola,

Antes de guardar o volver a ponerte tu chaqueta, mira su etiqueta de cuidado. Hemos preparado una guía breve y práctica para hacerlo con calma.

**Botón (un único enlace, a la guía):** Leer la guía de cuidado → [URL de la guía, la fija el propietario de marca]

**Pie:** Te escribimos desde ECOALF porque aceptaste recibir nuestros mensajes; puedes darte de baja cuando quieras. [Enlace de baja: lo añade el CRM owner]

Notes: the headline "Dale otro invierno." is the approved line but is flagged in the strategist file; the claim check must confirm it does not imply garment life. If it does, the group decides the change. No named contact data is merged into the draft beyond a generic greeting.

## 4. Open points for the CRM owner and privacy lead before any real send

1. Confirm the opt-in and opt-out status of every real contact in the source system; this sandbox uses fictional data only.
2. Confirm how "preceding 30 days" is counted on the real send date (10 Nov to 9 Dec for a 10 Dec send) and that all marketing emails, including automated ones, are counted.
3. Re-run the checks on the actual send day: counts change with the calendar, and a contact who passes today may fail later.
4. Confirm that this email counts as one marketing email toward the caps (for E2, E6 it brings the totals to 2).
5. Confirm the legal basis and the consent wording that applies to this email type, and that the unsubscribe link works.
6. Check data minimisation: no personal data beyond what is needed to send; no minors.
7. Set the guide URL and the tracking events (aggregate only, per the KPI).
8. Claim-register check and local es-ES review of the copy, and the brand owner's sign-off.
9. Any real send needs explicit approval from the CRM owner and the privacy lead. This file is not an approval.

Prepared with Claude (Anthropic) agents; reviewed by <names to be added by the group>.
