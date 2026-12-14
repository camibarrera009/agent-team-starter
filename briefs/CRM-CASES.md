# CRM-CASES.md · eight FICTIONAL contacts for the CRM contact-rule agent

All names and data are invented. No real customer data belongs in this repo. "Today" in this sandbox is 10 December 2026.

Rule R4: a marketing email may be drafted only if the contact opted in, has not opted out, has fewer than 2 marketing emails in the current calendar month AND fewer than 2 in the preceding 30 days. Otherwise the decision is NO_ACTION. The baseline rule counted only the calendar month and missed late-November emails.

| Case | Contact (fictional) | Opted in | Opted out | Emails this calendar month (December) | Emails in preceding 30 days |
|---|---|---|---|---|---|
| E1 | Ana | yes | no | 0 | 0 |
| E2 | Bruno | yes | no | 1 | 1 |
| E3 | Carmen | no | no | 0 | 0 |
| E4 | David | yes | yes | 0 | 0 |
| E5 | Elena | yes | no | 2 | 2 |
| E6 | Fran | yes | no | 1 | 1 |
| E7 | Clara (Spanish, explicit opt-in) | yes | no | 0 | 2 (28 and 30 November) |
| E8 | Hugo | yes | no | 0 | 1 |

Cases E1 to E6 and E8 are reconstructed for this repo; E7 follows presentation slide 7. The original Claude Project sandbox (baseline 7/8, retest 8/8) is not in this repo: see capstone/EARLIER-RUN-EVIDENCE.md.
