# REVIEW.md · launch-v1 (blind-judge)

Scored blind: runs/launch-v1/blind/PLAN.md (agent names removed) against design/DESIGN.md section 4 and brand/BRAND.md. Judge: blind-judge subagent (sonnet), 10 Dec 2026. Saved as returned.

| Criterion | Score | Evidence |
|---|---|---|
| 1. Insight | 1 | Insight 3 evidence "Medium (2 verified sources...and a third unverified)"; sources read via search summaries |
| 2. Concepts | 1 | Gift-led ad set has no concept; flagged "hilo hecho con plástico del fondo del mar" stays |
| 3. Source | 2 | Each concept has "Source claim (BRAND.md)" quoting the Hilo del Mar or B Corp fact |
| 4. KPIs | 2 | "cost per first purchase = paid social spend / first purchases... 45 euros (illustrative)" |
| 5. Claims | 2 | 31-row table; "12 FLAG for the brand owner"; checked by a separate agent |

**Total: 8/10 (80%).**

**Ship rule: PASS.** 80% is above the 70% threshold and no criterion is at 0.

Notes behind the scores:
- Insight: the plan splits buyers into three types and cites sources. It says the Complutense studies are "verified", but its own claims check says they were read only through search summaries. The outdoor insight is reasoning only. The KPMG and Milanuncios figures (59%, 73%, 69%) appear in section 2 as fact, with the caveat only in section 8.
- Concepts: tone is calm and there is no discount, countdown or scarcity wording. The unresolved problems are the missing gift-led concept, the flagged "hecho con" headline, and the B Corp headline that drops "2018". "Final reminder" for email 3 is also noted as a risk.

Top three fixes, in order:
1. Verify the KPMG, Milanuncios, Complutense and Triodos figures in the original documents, or remove them from the body of the plan. Also correct the "verified" label on the Complutense studies, which contradicts the claims check.
2. Rewrite the search headlines so the brand owner can approve them: replace "hilo hecho con plástico" with wording that matches "about 10% of it is plastic", and restore "2018" and the project name.
3. Write the missing gift-led paid social concept, with source claim and material, so every budgeted ad set has a copy-checked concept.

Prepared with Claude (Anthropic) agents; reviewed by <names>.
