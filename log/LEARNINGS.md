# LEARNINGS.md · what went wrong and the rule it suggests

Agents propose; people approve. An approved rule moves to "Approved rules" in CLAUDE.md.

| Date | Run | What failed (evidence) | Proposed rule | Status (proposed / approved by <name> / rejected) |
|---|---|---|---|---|
| 10 Dec 2026 | launch-v1 | Criterion 1 (Insight) scored 1/2: the research labels two Complutense studies as "verified" although it read them only through search summaries, and puts unverified survey figures (59%, 73%, 69%) in the body as fact (runs/launch-v1/audience-researcher.md lines 33 and 35; REVIEW.md fix 1). | Research agents call a source "verified" only if they opened the original document; any figure read only through a search summary carries "(unverified)" next to it in the body, not only in the Sources list, and is not used in copy. | proposed |
