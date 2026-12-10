# REVIEW.md · launch-v1 (blind-judge), revision 1

Scored blind: runs/launch-v1/blind/PLAN.md (revision 1, agent names removed) against design/DESIGN.md section 4 and brand/BRAND.md. Judge: blind-judge subagent (sonnet), 10 Dec 2026. The judge was not shown the first review. First review (before revision): 8/10, PASS (Insight 1, Concepts 1, Source 2, KPIs 2, Claims 2); it is in git history.

| Criterion | Score | Evidence |
|---|---|---|
| 1. Insight | 1 | "no insight reaches Medium"; every buyer source "unverified (read via search summary)" |
| 2. Concepts | 2 | "no urgency"; "no mention of price, no discount, no stock or time pressure" |
| 3. Source | 2 | Each concept has "Material featured" and "Source claim (BRAND.md)" |
| 4. KPIs | 2 | "paid social spend / first purchases... Target: 45 euros (illustrative)" |
| 5. Claims | 1 | Row 38 FLAG: "Medium" label contradicts research; error left in the plan |

**Total: 8/10 (80%).**

**Ship rule: PASS** (at least 70% and no criterion at 0). Fragile: two criteria at 1.

Notes behind the scores:
- Insight: three buyer types split, each insight with a validation question. Evidence is thin: all external sources are search-summary only, insight 2 is reasoning only. The core idea (a sceptical buyer trusts a plainly stated fact) is generic; only the proof points are Ecoalf-specific.
- Concepts: on-brand, no discount or scarcity device. Weak points: "Un abrigo con un dato que puedes comprobar" implies a specific coat carries the Hilo del Mar yarn, which BRAND.md does not say (flagged in the claims check); the search headlines are about 130 and 91 characters against roughly 30, so they cannot run as written.
- KPIs: formulas, windows, attribution and thresholds marked illustrative; arithmetic consistent (3,000 / 50 = about 60; 1,500 / 45 = about 33).
- Claims: 40-row table, thorough, checked by a different agent. Known inconsistencies remain: section 1 and the plan assumptions say "Medium" while the research says all three insights are Low; "reviewed by <names>" is unfilled; unverified survey figures sit in the plan body, labelled and kept out of copy.
- Forbidden claims: none found. Uses only 2.1 million kg, about 10% and 2018, with "más de" and "about" kept.
- Assembly: concept sub-items numbered 3.1 to 3.3 under section 4; some cross-references point to the source files' section numbers; first-person checker notes remain.

Top three fixes, in order:
1. Correct the "Medium" confidence labels in section 1 and the plan assumptions to "Low", so the plan does not contradict its own research and claims check (row 38).
2. Rewrite the coat headline and the product-level "Material featured" lines so they do not imply a specific product contains the yarn, and cut the search headlines to platform limits, then get the brand owner's sign-off.
3. Open and verify the KPMG, Milanuncios/Appinio, Complutense and Triodos sources, or drop them; fix section numbering, cross-references and the "reviewed by <names>" line.

Prepared with Claude (Anthropic) agents; reviewed by <names>.
