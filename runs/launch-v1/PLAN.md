# PLAN.md · launch-v1

Workflow from design/DESIGN.md section 3. All steps sequential.

| Step | Who | Produces |
|---|---|---|
| 1 | Brief (people) | briefs/CAMPAIGN-BRIEF.md |
| 2 | audience-researcher | runs/launch-v1/audience-researcher.md |
| 3 | campaign-planner | runs/launch-v1/campaign-planner.md |
| 4 | measurement-checker | runs/launch-v1/measurement-checker.md |
| 5 | Orchestrator (assembly, no new facts) | runs/launch-v1/CAMPAIGN-PLAN.md and runs/launch-v1/blind/PLAN.md |
| 6 | blind-judge | runs/launch-v1/REVIEW.md |
| 7 | HUMAN GATE: Omar (brand owner, exercise role) | runs/launch-v1/GATE.md (decision written only by Omar) |

Notes on execution:
- All steps completed first try; no retries. 4 subagent calls (3 specialists + blind-judge), all sonnet, sequential. Started 12:44, gate reached 12:50.
- Revision 1 (requested in chat after the gate): researcher and planner revised in parallel (fixes 1 to 3 from the first REVIEW.md), checker re-checked, plan re-assembled, blind-judge re-scored. 4 more subagent calls, no retries. GATE.md not touched; the brand owner writes the decision.
- Revision 2 (requested in chat): planner revised (labels, coat headline, search headlines), checker re-checked, plan re-assembled with numbering and cross-references tidied, blind-judge re-scored 9/10. 3 more subagent calls, no retries. GATE.md: only the evidence rows updated; Decision and Decided by left blank.
- Evidence update (requested in chat): the group verified the Milanuncios/Appinio page; researcher and planner updated in parallel, checker re-checked, plan re-assembled, process text removed from the blind copy, blind-judge re-scored 9/10. 4 more subagent calls, no retries. GATE.md: only the evidence rows updated; Decision and Decided by left blank.
- Evidence correction (requested in chat): the group confirmed the 43% and 42% are reasons for reselling; researcher corrected insight 1, checker updated rows and removed changelog notes, plan re-assembled, blind-judge re-scored 9/10. 3 more subagent calls, no retries. GATE.md: only the evidence rows updated; Decision and Decided by left blank.

Prepared with Claude (Anthropic) agents. Prepared by Camila; approved by Agathe without a recorded review (typed in the chat, 10 Dec 2026: "I approve everything that has my name on it").
