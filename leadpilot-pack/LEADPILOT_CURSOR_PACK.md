# LeadPilot: Lead Gen + Outreach + Sales Tracker (Cursor Build Pack)

End goal: a salesperson picks Industry + Region + Segment, gets scored leads, launches a personalised email sequence in 3 clicks, replies get handled automatically, a voice agent reminds prospects about meetings, and a report shows pipeline and sales.

---

## 1. Workflow (the whole machine on one screen)

```
 1 FIND            2 STORE & SCORE      3 REACH OUT            4 LISTEN & HANDLE
 Industry          Lead Manager         AI-written email       Reply arrives
 Region     --->   dedupe + enrich ---> step 1, 2, 3     ---> AI reads it, tags it:
 Segment           score 0-100          (stops on reply)       interested / question /
 (CSV/Apollo/                                                  not now / no / unsub / OOO
  Places)                                                              |
                                                                       v
 8 REPORT          7 WIN / LOSE         6 MEET + VOICE         5 BOOK
 funnel, revenue <--- deal value    <--- Voice agent calls <--- Booking link sent,
 by industry/region   stage moves         24h + 1h before        meeting saved,
                                          confirm / reschedule    score jumps
```

Pipeline stages: New -> Contacted -> Engaged -> Meeting Booked -> Proposal -> Won / Lost / Disqualified

---

## 2. Lead Score Matrix (0-100, rules-based v1)

**A. FIT: "Are they the right company?" (max 50)**

| Signal | Points |
|---|---|
| Industry = your Tier A / Tier B / other | 15 / 8 / 0 |
| Company size 20-500 / 5-19 or 501-2000 / other | 10 / 6 / 2 |
| Region = target / adjacent / other | 5 / 3 / 0 |
| Title: Founder, C-level, VP / Director, Head / Manager / other | 10 / 7 / 4 / 1 |
| Need signal (hiring developers, old website, no app, new funding, legacy stack): 5 each | up to 10 |

**B. INTENT: "Are they showing interest?" (max 50)**

| Signal | Points |
|---|---|
| Email opened (first / repeat) | +3 / +2 (max 6) |
| Link clicked | +8 |
| Visited pricing or case-study page | +10 |
| Reply: interested / question / not now | +25 / +12 / +3 |
| Voice call answered | +10 |
| Meeting booked / confirmed on call | +30 / +10 |

**C. Penalties**

| Signal | Points |
|---|---|
| No activity for 14 days | -5 each period |
| Free email domain (gmail etc.) | -10 |
| Hard bounce / unsubscribe / "not interested" | Score = 0, suppressed, stop all messages |

**Bands:** HOT 70+ (alert human, call today) | WARM 40-69 (keep sequence running) | COLD <40 (slow nurture)

**v2 (after 50+ won/lost deals):** replace weights with a logistic regression trained on your own wins. Show "chance to convert %" instead of points.

---

## 3. Cursor Prompt (paste into Cursor as one message)

```
ROLE
You are a senior full-stack engineer. Build "LeadPilot", a LIGHT, very user-friendly web app that helps a software development company find leads, email them with AI-personalised messages, handle replies, remind prospects of meetings by voice call, and report sales.

END GOAL
A salesperson opens the app, picks Industry + Region + Segment, gets scored leads, launches a personalised email sequence in 3 clicks, sees replies handled automatically, and sees pipeline and sales in one dashboard. Optimise every decision for: simple, fast, runs with `npm i && npm run dev`, no Docker, no Redis.

STACK
Next.js 14 (App Router) + TypeScript, Tailwind + shadcn/ui, Prisma + SQLite (schema must be Postgres-compatible), Zod for validation, a `jobs` table plus a /api/cron/tick route (called by node-cron locally, by a scheduler in production) instead of a queue server, Anthropic SDK for AI, Resend for email (nodemailer SMTP fallback), Vapi for voice calls.

PROVIDER PATTERN (important)
Every external service sits behind an interface with a MOCK and a REAL implementation. Default = MOCK so the whole app works with zero API keys.
- LeadProvider: CsvProvider (works now), MockProvider (generates realistic fake leads for the chosen industry/region/segment), ApolloProvider (stub with TODO)
- EmailProvider: ConsoleProvider (logs the email and simulates open/click/reply), ResendProvider
- VoiceProvider: MockVoice (logs the script, simulates outcome), VapiProvider
- LLM: Claude via Anthropic SDK; if no key, fall back to simple templates
Switch with env vars in .env.example.

DATA MODEL (every table has workspaceId so it can become multi-tenant SaaS later)
Workspace, User, Lead (name, title, email, phone, company, industry, region, segment, size, source, stage, score, scoreBand, ownerId, timezone, status), ScoreEvent (leadId, reason, points, createdAt), Campaign (name, filters, status), SequenceStep (campaignId, dayOffset, subjectTemplate, bodyTemplate), Message (leadId, direction, subject, body, status, sentAt, openedAt, clickedAt), Reply (messageId, intent, confidence, handledBy), Meeting (leadId, startsAt, status, reminder24hAt, reminder1hAt), VoiceCall (meetingId, status, outcome, transcript), Deal (leadId, value, stage, closedAt), Suppression (email, reason), Job (type, payload, runAt, status, attempts), Setting (key, json).

MODULES AND SCREENS (6 screens, sidebar navigation)
1. Dashboard: KPI cards (leads, emails sent, reply rate, meetings booked, pipeline value, won revenue), funnel chart, hot-leads list, "needs your attention" list.
2. Find Leads: a 3-field form (Industry, Region, Segment: Startup / SMB / Mid-market / Enterprise) + "Find 50 leads". Shows a preview table with score; "Add to Lead Manager" button. Also CSV upload. Dedupe by email + company domain.
3. Lead Manager: table with filters (stage, band, industry, region, owner), kanban toggle by stage, bulk actions. Click a lead -> side panel with timeline of every email/open/click/reply/call and a "Why this score?" breakdown.
4. Campaigns: pick a lead filter + a sequence of 3-4 steps. AI generates personalised subject and body per lead using company, role, industry, and our solution (variables + one custom opening line). Show a preview for 3 sample leads before launch. Toggle "Approve each email first" (default ON).
5. Inbox: replies grouped by AI intent. Each shows the suggested action; one-click "Approve & send" for AI draft replies.
6. Meetings and Voice: calendar list, reminder status, call outcomes, transcript snippets. Plus Reports: funnel, rates by industry/region/segment/campaign, score-band distribution, pipeline vs won, CSV export.
Plus a Settings page: ICP definition (tier A/B industries, target regions, sweet-spot size), sending limits, working hours, sender identity, scoring weights (editable JSON form), provider switches.

SCORING (implement exactly, make weights editable in Settings, store every change as ScoreEvent)
Score 0-100 = FIT (max 50) + INTENT (max 50) - penalties.
FIT: industry tier A/B/other = 15/8/0; size 20-500 =10, 5-19 or 501-2000 =6, else 2; region target/adjacent/other = 5/3/0; title founder/C-level/VP =10, director/head =7, manager =4, other =1; need signals (hiring devs, old site, no app, funding, legacy stack) 5 each, max 10.
INTENT: open +3 (repeat +2, max 6); click +8; pricing/case-study visit +10; reply interested +25 / question +12 / not now +3; call answered +10; meeting booked +30; confirmed on call +10.
PENALTIES: -5 per 14 days idle; free email domain -10; bounce/unsubscribe/not-interested = score 0 + suppressed + all sends stopped.
BANDS: HOT >=70, WARM 40-69, COLD <40. Moving into HOT creates a notification and a task for the owner. Put this in lib/scoring.ts with unit tests.

EMAIL AUTOMATION
- Sequence runner reads Job rows; sends only inside the prospect's working hours (use lead timezone), respects a daily cap (default 30/day, ramp-up setting), and 1 email per lead per 2 days minimum.
- Every email includes an unsubscribe link and sender address. Suppression list is checked before EVERY send.
- Open tracking = pixel route, click tracking = redirect route. Both create ScoreEvents.
- A reply (webhook or IMAP poll) immediately cancels the remaining steps for that lead.

REPLY HANDLING (AI intent classifier, return JSON {intent, confidence, summary})
intents: interested, meeting_request, question, not_now, not_interested, unsubscribe, out_of_office, bounce.
Actions: interested/meeting_request -> send booking link, create Meeting placeholder, notify owner. question -> AI drafts an answer from the company knowledge base in Settings; needs human approval if confidence < 0.8. not_now -> snooze 45 days. out_of_office -> pause 7 days. not_interested/unsubscribe -> suppress. bounce -> mark invalid. Always log to the timeline.

VOICE AGENT
When a Meeting exists, schedule two jobs: 24h and 1h before. VoiceProvider.call(lead, script) with a short friendly script: greet by name, mention the company and meeting time, ask "Can you still make it?", handle confirm / reschedule / cancel. Webhook returns outcome -> update Meeting, add ScoreEvent, notify the owner on reschedule or cancel. If the call is unanswered twice, send a reminder email instead. Never call numbers on the suppression list or outside 9am-7pm local time.

GUARDRAILS
Dry-run mode ON by default (nothing real is sent). Daily caps. Suppression checks. Audit log. Secrets only in env. Rate-limit the API. Never invent facts about a prospect: if data is missing, personalise only with what is known.

UI RULES
Clean, light, plain English labels (no jargon). Every screen has an empty state with one clear next action, loading skeletons, and toasts. Mobile-friendly. Keyboard-friendly tables. Score shown as a coloured chip with a tooltip of reasons.

SEED DATA
Provide `npm run seed`: 1 workspace, 150 realistic mock leads across 5 industries and 3 regions, 2 campaigns, ~300 messages and events, 10 replies of mixed intent, 6 meetings, 4 deals, so the dashboard looks alive on first run.

BUILD IN PHASES. Finish each phase, run it, tell me what to click to test, then STOP and wait for my "go".
Phase 1: project setup, schema, seed, Settings, Dashboard shell.
Phase 2: Find Leads (mock + CSV), Lead Manager, scoring engine + tests.
Phase 3: Campaigns, AI personalisation, sequence runner, tracking routes (Console email provider).
Phase 4: Inbox, reply classifier, automatic actions.
Phase 5: Meetings, voice reminders (mock), Reports, CSV export.
Phase 6: real providers (Resend, Vapi, Apollo) behind env flags + README with deploy steps.

ACCEPTANCE TEST (must pass at the end)
1. Fresh clone -> `npm i && npm run seed && npm run dev` shows a populated dashboard.
2. Choose "Fintech / India / SMB" -> get 50 scored leads -> add to manager.
3. Launch a 3-step campaign with approval ON -> preview, approve, see simulated opens/clicks/replies in the timeline.
4. A simulated "interested" reply triggers booking link + Meeting + score jump + HOT notification.
5. Meeting creates 24h and 1h voice reminder jobs; mock call outcome updates the meeting.
6. Reports show funnel, rates by industry/region, pipeline vs won, and export CSV.
```

---

## 4. Why this build is light
- One codebase, one SQLite file, zero infrastructure on day one.
- Mock mode first: you demo the full flow before paying for any API.
- Real services are switched on later, one at a time: Resend (email), Vapi (voice), Apollo (leads), Cal.com or Google Calendar (booking).

## 5. Rough running cost once live (small team)
Resend $20/mo, Vapi about $0.10-0.15/min of calls, Apollo from $49/user/mo, Claude API a few dollars per 1,000 emails, hosting $0-20/mo.
