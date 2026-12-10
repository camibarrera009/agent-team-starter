# DESIGN.md · Agent team for Ecoalf (Spain)

Approved by: Chandine, 10 Dec 2026. Version: v1.

## 1. The job
Campaign objective: sales, meaning first purchases from new customers in Spain, in a 4-week January campaign right after the gift season, with 3,000 euros (illustrative). Audience: urban adults in Spain aged 28 to 45 who care about sustainability, are willing to pay more for durable, well-designed clothes and buy gifts; gift season is the moment to convert them. Buyer types are split: gift buyers, outdoor users, urban professionals. Mandatory story: Hilo del Mar, using only figures published on ecoalf.com (BRAND.md, consulted 10 Dec 2026).

The three jobs this team covers (BRAND.md section 4), in order:
1. Audience research (first: jobs 2 and 3 build on its file).
2. Campaign design: idea, budget split marked (illustrative), digital concepts (email, paid social, search), 4-week calendar.
3. Measurement: KPIs with formulas and illustrative targets, plus a claims check of jobs 1 and 2.

## 2. Team
| Agent | Owns (one output file) | Reads | Preloaded skills (source) | Tools | Model |
|---|---|---|---|---|---|
| audience-researcher | `runs/<run>/audience-researcher.md` | BRAND.md, CAMPAIGN-BRIEF.md, public web sources | none (method adapted from customer-research, see section 7) | Read, Write, Glob, WebSearch, WebFetch | sonnet |
| campaign-planner | `runs/<run>/campaign-planner.md` | BRAND.md, CAMPAIGN-BRIEF.md, audience-researcher.md | none | Read, Write, Glob | sonnet |
| measurement-checker | `runs/<run>/measurement-checker.md` | BRAND.md, CAMPAIGN-BRIEF.md, audience-researcher.md, campaign-planner.md | none | Read, Write, Glob | sonnet |
| blind-judge (provided) | `runs/<run>/REVIEW.md` (saved by the orchestrator) | `runs/<run>/blind/PLAN.md`, DESIGN.md section 4, BRAND.md | none | Read, Glob, Grep | sonnet |

Every specialist owns an output nobody else writes (D1, D2). The checker never writes copy; the planner never checks claims.

## 3. Workflow
All steps are sequential: each agent reads the files of the agents before it (D4). No step runs in parallel.

1. Brief: `briefs/CAMPAIGN-BRIEF.md` (people).
2. audience-researcher → `runs/<run>/audience-researcher.md`: the three buyer types, one Ecoalf-specific insight per type with a confidence label, Sources with dates.
3. campaign-planner → `runs/<run>/campaign-planner.md`: idea and key message, budget split marked (illustrative) for the group to decide, one concept per channel (email, paid social, search) with its material and source claim, 4-week calendar, risks.
4. measurement-checker → `runs/<run>/measurement-checker.md`: one KPI per channel with formula and target marked (illustrative), and a claims table that traces every claim in steps 2 and 3 to BRAND.md or flags it for the brand owner.
5. Orchestrator (`/run-campaign`) assembles `runs/<run>/CAMPAIGN-PLAN.md` without adding facts, and a blind copy `runs/<run>/blind/PLAN.md`.
6. blind-judge → `runs/<run>/REVIEW.md`, scored against section 4.
7. HUMAN GATE → `runs/<run>/GATE.md`: the brand owner, Omar (exercise role), writes `Decision: approve / revise / reject` and `Decided by:`. No agent fills it.

## 4. Quality bar
Each criterion scored 0-2 by blind-judge (maximum 10). Ship rule: total at least 70% (7/10) and no criterion at 0.

1. Insight: one specific insight about urban adults in Spain aged 28 to 45 who buy gifts, split by buyer type (gift buyers, outdoor users, urban professionals), built only from public sources and cited; a competitor could not reuse it unchanged.
2. Concepts: every channel concept (email, paid social, search; digital only) is on-brand (thoughtful, practical, earnest) and uses no scarcity or discount device.
3. Source: each concept names its material and the source claim it relies on.
4. KPIs: every KPI has a formula and stated assumptions marked (illustrative).
5. Claims: every claim is traced to a source or flagged for the brand owner, and checked by a different agent from the one that wrote it.

## 5. Human gates and autonomy
Autonomy for v1: draft only. No self-correction rounds; each agent runs once (one retry only if it fails).

| Decision | Who | Never an agent because |
|---|---|---|
| Final campaign approval (GATE.md) | Brand owner: Omar (group member playing the brand owner role for this exercise; not the real Ecoalf owner) | It commits the brand publicly |
| Any environmental, B Corp or donation claim | Brand owner: Omar (group member playing the brand owner role for this exercise; not the real Ecoalf owner) | Greenwashing and legal risk (BRAND.md section 3 and 5) |
| Budget split between channels | The group: <names, to be filled by the group> | Real money and trade-offs; agents only propose a split marked (illustrative) |
| Team design v1 | Chandine (approved 10 Dec 2026) | Logged in log/DECISIONS.md |
| Rules moved to "Approved rules" in CLAUDE.md | A named person | D9 |

## 6. Rules
Given rules that apply: D1 (3 specialists + judge), D2 (one file each), D3 (blind-judge scores; no specialist scores itself), D4 (handoffs are files), D5 (Read, Write, Glob; web tools only for the researcher; no Bash, no tool to publish, send or spend), D6 (ends at the human gate), D7 (sources or "(illustrative)"), D8 (sonnet everywhere, no larger model), D9 (lowest criterion → at most one proposed rule in log/LEARNINGS.md), D10 (adapted method cited in section 7).

Our rules (GROUP 3):
1. Every KPI has a formula and its assumptions are marked (illustrative). Owner: measurement-checker. Checked by: blind-judge (criterion 4).
2. The agent that checks claims and KPIs is never the agent that made them. Claims of researcher and planner are checked by measurement-checker; KPIs of measurement-checker are checked by blind-judge.
3. Every channel concept names its material and the source claim it relies on, and uses no scarcity or discount device. Owner: campaign-planner. Checked by: measurement-checker and blind-judge (criteria 2 and 3).
4. Agents never decide the budget split: the plan proposes a split marked (illustrative), with its assumptions, and the group decides it. Owner: campaign-planner.

Plus CLAUDE.md approved rule R1: every channel recommendation names one KPI with its formula and a target marked (illustrative).

## 7. External skills used
No external skill is installed or preloaded. One method is adapted into an agent's own instructions:

| Skill | Repo and path | Scout score /10 | Test result vs baseline | Approved by |
|---|---|---|---|---|
| customer-research (adapted, not imported: confidence label per insight and the B2C source guide, rewritten in audience-researcher.md) | coreyhaines31/marketingskills, skills/customer-research (MIT) | 10 | +1 over BASE (AI judge), -0.5 (human judges); below the +2 threshold, so "adapt" | Marta (adapt, scout Stage 4) |
| icp-research | thatrebeccarae/claude-marketing, skills/icp-research (MIT) | 8 | -1 vs BASE (judge and humans) | not used: rejected by Marta |

## 8. Risks and how the design handles them
1. Invented or unpublished impact figures (greenwashing). Control: only BRAND.md figures for Ecoalf; measurement-checker traces every claim or flags it for the brand owner; blind-judge criterion 5; the brand owner signs any environmental claim.
2. Instructions hidden in web pages read by the researcher (prompt injection). Control: only the researcher has web tools; its instructions treat page text as data and require a source and date for each fact; the checker has no web access, so anything not in BRAND.md is flagged for a person rather than accepted.
3. Generic output that Patagonia could reuse, or one audience block. Control: buyer types split in research and concepts; Hilo del Mar is mandatory; blind-judge criteria 1 and 2.

## 9. Cost note
Per run: 3 specialist calls + 1 blind-judge call = 4 subagent calls, all `sonnet`, sequential (at most 1 running at a time; within the limit of 3). Plus one assembly step by the orchestrator. Worth it versus one agent because it separates the maker from the checker (GROUP 3 rule 2, D3) and gives each job a fresh context; the scout test showed that one generalist with no checks scores about the same as a skill, so the gain must come from the checks, not from more text.

Prepared with Claude (Anthropic) agents; reviewed by Chandine.
