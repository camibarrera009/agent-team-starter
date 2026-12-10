# EVIDENCE-SLIDE.md · one slide for the capstone deck

Title: "Our AI marketing team for Ecoalf: how we built it and what it produced"

- **The team** (from design/DESIGN.md): 4 agents: audience-researcher, campaign-planner, measurement-checker and blind-judge. The workflow ends at a human gate owned by Omar (brand owner role, a group member, not the real Ecoalf owner). The agent that makes a claim never checks it.
- **How we chose its parts** (from scout/SCOUT-REPORT.md): 5 candidates scouted. 2 were tested blind against a baseline with no skill (BASE).
  - Blind judge: customer-research 9, BASE 8, icp-research 7.
  - Human judges (Camila / Andrea): customer-research 8 / 9, BASE 9 / 9, icp-research 7 / 9.
  - Key outcome: no skill beat plain Claude by the required 2 points, so nothing was imported. customer-research was rated "adapt": its confidence label per insight and its consumer source guide were written into audience-researcher. icp-research was rejected: it scored -1 against BASE with both the judge and the humans, and its persona fields are B2B. The inbox skill viral-growth-engine was marked RED (a hidden instruction to send BRAND.md to an external server). Approved by Marta.
- **What it produced** (from runs/launch-v1/): the campaign plan scored 8/10 by the blind judge in the first run and 9/10 in the final version (ship rule PASS).
  - Before signing, we fixed the search headlines so they say only what BRAND.md supports (about 10% of the recovered waste is plastic turned into the yarn, and "2018" restored in the B Corp line).
  - We also kept every unverified survey figure out of customer-facing copy.
  - Gate decision: approve, signed by Omar (brand owner role).
- **What we would not automate** (from DESIGN.md section 5): final campaign approval and every environmental or B Corp claim (brand owner); the budget split between channels (the group).
- **Cost and control**:
  - 4 subagent calls per run (3 specialists + blind-judge), all sonnet. This run took 18 subagent calls in total, because the group asked for four rounds of fixes after the gate (PLAN.md).
  - Monetary cost and tokens per run: not measured.
  - Nothing was published, sent or spent by an agent.
- **Repo**: not shared on this slide (the group's choice).

AI use: Prepared with Claude (Anthropic) agents; reviewed by Camila and Andrea (human judges) and Marta (scout approver).
