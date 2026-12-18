# Friday Followups — 2026-12-18

**Window analyzed:** 2026-12-11 → 2026-12-18
**Plan horizon:** 2026-12-21 (Mon) → 2026-12-25 (Fri)
**Generated:** 2026-12-18T14:02:00Z
**Mode:** auto (dry-run — no config file found; calendar booking skipped)
**Sources:** Read AI + Slack + Gmail

---

## TL;DR

Ajay is blocked on two things **right now**: what manufacturing use case Vinod is demoing on Monday, and a response to the #tellius-product-decisions thread on multi-ERP procurement alignment. Five meeting action items from this week are unactioned. One email needs a same-day reply (Gartner, 1 pm EST today). One invoice needs routing.

- **Candidates considered:** 28 (11 meeting action items, 10 DMs/mentions, 7 email threads)
- **Todos accepted:** 15    **For review:** 2    **Dropped:** 11
- **Groups planned:** 6
- **Hours of work:** ~7.5 h estimated
- **Calendar booking:** skipped — no config file; run `friday-followups --reconfigure` to set up

---

## The Plan

> No calendar events created (dry-run due to missing config). Suggested blocks shown for reference.

---

### Group 1 — Monday AI Teammates Showcase Prep ⚡ URGENT

**Suggested block:** Mon 2026-12-21, 09:00–10:00 (60 min)

**Todos:**

- **Confirm manufacturing use case to Ajay** *(15 min)*
  - **Source:** [Slack Group DM — Ajay/Vinod/Abhishek](https://tellius-angularapp.slack.com/archives/C3T9P8ZA5/p1797600387051169) · Dec 18 05:37 PST
  - **Why this is for me:** Ajay directly asked Vinod by name which manufacturing use case he'll show on Monday, and who's working on it. No reply yet.
  - **Drafted reply:**
    > Hi Ajay — I'll be covering the [procurement / AP / ERP margin-leakage] use case on Monday. [Name] is helping build it out. Happy to sync briefly today if you want to align before the showcase.

- **Reply to #tellius-product-decisions thread on manufacturing/ERP alignment** *(30 min)*
  - **Source:** [#tellius-product-decisions](https://tellius-angularapp.slack.com/archives/C0BAV813ACC/p1797454506404319) · Dec 17 14:15 PST
  - **Why this is for me:** Ajay asked Vinod explicitly to respond to this thread on multi-ERP margin-leakage use cases (supplier overbilling, missed rebates, off-contract discounts). Vinod was pinged by name.
  - **Drafted reply:**
    > Ajay — agree with the framing. For Monday I'd anchor on the missed-rebate / off-contract discount angle since we have the clearest data story there. The supplier-overbilling case needs more preparation to be defensible in a live demo. Happy to discuss before Monday if useful.

- **Review the manufacturing brief Ajay posted in #sales** *(15 min)*
  - **Source:** [#sales](https://tellius-angularapp.slack.com/archives/C3T9P8ZA5/p1797600387051169) · Dec 18 05:26 PST
  - **Why this is for me:** Ajay posted a manufacturing brief and listed sales asks — Vinod needs to read it ahead of Monday.

---

### Group 2 — Trial Funnel & Onboarding Review

**Suggested block:** Mon 2026-12-21, 14:00–15:30 (90 min)

**Todos:**

- **Review onboarding end-to-end and report back to Ajay** *(60 min)*
  - **Source:** [Slack Group DM — Ajay/Shashank/Amanda/Vinod](https://tellius-angularapp.slack.com/archives/C0BAV813ACC/p1797454506404319) · Dec 17 20:12 PST
  - **Why this is for me:** Ajay replied to Vinod's initial note with "Let's review onboarding end to end so that every new user gets personalized setup and preloaded datasets, and reaches a wow moment fast." Expects a full follow-through, not just an acknowledgement.
  - **Drafted reply (after doing the review):**
    > Ajay — walked through the full onboarding flow. Here's what I found: [1] sign-up page lacks value framing and tracking, [2] trial runs v7.0 but teammates aren't enabled, [3] sample data is thin for new users. Proposed fixes: [a] enable teammates, [b] pre-populate with current sample sets, [c] add GA4 + session-ID handoff for tracking. I'll coordinate with engineering on the session-ID piece this week.

- **Check with engineering on session-ID preservation across trial handoff** *(15 min)*
  - **Source:** [Read AI — Ajay/Vinod 1:1](https://app.read.ai/analytics/meetings/01M9XK8ADDHFQDZSMD4TGW7661) · Dec 15
  - **Why this is for me:** Explicit action item from 1:1. Needed for GA4/Clarity tracking.

- **Enable teammates in the trial instance** *(15 min)*
  - **Source:** [Read AI — Ajay/Vinod 1:1](https://app.read.ai/analytics/meetings/01M9XK8ADDHFQDZSMD4TGW7661) · Dec 15
  - **Why this is for me:** Explicit action item from 1:1; Amanda is waiting to test.

---

### Group 3 — Prototype & UI Feedback

**Suggested block:** Tue 2026-12-22, 09:00–10:00 (60 min)

**Todos:**

- **Send prototype feedback to Abhishek / Sethulakshmy** *(30 min)*
  - **Source:** [Read AI — Weekly Product Sync](https://app.read.ai/analytics/meetings/01M9X6F3XJWXC7JWQ8QCMV2Y0Y) · Dec 15
  - **Why this is for me:** Explicit action item. Abhishek and Sriram are waiting on Vinod's reaction to the master prototype; Sethulakshmy needs to know which Claude artifact Vinod saved changes to.
  - **Drafted message:**
    > Sharing my feedback on the prototype: [1] Teammates homepage is too heavily weighted — artifacts and quick-actions are buried. [2] Typography/spacing still inconsistent across cards (multiple contributors, no overseer). [3] Chat/artifact layout needs cleanup — too much metadata exposed. Saving changes in Claude artifact [ID/link]. Recommend 48-hr cleanup sprint before Monday.

- **Pass feedback on interactive UI to the team** *(15 min)*
  - **Source:** [Read AI — Bi Weekly All Hands](https://app.read.ai/analytics/meetings/01M9TNNM08D33MD3TDW5549ZS0)
  - **Why this is for me:** Explicit action item from All Hands.

- **Send more detailed response on related-context discussion** *(15 min)*
  - **Source:** [Read AI — Weekly Plan](https://app.read.ai/analytics/meetings/01MA29CY1CM381SED1ZFKCDV8C) · Dec 18
  - **Why this is for me:** Vinod committed in this morning's Weekly Plan meeting to send a fuller write-up on related-context.

---

### Group 4 — Use Case Development (Procurement / AP / Jason)

**Suggested block:** Tue 2026-12-22, 10:30–12:00 (90 min)

**Todos:**

- **Develop the procurement use case** *(60 min)*
  - **Source:** [Read AI — AI Teammates Demo Review](https://app.read.ai/analytics/meetings/01M9TQE5J9BFK5VKM36R9GF5HV) · Dec 14
  - **Why this is for me:** Explicit action item assigned to Vinod. Nick is building use-case variations and needs Vinod's procurement piece.

- **Update the AP use case for the demo** *(15 min)*
  - **Source:** [Read AI — Weekly Product Sync](https://app.read.ai/analytics/meetings/01M9X6F3XJWXC7JWQ8QCMV2Y0Y) · Dec 15
  - **Why this is for me:** Explicit action item. Needed for the Monday showcase.

- **Prepare two-page use-case overview for Jason** *(15 min)*
  - **Source:** [Read AI — Weekly Product Sync](https://app.read.ai/analytics/meetings/01M9X6F3XJWXC7JWQ8QCMV2Y0Y) · Dec 15
  - **Why this is for me:** Explicit action item. Jason needs this for sales enablement.

---

### Group 5 — Gartner & Demo Sessions

**Suggested block:** TODAY (Fri 2026-12-18) — reply to Gartner email now; schedule Vetit session next week

**Todos:**

- **Reply to Jacob Wuttke (Gartner) confirming 1 pm EST today** *(5 min)*
  - **Source:** [Gmail — "Re: Gartner License Discussion & Finalization"](https://mail.google.com/mail/?authuser=vinod.iyengar@tellius.com#all/thread-f:1884920253054500420) · Dec 18 13:20 UTC
  - **Why this is for me:** Jacob emailed this morning asking if 1 pm EST still works and asking for agenda items. Meeting is at 10 am PT = 1 pm EST (today). Needs reply.
  - **Drafted reply:**
    > Hi Jacob — yes, 1 pm EST works. Looking forward to it. On our side, the main agenda items are: (1) clarifying the subscription options (Startup Tech vs Growth Tech) and pricing, (2) Q1 analyst-relations roadmap and briefing plan, (3) next steps on the pharma/agentic AI consultation. See you shortly.

- **Review demos with Ajay before Vetit presentation** *(30 min)*
  - **Source:** [Read AI — Bi Weekly All Hands](https://app.read.ai/analytics/meetings/01M9TNNM08D33MD3TDW5549ZS0)
  - **Why this is for me:** Explicit action item. Need to coordinate with Ajay.

- **Plan session to show product demos to Vetit** *(15 min)*
  - **Source:** [Read AI — Bi Weekly All Hands](https://app.read.ai/analytics/meetings/01M9TNNM08D33MD3TDW5549ZS0)
  - **Why this is for me:** Explicit action item. Session scheduling pending.

---

### Group 6 — Qualysec Pentest Invoice

**Suggested block:** Fri 2026-12-18 or Mon 2026-12-21 (15 min)

**Todos:**

- **Route Qualysec invoice #425 for Tellius Web App & GCP Pentest** *(15 min)*
  - **Source:** [Gmail — "Invoice for Tellius Web App & GCP Pentest"](https://mail.google.com/mail/?authuser=vinod.iyengar@tellius.com#all/thread-f:1884898898406427831) · Dec 18 07:40 UTC
  - **Why this is for me:** Sent directly to Vinod from accounts@qualysec.com (cc: Shashank, Sriram). Invoice for completed pentest; needs Vinod to approve/process or forward to finance.
  - **Drafted reply:**
    > Hi Qualysec — thanks for sending over Invoice #425. I'll route this for processing and you should hear from us within [2 business days]. If you have questions in the meantime, feel free to reach out.

---

## Review by Hand

- **Context work timeline commitment** — Vinod committed to telling stakeholders "context work lands by end of week" (Weekly Product Sync, Dec 15). Week has ended — unclear if this was communicated or delivered. Worth confirming with Abhishek/Shashank.
  - **Source:** [Read AI — Weekly Product Sync](https://app.read.ai/analytics/meetings/01M9X6F3XJWXC7JWQ8QCMV2Y0Y)

- **Anthropic QA1 API pause** — The Claude API in the QA1 workspace is paused until Jan 1, 2027. The Kaiya-Internal morning brief flagged this as an open decision item. No clear owner for the final call on whether to pay for extended access or absorb the pause.
  - **Source:** Kaiya-Internal DM summary · Dec 18

---

## Notes on This Run

- **Adapters used:** Messaging = Slack, Email = Gmail, Meetings = Read AI + Granola. Calendar = none (no calendar MCP connected, config missing).
- **Config status:** `.friday-followups-config.json` not found. Auto mode proceeded in analysis-only mode (no calendar events created). Run `/friday-followups --reconfigure` to set up and enable calendar booking.
- **Tier-2 transcript fetch:** 0 meetings (summaries + action items were sufficient)
- **Relevance cache hits:** 0 (no cache file)
- **Errors:** No config file — calendar booking skipped. No calendar MCP detected — booking not possible even with config.

---

*Generated by friday-followups skill (auto/dry-run). No run log written (requires config).*
*To enable full skill with calendar booking: run `/friday-followups --reconfigure` in an interactive session.*
