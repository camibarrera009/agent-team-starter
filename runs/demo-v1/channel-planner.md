# Channel planner · ECOALF Spain · run demo-v1

Status: draft plan for people. Planned, not run. Nothing is published, sent, spent or approved. There are no pilot results. Spanish copy is proposed copy, needs local review before release in Spain.

## 1. Channel plan

Paid media budget: 0 EUR. No budget is requested. Effort and tracking set-up are listed instead of a budget.

| Channel | Role | The one action | Effort (people, not money) | Tracking set-up |
|---|---|---|---|---|
| Organic Instagram carousel "This Christmas, wear what you own" | Reach owners of an ECOALF jacket; point to the guide | Save the care steps | Copy and style approval; claim-register check; one post and one profile link update, done by a person | Saves counted from Instagram's native insights, aggregate only |
| Care guide page "Take care of the jacket you already own" | Core piece; carries the KPI | Complete the checklist | Page and checklist build; mobile test; claim-register check | Events: `guide_view` (unique visitor), `checklist_start`, `checklist_complete` (unique completer). Aggregate, deduplicated, no personal data, no user-level export |
| One opt-in email "Your jacket is already home" | Reach opted-in contacts; one link to the guide | Open the guide (one link) | Contact-rule check (opt-in, monthly cap, last-30-days cap, opt-out); copy approval; send done by the CRM owner only | Event: `email_click_guide` counted in aggregate; delivered count from the email platform |

Out of scope: all paid media, influencer and affiliate codes, marketplaces, programmatic and retargeting, TikTok and haul content, and any shop or buy link (source: brand/BRAND.md section 3). The plan has no discounts, countdowns or urgency.

Tracking events are named so that the guide link from Instagram and from the email can be told apart in aggregate (for example a source label `instagram` or `email`). The labels count visits only and hold no personal data.

## 2. Calendar

Exact dates are set by the brand owner. Planned, not run.

**Before the pilot**
- Approve copy and style (brand owner): Instagram carousel, guide page, email, all es-ES lines.
- Run the claim-register check on every line, including whether "Give it another winter." implies garment life (flagged by the creative strategist; the group decides any change).
- Verify the generic care steps against the care label wording (brand owner).
- Test mobile access to the guide page and the checklist on common phones.
- Test the three tracking events with test sessions only. Confirm that `checklist_complete` cannot fire without `guide_view`, that repeat visits are deduplicated, and that zero visitors displays N/A.
- Confirm the CRM contact rules and the contact list with the CRM owner and privacy lead.
- Brand owner signs the launch decision in GATE.md.

**Christmas week 1**
- Publish the Instagram carousel and add the guide link to the profile (a person publishes, after the gate).
- Send the one opt-in email only after consent and contact checks pass; if any rule blocks, the result is NO_ACTION and nothing is sent.
- Monitor aggregate visits, completions and saves. Read comments and messages for complaints.

**Christmas week 2**
- Review aggregate completions and saves.
- Resolve any serious complaint before any follow-up. No follow-up send or extra post while one is unresolved.
- Write up the aggregate result for the group, clearly labelled as pilot data once real, and separate from the illustrative targets below.

## 3. KPIs with formulas

**Primary KPI**
- Formula: `100 x unique checklist completers / unique guide visitors`
- Target: 20% (illustrative; carried over from the earlier pilot plan, not a result).
- Example only: 200 completers / 1,000 visitors = 20% (demo numbers, not data).
- Counts are aggregate and deduplicated over the two pilot weeks (not per week and not per person).
- Completers cannot exceed visitors; if a count shows otherwise, the tracking is faulty and the figure is not reported.
- Zero visitors shows N/A, not 0%.

**Secondary indicator:** Instagram saves of the carousel, aggregate and deduplicated over the two pilot weeks. Target 100 saves (illustrative).

**Supporting indicator (email):** `100 x unique clickers / delivered emails`. Target 10% (illustrative). Shown only if the email is actually sent.

**What the KPI cannot tell**
- It does not show purchases avoided or longer garment life; that needs a separate study.
- It does not show whether care behaviour changed after the checklist, or whether people understood it.
- It does not separate owners of an ECOALF jacket from other visitors.
- Saves show interest, not use.

## 4. Risks

1. **Claim or tone slip.** A line could imply garment life, an environmental claim or pressure. Mitigation: claim-register check on every line before use; block, do not rewrite; brand owner decides.
2. **Tracking unreliable on mobile.** Duplicate or missing events would distort the KPI. Mitigation: pre-pilot tests; completers above visitors means the figure is withheld.
3. **Contact-rule or complaint problem.** An email to a contact who has not opted in, or hit by a cap, or an unresolved serious complaint. Mitigation: CRM rules before any send, NO_ACTION when blocked, and pause on any unresolved serious complaint.

## 5. Human gate

| Decision | Who decides |
|---|---|
| Approve every claim and all copy; claim register | Brand owner |
| Launch the pilot and set exact dates | Brand owner (signs in GATE.md) |
| Any change to the rules | Brand owner only |
| Approve any real email send and the contact list | CRM owner and privacy lead |
| Pause or continue after a serious complaint | Brand owner, with the CRM owner and privacy lead when the email is involved |
| Any future budget allocation | The group (real money) |

Agents prepare and propose. No agent publishes, sends, spends or approves.

## 6. Sources and assumptions

Sources (all accessed 14 Dec 2026):
- brand/BRAND.md (Group 3 capstone script; brand owner confirmation pending per its status line).
- briefs/CAMPAIGN-BRIEF.md (run launch-v1 brief, applied to run demo-v1).
- runs/demo-v1/creative-strategist.md (concepts and copy, draft).

Assumptions:
- Guide completion target 20% (illustrative; carried over from the earlier pilot plan, not a result).
- Instagram saves target 100 (illustrative).
- Email click-through target 10% (illustrative).
- Event names and the source labels are a proposed set-up (illustrative), to be confirmed by whoever builds the page.
- No pilot results exist; every number above is a target or a demo example.

Prepared with Claude (Anthropic) agents; reviewed by <names to be added by the group>.
