# EVIDENCE-SLIDE.md · one slide for the capstone deck

Title: "Our AI marketing team for ECOALF: how we built it and what it produced"

- **The team** (design/DESIGN.md): 4 specialists plus an independent blind judge: creative-strategist, channel-planner, claims-checker, crm-contact-agent, blind-judge. The workflow ends at a human gate owned by the brand owner (Omar; decision: approve, in runs/launch-v1/GATE.md).
- **How we chose its parts** (scout/SCOUT-REPORT.md): 4 candidates scouted (3 from GitHub seeds, 1 inbox skill), 3 conditions tested blind (BASE plus 2 skills). AI judge: copywriting 9, plain Claude 8, brand-voice-guidelines 7 (out of 10). Human blind scores (Chan, Agathe, mean): copywriting 8.0, plain Claude 7.0, brand-voice-guidelines 6.5. The best skill beat plain Claude by +1 point, below our 2-point rule. We imported nothing and rejected the inbox skill as RED (scanner found 3 problems, reading found 11).
- **What it produced** (runs/launch-v1/): the campaign plan scored 8/10 by the AI blind judge (ship rule: pass). One open block (the email headline "Give it another winter") goes to the brand owner before use. Human scoring of the plan itself is pending; the gate decision is approve (Omar), with the open block still to resolve.
- **What we would not automate** (design/DESIGN.md section 5): approval of any claim or rule change, the pilot launch decision, and any real email send.
- **Cost and control**: 5 subagent calls per run (4 specialists plus the judge), all sonnet; nothing published, sent or spent by an agent. CRM agent: 8 fictional cases, 4 SEND_DRAFT and 4 NO_ACTION (runs/launch-v1/crm-contact-agent.md); case E7 (Clara) holds under R4.
- **Earlier runs**: figures such as 10/10 each, 9/10 and 7/8 to 8/8 come from earlier runs not in this repo: capstone/EARLIER-RUN-EVIDENCE.md.
- **Repo**: not shared.

AI use declaration: we used Claude, Codex and OpenAI image generation; the group stays responsible for every claim and approval.
