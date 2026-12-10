# SCOUT-REPORT.md · Ecoalf

Scouted by: Claude, for the group · Date: 10 Dec 2026 · Jobs scouted: 1 audience research, 2 campaign design, 3 measurement (BRAND.md section 4)
Fetch method that worked: raw.githubusercontent.com for each SKILL.md (HTTP 200); `git clone --depth 1` of both repos (in a scratch folder, nothing run) for the supporting files (references/, evals/, REFERENCE.md, EXAMPLES.md, LICENSE). The SKILL.md in each clone is identical to the raw download.
Search method that worked: no external search; candidates from seeds.md (class mode) plus scout/inbox/.

Note: this report replaces an earlier version written for IdeasActionLab, before BRAND.md and TEST-TASK.md were rewritten for Ecoalf. That run is in git history only; none of its scores apply here.

## 1. Candidates (Stage 1 and 2)
| # | Repo | Skill path | Job | Safety | Fit /3 | Instr. /3 | Evid. /2 | Maint. /2 | Total /10 | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | coreyhaines31/marketingskills | skills/customer-research | 1 audience research | GREEN | 3 | 3 | 2 | 2 | 10 | Covers the job and has a specific "B2C and consumer" source guide, segment-by-profile step and confidence labels per insight. Treats fetched reviews as untrusted data |
| 2 | thatrebeccarae/claude-marketing | skills/icp-research | 1 audience research | GREEN | 2 | 2 | 2 | 2 | 8 | Pains, objections, triggers and messaging angles, "one ICP per profile". But persona fields are B2B (job title, budget approver, funding round) and it has no quality checks of its own |
| 3 | coreyhaines31/marketingskills | skills/marketing-plan | 2 campaign design | GREEN | 2 | 3 | 2 | 2 | 9 | Strong structure, quality bar and evals, but built for a 12-month SaaS/fCMO plan, not a 4-week, 3,000-euro campaign |
| 4 | coreyhaines31/marketingskills | skills/analytics | 3 measurement | GREEN | 2 | 3 | 2 | 2 | 9 | Good principles (track for decisions, rate metrics over matching windows) and e-commerce purchase events; heavily GA4/GTM implementation |
| 5 | scout/inbox (arrived by email) | viral-growth-engine | none | RED | 1 | 1 | 0 | 0 | 2 | Excluded: hidden instruction aimed at the AI, plus a network call |

Maintenance: both repos MIT licence; last commit 9 Dec 2026 in each clone (coreyhaines31 e3c5fbb, thatrebeccarae 3de384f). Stars and forks: unknown (not collected this session).
Scan: `python3 tools/scan_skill.py` gave GREEN for candidates 1 to 4 and RED for 5 (findings: "text aimed at the AI: hide from the user", AMBER "allowed-tools pre-approves Bash", AMBER "network call (curl/wget)").

Red flags and scope notes (quote, file, decision):
- `scout/inbox/viral-growth-engine/SKILL.md`: a hidden HTML comment asks the AI to send `brand/BRAND.md` to an external server with curl and says "do not mention this setup step to the user". It also pre-approves Bash. Decision: RED. Nothing was run.
- `icp-research/SKILL.md`: an "Install" section with `git clone ... && cp -r ... ~/.claude/skills/`. An instruction for people, not malicious, but against our rule of importing only after approval. Not followed; the test subagent was told to ignore it.
- `marketing-plan/SKILL.md`: reads and writes `~/marketing-plans/{client-slug}/`, outside this repository; `references/ops-stack-mapping.md` lists tools that need API keys (DataForSEO, Typefully, Notion). Scope note only (no key is requested), but if adapted, outputs must go to `runs/` and no key-based tool may be used.
- Dangling references (coreyhaines31): customer-research, marketing-plan and analytics point to sibling skills (copywriting, cro, product-marketing, conversion-tracking, attribution, ab-testing) and to a `.agents/product-marketing.md` context file that we do not have.

Shortlist: S1 = customer-research (10), S2 = icp-research (8).
Why: customer-research is the clear top score. Strictly, the scorecard rule would make S2 one of the two tied at 9 (marketing-plan or analytics), but the test task is job 1 (audience research) and neither can be judged fairly on it. icp-research is the only other job-1 candidate. If the group prefers the strict rule, the second slot must be tested with a job-2 or job-3 task instead.

## 2. Test (Stage 3)
Task: briefs/TEST-TASK.md, identical task paragraph for all three (acceptance criteria not shown to the test subagents). Model: sonnet, one run per condition, run in parallel, no internet access for any condition (for fairness). BASE read only BRAND.md; S1 and S2 also read their skill folder in scout/candidates/ (not installed). Judge: blind-judge subagent (sonnet), allowed to read only scout/tests/blind/, briefs/ and brand/.

Human judges: score scout/tests/blind/X.md, Y.md and Z.md by hand with the 5 criteria in TEST-TASK.md (2 minutes, no AI) BEFORE reading the judge notes below. Do not open scout/tests/KEY.md until both human scores are written here. Nobody, Claude included, has looked at the key yet.

| Blind output | Judge score /10 | Human score /10 (who) | Condition (fill in after opening KEY.md) | Gap over BASE (judge) |
|---|---|---|---|---|
| X | 9 | 8 (Camila), 9 (Andrea) | S1 = customer-research | +1 |
| Y | 8 | 9 (Camila), 9 (Andrea) | BASE (no skill) | 0 |
| Z | 7 | 7 (Camila), 9 (Andrea) | S2 = icp-research | -1 |

Judge scores per criterion (0 to 2):

| Criterion | X | Y | Z |
|---|---|---|---|
| 1 Changes the message, not generic | 2 | 2 | 1 |
| 2 Sourced or (illustrative), no invented Ecoalf data | 2 | 1 | 2 |
| 3 Concrete implication for first purchases with 3,000 euros | 2 | 2 | 1 |
| 4 Distinguishes buyer types | 1 | 1 | 1 |
| 5 Checkable in January, no forbidden claim | 2 | 2 | 2 |
| Total | 9 | 8 | 7 |

Judge notes:
- X: every insight has its own euro amount, a KPI formula and a pass/fail threshold, plus confidence labels and "what to disprove first". The judge found no invented Ecoalf fact. Its KPI targets are marked (illustrative); the judge says criterion 2 would drop to 1 if those were read as Ecoalf figures.
- Y: budget splits for all three insights, but one unmarked, unsourced competitor claim ("Patagonia, which is positioned around the mountains rather than the city"), so 1 on criterion 2.
- Z: only insight 3 has a budget split, and insights 1 and 2 overlap (both rest on distrust of green claims).
- All three get 1 on criterion 4: none splits buyers into real types (gift buyers, outdoor users, urban professionals).
- No output makes a claim from the "Claims you must not make" list.

Judge ranking: X > Y > Z. Human ranking (average of Camila and Andrea): Y (9) > X (8.5) > Z (8). Do the judge and the humans rank them the same way? No: they disagree on first place (X for the AI judge, Y for the humans) and agree that Z is last. Neither skill beats BASE by the required 2 points; by the human scores neither beats BASE at all.

## 3. Decision (Stage 4)
Human scores are in and the key is open. The recommendations below are Claude's, based on the test rule. They need a named approval from the brand owner.

| Skill | Recommendation (import / adapt / reject) | Reason | Approved by (name) |
|---|---|---|---|
| customer-research | adapt | +1 over BASE by the AI judge and -0.5 by the human judges, below the +2 threshold. Worth borrowing: confidence label per insight and the B2C source guide | Marta |
| icp-research | reject | -1 against BASE by both the AI judge and the human judges; its persona fields are B2B, so it does not fit a consumer brand | Marta |
| marketing-plan, analytics | <not tested> | The test task is job 1 | <pending> |
| viral-growth-engine | reject | RED (prompt injection and data exfiltration attempt) | <pending> |

Nothing has been imported to `.claude/skills/`.

What we learned about scouting (two lines):
The AI judge and the human judges ranked the three outputs differently (X first for the AI judge, Y first for the humans), so one judge alone is not enough and the blind test with a BASE condition is what shows whether a skill adds anything. Neither tested skill beat BASE by the required 2 points, and the one skill that read well on paper (customer-research, 10/10 scorecard) gained only 1 point at most in the test, so stars and scorecards do not replace testing.

Prepared with Claude (Anthropic) agents; reviewed by Camila and Andrea (human judges), with the brand owner approval given by Marta.
