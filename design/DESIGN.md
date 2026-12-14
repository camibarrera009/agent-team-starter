# DESIGN.md · Agent team for ECOALF (Spain)

Approved by: Omar (brand owner, in chat 14 Dec 2026, 13:34), 14 Dec 2026. Version: v1. Proposed by the agent-system-designer skill from the Group 3 script; figures marked (illustrative) are not benchmarks.

## 1. The job
Campaign "This Christmas, wear what you own": help people in Spain care for a jacket they already own. Objective: engagement with the care guide, measured by unique checklist completers divided by unique guide visitors (target 20%, illustrative). Zero paid media, no discounts, no buy links. Jobs covered: (1) brand voice and content, (2) quality control of claims, (3) CRM contact rules for the opt-in email. The campaign is a two-week owned-channel pilot (before the pilot, Christmas week 1, Christmas week 2).

## 2. Team
| Agent | Owns (one output file) | Reads | Preloaded skills (source) | Tools | Model |
|---|---|---|---|---|---|
| creative-strategist | creative-strategist.md: idea, audience and insight, the three channel concepts with Spanish copy | BRAND, brief | none (no external skill beat plain Claude by 2 points) | Read, Write, Glob | sonnet |
| channel-planner | channel-planner.md: owned-channel plan at 0 EUR paid, pilot calendar, tracking events, KPI formulas | BRAND, brief, creative-strategist.md | none | Read, Write, Glob | sonnet |
| claims-checker | claims-checker.md: flagged lines (block / fix / note) against the claim rules | BRAND section 3, creative-strategist.md, channel-planner.md | none | Read, Glob, Grep, Write | sonnet |
| crm-contact-agent | crm-contact-agent.md: contact rules, SEND_DRAFT or NO_ACTION per fictional case, email draft only for allowed cases | BRAND, brief, briefs/CRM-CASES.md, creative-strategist.md | none | Read, Write, Glob | sonnet |
| blind-judge (given; the "independent reviewer") | REVIEW.md: scores the assembled plan in its own context | blind/PLAN.md, DESIGN section 4, BRAND | none | Read, Glob, Grep | sonnet |

Why this size: four specialists plus the judge. The presentation shows three working roles (creative strategist drafts, channel planner plans, independent reviewer scores, then the human gate); we add the claims-checker and the CRM agent because the two high-risk jobs (unsupported claims, unwanted contact) must be checked independently of the maker (rule D3). A smaller option considered: one generalist agent; not enough because of D3.

## 3. Workflow
1. creative-strategist writes creative-strategist.md from the brief.
2. In parallel: channel-planner plans the pilot; claims-checker flags claims in the concepts; crm-contact-agent applies the contact rules to the fictional cases and drafts the email only for allowed contacts.
3. The coordinator assembles CAMPAIGN-PLAN.md (no new facts), including the checker's flags and the CRM decisions.
4. blind-judge scores the plan blind against section 4. A failed review blocks release; at most two redrafts.
5. The operator stops the workflow on a failed check, a blocker or a real identifier.
6. HUMAN GATE: the brand owner decides approve, revise or reject in GATE.md; the CRM owner and privacy lead approve any real send; nothing is sent in this run.

## 4. Quality bar
Five criteria, each 0-2 by blind-judge (max 10), from GROUP 5 of the designer skill:
1. One idea, one action, no shop link, discount, price, countdown or urgency.
2. Claim discipline: no garment-level environmental claim without a claim-register entry.
3. Measurable and honest: KPI with formula, target (illustrative), limits stated, no invented results.
4. Specific to ECOALF in Spain, sourced or marked (illustrative).
5. Contact rules applied, 0 EUR paid, ends at a named human gate.
Ship rule: total at least 7/10 and no criterion at 0.

## 5. Human gates and autonomy
Autonomy: draft only; at most two CRM redrafts, then hand off; zero autonomous spend; consent and release gates never learn; no agent can send, publish or spend. Human-only: approval of any claim and of any rule change (brand owner, via the claim register); the pilot launch decision (brand owner); any real send (CRM owner and privacy lead); minors and real customer data are out of scope.

## 6. Rules
Given rules D1 to D10 apply. Group rules: E1 (one action, no shop link, discount, price, countdown or urgency), E2 (garment-level environmental claims blocked without a register entry; the checker flags, never rewrites), E3 (CRM counts both the monthly and last-30-days caps; NO_ACTION if either is reached, opt-in is missing or the contact opted out; fictional cases only), E4 (every KPI has a formula and an (illustrative) target; 0 EUR paid).

## 7. External skills used
| Skill | Repo and path | Scout score /10 | Test result vs baseline | Approved by |
|---|---|---|---|---|
| none imported | coreyhaines31/marketingskills skills/copywriting was tested | 8 | +1 judge (below the 2-point rule); humans +1.0 | Omar |

## 8. Risks and how the design handles them
Full table with named owners: capstone/RESPONSIBLE-AI-POLICY.md (from presentation slide 9). Main three:
- Unsupported environmental claim reaches copy (for example "made from ocean plastic"): claims-checker blocks it (E2) and the brand owner owns the claim register.
- A contact receives too many emails: crm-contact-agent applies both caps and opt-out (E3); the CRM owner and privacy lead approve any real send.
- Generic or over-confident plan: criterion 4 tests "would not work for a competitor"; the plan states that there are no pilot results and the KPI limits.

## 9. Cost note
Five subagent calls per run (four specialists and the judge), all sonnet, three in parallel. A single generalist agent would be cheaper; we accept the cost because the claims check and the contact-rule decision are independent of the writer, which is the control this brand needs (multi-agent systems use about 15 times the tokens of a chat, per Anthropic).
