---
name: granola-recruiting-sessions
description: For structured recruiting — investment banking, consulting, sales & trading, HR and rotational programs — turn recorded firm info sessions, networking calls and coffee chats into one profile per firm: the people you met, what makes the firm different in their words, timeline and deadlines, "why this firm" talking points, and who to thank. Use for "/recruiting-sessions", "write up the Goldman info session", "what do I know about Bain", or "build my why-McKinsey answer".
---

# Recruiting sessions

Banking and consulting recruiting runs on a calendar and on names. Firms notice who came to their info session, who followed up, and who can say something specific in "why us". Over a season you'll hear from 20 firms and 60 people, and the details that separate one bulge-bracket bank or one strategy firm from the next blur within a week. This skill keeps one profile per firm and builds your answers from what people there actually told you.

**Never invent a name, a quote or a deadline.** Saying "when I spoke with Alex in the healthcare group…" in an interview, when it was someone else in a different group, is fatal. If a name or group wasn't clear, mark it.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Industry and track | IB summer analyst / MBB consulting / HR rotational | |
| Target firms | list them, and their tier if you like | |
| Granola folders for recruiting | `Recruiting`, `Networking` | |
| Where firm profiles live | `Recruiting/firms/[firm].md` | |
| Your CRM (optional) | the sheet or CSV `granola-crm-scan` uses | |
| Draft thank-yous? | yes (needs a Gmail connector) | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `list_meeting_folders`. Load Gmail `search_threads` and `create_draft` if thank-yous are on.

## Step 2 — Find every conversation about the firm

- `search_meetings` with the firm as `participant` (matches names, companies and email domains), then as a `query` and as `keywords` on titles. Calls with alumni often have no calendar invite from the firm's domain, so the participant search alone misses most of them.
- `search_transcripts` for the firm's name and nicknames (GS, MS, JPM, BCG, "the Firm") to catch calls where it came up in passing.
- Include info sessions, coffee chats, superday debriefs and alumni calls.

## Step 3 — Pull out, per conversation

- **People:** name, title, group or office, school, and one line they said worth remembering — quoted exactly, with the date
- **What's different about the firm,** in their words: culture, deal flow, staffing model, training, group strengths, exit paths
- **Process:** application opening and deadline, rounds, case or technical format, HireVue, superday, offer timing, diversity or early-insight programs
- **Advice for candidates** from people at the firm
- **What they asked you to do:** apply by a date, email them, send a resume, attend a later event

For info sessions, also note the presenters, the Q&A questions that got the most detailed answers, and anything the recruiter said about who gets interviews.

## Step 4 — Update the firm profile

`Recruiting/firms/[firm].md`, newest conversations first:

```markdown
# [Firm] — [track]
**Status:** [not applied / applied [date] / first round [date] / superday / offer / closed]
**Next deadline:** [date — what]

## People I've met
| Name | Title / group | Met | Said | Thank-you sent |
|---|---|---|---|---|

## What makes them different (their words)
- "[quote]" — [name], [date]

## Process and timeline
- [...]

## "Why [firm]" — talking points
1. [Point] — backed by [name, date]
2. ...
3. ...

## Questions to ask next time
- [Built on what someone actually said]

## Conversation log
- [date] — [type] — [one line] — [Granola link]
```

Write the "why" points only from what people at the firm said, plus what the user said they care about. Three solid points beat six generic ones. Never use a line every firm says about itself ("great culture, great people") as a differentiator.

## Step 5 — Thank-yous and CRM

- For each person met in the last 2 days with no email from the user since, draft a thank-you: two or three sentences, one specific detail from the conversation, no generic flattery. Put **XXX** where unsure. **Drafts only. Never send.**
- If a CRM is set, add or update each person, with the firm and group.

## Step 6 — Report

Deadlines in the next two weeks across all firms, thank-yous drafted, and firms where you have no "why" point yet backed by a real conversation.

## Rules

- Info sessions are usually fine to record for personal notes; one-on-one coffee chats need the person's okay. If unsure, use the user's own recap.
- Quote exactly or not at all.
- Recruiter and analyst names stay in the user's private files. Never post them anywhere.
