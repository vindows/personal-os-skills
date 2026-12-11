# Friday Follow-ups — Dec 11, 2026

**Run mode:** auto (degraded — no skill config file found; running on fallback logic)
**Window:** Nov 20–Dec 11, 2026
**Sources:** Slack (DMs + channels), Gmail (inbox unread), Granola (20 meetings)

---

## TL;DR
12 open loops where someone is waiting on Vinod. 2 items are overdue today. BCD deal has 3 live threads running in parallel (users to add, Logan capability summary, data model request). Gartner questions due TODAY before the Dec 14 consultation.

---

## 1. Slack — People Waiting on Vinod

| # | Who | Channel | Ask | When | Draft reply |
|---|-----|---------|-----|------|-------------|
| 1 | **Sriram Kumar** | `#tellius-product-decisions` | "Did you get a chance to review?" — a direct follow-up ping, no prior context visible | Dec 11 (TODAY, 2:56 AM) | "Yes, reviewing now — will share thoughts shortly." |
| 2 | **Shashank L** | `#tellius-product-decisions` | Two Snowflake questions: (a) how to tell gold from silver tables in a client's Snowflake? (b) for clients with gold tables + ARDs, is the model built on gold or normal tables? Also: "could you share the Drive folder with the skills?" | Dec 10 | "(a) Gold tables are typically named/tagged by convention (e.g., `gold_` prefix, schema separation) or identifiable via the client's data catalog — confirm with their data team. (b) Model should build on silver/normal tables; gold/ARD is used to validate the KCM we produce from silver — that's the pitch. Drive folder: [link]." |
| 3 | **Ajay** | Group DM (Ajay/Vinod/Abhishek) | "Could you please share your thoughts on this" — links to a post in `#tellius-product-decisions` | Dec 10 (18:15) | "Looking at it now — will respond in the channel." |
| 4 | **Ajay** | `#tellius-product-decisions` | "@Vinod @Shashank Please let me know your thoughts." — on the sales pitch artifact/GTM approach Ajay posted | Dec 10 (18:14) | "Ajay — the 3-segment pitch structure looks solid. The procurement/channel/GTN segmentation makes sense. One addition: the 'why Tellius' column should include a 6-month lead point vs ThoughtSpot on unified chat + app creation — that's the offense move Nick flagged as missing." |
| 5 | **Ajay** | Group DM (Ajay/Shashank/Vinod/Abhishek) | Nick said Teammates UX doesn't feel crisp; artifacts in history not visible enough. "Abhishek and Vinod — can you share a few [thoughts/examples]..." | Dec 10 (18:04) | "Aligning on this — we talked about moving toward Grok-style UX (answer surfaced, attribution hidden). Sriram is building a master prototype with our inputs. Will share once I've reviewed it. Claude's approval flow is a good benchmark for the approval card layout specifically." |
| 6 | **Savannah Miller** | `#bcd-travel` | 3 rapid pings (13:13–13:35): **URGENT** — Amit from BCD asked to add two users to POC instance ASAP: Andres Hernandez (Andres.Hernandez@bcdtravel.com) and Jaume Bellaescusa (jaume.bellaescusa@bcdtravel.eu). Third ping: "is the answer yes to this?" | Dec 10 (ASAP) | "On it — adding both now. Will confirm once done." Then action: add users, reply to confirm. |
| 7 | **Sriram Kumar** | Group DM (Shashank/Sriram/Vinod) | "Quick check on the above one" — follow-up on something unresolved from earlier that day | Dec 10 (11:18) | "Sorry for the delay — what's the status on [item]? Can sync briefly if easier." |

---

## 2. Email — Threads Needing Attention

| # | From | Subject | Context | Draft reply |
|---|------|---------|---------|-------------|
| 8 | **Qualysec** (ayush@qualysec.com) | "Qualysec \| Initiating VAPT for Tellius Web Application" | VAPT has started (cc'd Vinod, Sriram, Shashank, Rakesh). Service Agreement thread from prior run was pending. Need to confirm PO approval and NDA/SLA coordination. | No direct reply needed from Vinod — but check with Sriram: "Sriram — is the Qualysec NDA/SLA signed? They've initiated the VAPT. Confirm PO is in place and loop in Shashank on remediation planning once the pentest report arrives." |
| 9 | **Jacob Wuttke / Gartner** | "Gartner + Tellius - Forward-Looking Partnership Strategy & Alignment" | Sent to Abhishek, Amanda, cc Vinod. This thread is the follow-up from the Dec 9 meeting. Jacob needs responses to Animesh consultation questions **before today (Dec 12)**. | Vinod's action is to review the questions (see item #10 below) — this email thread doesn't need a separate reply from Vinod. |

---

## 3. Meeting Action Items (Granola)

| # | Action | Meeting | Due | Draft / next step |
|---|--------|---------|-----|-------------------|
| 10 | **⚠️ OVERDUE TODAY — Review Animesh Gandhi consultation questions** (Vinod + Abhishek) | Gartner + Tellius meeting, Dec 9 | **TODAY — before Dec 12** | Jacob needs responses to brief Animesh ahead of the Monday Dec 14 1 PM EST consultation. Questions cover: pharma agentic AI adoption, capability/governance gaps in pharma workflows, dedicated platforms vs. custom AI. Reply to Jacob: "Jacob — reviewed the consultation questions. Here are our priority angles: [1] pharma market access agentic workflows are early-stage but buying intent is real in coverage/payer areas; [2] governance gap = most pharma teams lack a semantic layer to anchor AI to — Tellius's KCM addresses this directly; [3] on dedicated vs. custom AI: dedicated wins on time-to-value but must demonstrate data governance. Happy to refine further before Monday." |
| 11 | **Prepare capability summary for Logan (BCD)** (Vinod) | INT BCD Pricing, Dec 10 | Before Dec 11 Doran meeting | Logan needs ammo to counter ThoughtSpot's positioning internally. 1-pager on capabilities NOT shown in the 45-min exec call: multi-source input (structured + unstructured + public benchmarks), write-back outputs (Salesforce, Ramp/Concur, SharePoint), on-the-fly app creation from uploaded Excel, persistent AI teammates vs. one-shot queries, semantic caching / unified chat vs. ThoughtSpot's current AI state. Send to Logan via Savannah. |
| 12 | **Request BCD data model and refresh schedule** (Vinod) | Weekly Plan, Dec 10 | This week | Needed to design semantic views and cross-view queries. Ping Amit or the BCD technical contact: "To move forward on the architecture design, we need your full data model and refresh schedule. Can you share the data dictionary/schema and confirm whether refresh cadence is 3-hour, 6-hour, or daily per dataset?" |
| 13 | **Review Madhukar's teammate memory and context doc** (Vinod + Abhishek) | Weekly Plan, Dec 10 | This week | Introduces tasks, skills, memory as first-class concepts. Backend not yet built. Reply to the doc/thread: flag which of tasks / skills / memory to prioritize first; recommend tasks (most visible to users) or memory (most requested in feedback) based on current signals. |
| 14 | **Test onboarding flow with team G Suite account** (Vinod) | Weekly Plan, Dec 10 | This week | Use existing team G Suite account to simulate a fresh-user mailbox connection; current POC UI appears static/unclickable. If it doesn't work, file a quick note for Sriram to investigate. |
| 15 | **Draft LinkedIn post on proactive customer savings** (Vinod) | Ajay/Vinod 1:1, Dec 8 | This week | Frame around a customer catching a savings signal (e.g., payer policy change) while not actively watching. Draft: "One of our customers saved [X] on a payer policy change last week — and they weren't even watching. Their AI teammate was. This is what 'proactive analytics' actually means in production." |

---

## Review by Hand

- **FDE account picks** — Vinod and Abhishek each to pick 2 accounts to run as primary FDEs (~40-45% deal time). Not urgent today but came up in Dec 8 Ajay 1:1.
- **FDE bootcamp scheduling** — Role-play sessions on pain decomposition. Timing constrained (Venkat in India, Manik out); revisit once Venkat is back.
- **Website copy trimming** — Mid-page sections at 60-65% of current word count; Teammates page is strong but homepage needs another cut. Not blocking anything urgent.

---

## Notes on This Run

- **Skill config file missing** — running in fallback mode; no `skills/friday-followups/` or `.claude/skills/friday-followups/` directory found in the repo.
- **Slack thread context**: Items 3, 5, 7 are partial — full thread context was not fetched. The drafts are directional; verify the referenced links/posts before replying.
- **No messages sent** — all items above are drafts only.
- **Previous run:** Nov 20, 2026. Items from that run (security docs for Abhishek/Amanda, multiplayer re-enable, context layer drafts for Ajay) are not re-listed unless they have fresh signals this week.
