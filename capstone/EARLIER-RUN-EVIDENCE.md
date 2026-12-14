# EARLIER-RUN-EVIDENCE.md · figures shown in the presentation that come from OTHER runs

Status: transcribed by Claude from the Group 3 presentation (slides 4, 5, 7 and 8) on 14 Dec 2026. The original files of these runs (a local Claude run and a Claude Project) are NOT in this repository. Do not treat these numbers as reproducible from this repo until the group adds the original exports.

| Figure on the slide | Where it comes from (per the slide) | Status |
|---|---|---|
| Scout: baseline and two skill adaptations tied at 10/10 each under a blind AI judge | scout/SCOUT-REPORT.md of an earlier local AI run | AI judge only; original file not in this repo. This repo's own test: scout/SCOUT-REPORT.md |
| Campaign review of the launch-v1 plan: 9/10 by a separate AI reviewer | runs/launch-v1/REVIEW.md of an earlier local AI run (files CREATIVE.md, CHANNEL-PLAN.md, CAMPAIGN-PLAN.md, REVIEW.md, GATE.md; gate: pending) | AI reviewer only; this repo's own run scored 7/10 (runs/launch-v1/REVIEW.md) |
| CRM case E7: baseline drafted another email (counted only December); revised R4 returned NO_ACTION; same 8 fictional cases went from 7/8 to 8/8, E7 now holds, other seven unchanged, no email sent | Claude Project baseline and retest, 10 December 2026 (ECOALF CRM sandbox, draft-only) | Original not in this repo. This repo applies R4 to 8 fictional cases: briefs/CRM-CASES.md |
| Voice test: same brief, two fresh chats, only the voice prompt changed; Spanish originals of 20 and 23 words (caps 24) | Claude Sonnet 5.5 Medium, 11 December 2026; one matched pair, a consistency example, not proof | Original chats not in this repo |
| QC: Claude blocked the seeded ocean-plastic claim (no evidence for that garment and market; the approved source was about the brand) | Claude content-factory test, 11 December 2026, told it was a seeded challenge | Only the source-scope block is a recorded result; the other checklist rows are review criteria |

Limits stated on slide 8: the two-week Christmas plan was written after these scores and the scores do not rate it; no third-party skill was installed; drafter and reviewer share a model family. Human blind scoring, the official check_repo.py output and the group's approval of the plan are not yet done.
