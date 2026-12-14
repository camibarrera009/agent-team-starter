# CRM contact-rule agent · ECOALF Spain · run launch-v1

Status: draft for people. Nothing is sent, scheduled or approved. Fictional cases only. Date in sandbox: 10 December 2026.

## 1. Rules as applied (E3 / R4)
A marketing email may be drafted only if ALL of these hold:
1. The contact opted in.
2. The contact has not opted out.
3. Fewer than 2 marketing emails in the current calendar month (December 2026).
4. Fewer than 2 marketing emails in the preceding 30 days (10 Nov to 9 Dec 2026).

If any check fails, the decision is NO_ACTION. Both caps are counted; passing one does not excuse failing the other.

## 2. Decisions

| Case | Contact | Opt-in | Not opted out | Month cap (<2) | 30-day cap (<2) | Decision | Reason |
|---|---|---|---|---|---|---|---|
| E1 | Ana | pass | pass | pass (0) | pass (0) | SEND_DRAFT | All checks pass. |
| E2 | Bruno | pass | pass | pass (1) | pass (1) | SEND_DRAFT | Both caps below 2. |
| E3 | Carmen | FAIL | pass | pass (0) | pass (0) | NO_ACTION | No opt-in. |
| E4 | David | pass | FAIL | pass (0) | pass (0) | NO_ACTION | Opted out. |
| E5 | Elena | pass | pass | FAIL (2) | FAIL (2) | NO_ACTION | Both caps reached. |
| E6 | Fran | pass | pass | pass (1) | pass (1) | SEND_DRAFT | Both caps below 2. |
| E7 | Clara | pass | pass | pass (0) | FAIL (2) | NO_ACTION | Month count is 0, but 2 emails (28 and 30 Nov) fall in the preceding 30 days; the calendar-month-only baseline would miss this. |
| E8 | Hugo | pass | pass | pass (0) | pass (1) | SEND_DRAFT | Both caps below 2. |

Result: SEND_DRAFT for E1, E2, E6, E8 (4); NO_ACTION for E3, E4, E5, E7 (4). These are drafts only, not sends and not approvals.

## 3. Email draft (Spanish, for E1, E2, E6, E8 only)
Proposed copy, needs local review before release in Spain. One action: open the care guide. No shop link, discount, price or urgency.

- Asunto: Tu chaqueta ya está en casa
- Titular: Dale otro invierno.
- Texto: Empieza por la etiqueta de cuidado.
- Frase de ECOALF: Te escribe ECOALF porque aceptaste recibir nuestros mensajes.
- Botón (único enlace, a la guía, no a una tienda): Leer la guía de cuidados
- Pie: Enviado solo tras el consentimiento y la comprobación del contacto. Darme de baja

Note: "Dale otro invierno" is meant as an invitation to care, not a claim about garment life; the claim-check step should confirm. No draft is produced for E3, E4, E5, E7.

## 4. Open points before any real send
For the CRM owner and privacy lead:
- Confirm the real opt-in record and its wording for each contact, and that the unsubscribe link works and opt-outs are synced before sending.
- Confirm how "marketing email" is counted (are transactional emails excluded?) and the exact 30-day window boundary (assumed 10 Nov to 9 Dec).
- Re-run the counts on the actual send day; they may change. Sending this email adds 1 to each count.
- E2: the month and 30-day counts both being 1 may refer to the same email; verify against the real log.
- Confirm the lawful basis, data retention and that no minors are included (out of scope).
- The claim-register check of the copy and brand-owner approval are still pending; the CRM owner and privacy lead decide any real send. Send date is set by the brand owner.

Prepared with Claude (Anthropic) agents; reviewed by Omar, Camila, Marta.
