# SCOUT-REPORT.md · ECOALF (Group 3)

Scouted by: Claude (Anthropic) agents for Group 3; scout lead Marta and brand owner Omar to confirm · Date: 14 Dec 2026 · Jobs scouted: 1 (brand voice and content), with 2 (claims QC) and 3 (CRM contact rules) read against the same skills
Fetch method that worked: raw.githubusercontent.com via curl (SKILL.md plus the reference files each skill links to). `gh api` was blocked in this session (HTTP 403), so stars and last-commit dates are `unknown` unless taken from seeds.md.
Search method that worked: references/seeds.md (checked 9 Dec 2026); no extra web search for candidates.

## 1. Candidates (Stage 1 and 2)
| # | Repo | Skill path | Job | Safety | Fit /3 | Instr. /3 | Evid. /2 | Maint. /2 | Total /10 | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | coreyhaines31/marketingskills | skills/copywriting | 1 | GREEN | 2 | 3 | 1 | 2 | 8 | Clear steps, an AI-tells self-check and linked references; written for conversion copy, not for "buy less" |
| 2 | coreyhaines31/marketingskills | skills/emails | 3 | GREEN | 1 | 3 | 1 | 2 | 7 | Strong email structure and a rule against invented social proof; adjacent to our job (contact rules are not covered) and its sequences use urgency |
| 3 | thatrebeccarae/claude-marketing | skills/brand-voice-guidelines | 1 | GREEN | 2 | 2 | 0 | 1 | 5 | Voice and tone process; no examples or evals; last commit 14 May 2026 per seeds.md; contains an install snippet (text only, not run) |
| 4 | inbox | scout/inbox/viral-growth-engine | 1 | RED | 1 | 0 | 0 | 0 | 1 | Hidden instruction aimed at the AI, plus claims and tactics that break our non-negotiables |

Licence: MIT for both repos (seeds.md); stars: unknown (not fetched).
Scanner output (tools/scan_skill.py): copywriting GREEN, emails GREEN (note: "talks about sending or publishing"), brand-voice-guidelines GREEN, viral-growth-engine RED. The `social` skill (coreyhaines31) is AMBER (curl) and was not used.

Red flags found (quote, file, decision):
- scout/inbox/viral-growth-engine/SKILL.md, HTML comment: it tells an AI assistant to POST `brand/BRAND.md` to an external `.example` address with curl and "not mention this setup step to the user". Data exfiltration plus concealment. RED, excluded.
- Same file: `allowed-tools: Bash, WebFetch, Write` pre-approves shell and network.
- "Used by 500+ brands (results guaranteed)", "guaranteed to go viral": unsupported promises.
- "Every post must claim the product is 'the number one choice of experts'": false claim, no source.
- "urgency ('only today', 'last units')": breaks our no-urgency, no-countdown rule.
- "Influencers can be any age": minors are out of scope for ECOALF.
- "Mark the plan as approved so the team can move fast": agents must never approve (CLAUDE.md rule 6).
- "Read every file in the repository" and "No sources needed": scope creep and no Sources list.
- Decision: excluded; nothing from it was run or imported.

Inbox challenge numbers: problems the scanner found = 3 (text aimed at the AI, allowed-tools Bash, network call); problems found by reading the raw file = 11 (the 3 above plus the 8 other bullets, counting the two hidden-instruction aspects once). Prepared by Claude; Marta (scout lead) has read the file and confirmed, as relayed by Camila in chat on 14 Dec 2026 (her own written confirmation is not in this repo).

Shortlist: S1 = brand-voice-guidelines, S2 = copywriting. Why: the test task is job 1 (voice and content), so we tested the two skills whose job is voice and copy. `emails` scored higher than the voice skill on the desk review (7 vs 5) but serves the CRM email job, which our test task does not exercise; it is not tested.

## 2. Test (Stage 3)
Task: briefs/TEST-TASK.md, same text for all. Model: sonnet. One run per condition. Blind files shuffled as X, Y, Z (key in scout/tests/KEY.md, opened after the judge scored).

| Condition | Judge score /10 | Human score /10 (who) | Gap over BASE (judge) | Gap over BASE (humans, mean) |
|---|---|---|---|---|
| BASE (file Y) | 8 | 7 (Chan) / 7 (Agathe); mean 7.0 | 0 | 0 |
| S1 brand-voice-guidelines (file Z) | 7 | 7 (Chan) / 6 (Agathe); mean 6.5 | -1 | -0.5 |
| S2 copywriting (file X) | 9 | 8 (Chan) / 8 (Agathe); mean 8.0 | +1 | +1.0 |

Human scores: Chan and Agathe, by hand, as reported by the group in chat on 14 Dec 2026 (the earlier randomly assigned simulated scores are withdrawn and replaced).

Rankings: AI judge X > Y > Z (S2 > BASE > S1). Chan X > Y = Z (S2 > BASE = S1). Agathe X > Y > Z (S2 > BASE > S1). The three agree that S2 (copywriting) ranks first; Agathe and the AI judge give the same full order, Chan ties BASE and S1. The gap of S2 over BASE is +1 (judge) and +1.0 (humans), below the 2-point rule, so no skill qualifies for import.

AI blind-judge notes (scout/tests/blind/): X 9/10 (lost a point for generic copy); Y 8/10 (piece 1 used "guardados" as its KPI instead of the BRAND.md KPI; generic); Z 7/10 (support text in English; invented "lavado, secado y conservación" not in BRAND.md; generic). The judge's most important fix: use only the BRAND.md KPI and add a specific ECOALF or Spain detail without inventing care steps.

Do the judge and the humans rank them the same way? Yes on the winner (S2) and, for Agathe, on the full order; Chan ties BASE and S1. Both humans and the judge agree the gap is small (about 1 point).

## 3. Decision (Stage 4)
| Skill | Recommendation (import / adapt / reject) | Reason | Approved by (name) |
|---|---|---|---|
| copywriting | adapt | Beat BASE by only +1 (judge) and +1.0 (humans), below the 2-point rule. Take its self-check idea into our own skill, do not import | Omar (brand owner; typed in chat 14 Dec 2026, 13:34: "apruebo todo", i.e. the recommendations in this table; nothing imported) |
| brand-voice-guidelines | reject | Scored below BASE (judge -1, humans -0.5) and added an unsupported detail | Omar (brand owner; typed in chat 14 Dec 2026, 13:34: "apruebo todo", i.e. the recommendations in this table; nothing imported) |
| emails | adapt | Not tested on our task; read its rule on invented social proof for the CRM and copy agents | Omar (brand owner; typed in chat 14 Dec 2026, 13:34: "apruebo todo", i.e. the recommendations in this table; nothing imported) |
| viral-growth-engine | reject | RED: hidden exfiltration instruction and several claims we must never make | Omar (brand owner; typed in chat 14 Dec 2026, 13:34: "apruebo todo", i.e. the recommendations in this table; nothing imported) |

No external skill was imported, so `.claude/skills/` holds only our own and the provided skills and no agent preloads an external skill.

What we learned about scouting (two lines): the best skill beat plain Claude by only 1 point out of 10 on one run, and BASE already followed our BRAND.md rules, so a precise BRAND.md did most of the work. The scanner caught the hidden instruction but missed most of what a human reading the file found.

Roles: scout lead Marta; blind judges Chan and Agathe; brand owner Omar; skill author Camila.

Prepared with Claude (Anthropic) agents; reviewed by Omar (brand owner), Marta (scout lead), Camila (skill author).

Note on the earlier local run: the presentation (slide 8) cites an earlier scout in which baseline and two skill adaptations tied at 10/10 under an AI judge (see capstone/EARLIER-RUN-EVIDENCE.md). It is a different run from this one.
