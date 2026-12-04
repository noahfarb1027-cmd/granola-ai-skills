---
name: granola-internship-manager
description: Run your internship from your Granola notes — turn standups and 1:1s with your manager into a Friday update they'll actually read, track every ask and piece of feedback, and build an end-of-internship summary for your review and return offer. Use for "/internship-manager", "write my weekly update", "what did my manager ask for this week", or "prep my final review".
---

# Internship manager

Interns who get return offers make their manager's life easy: they remember every ask, close every loop, and say what they did before anyone has to ask. This skill turns the week's meetings into a short Friday update, keeps a running log of asks and feedback, and at the end of the summer, writes the summary your review needs.

**Never invent progress.** Updates say only what meetings and your own notes show. Telling a manager something is done when it isn't is the fastest way to lose a return offer.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Company, team, start and end dates | "Northwind, GTM, Jun 8 – Aug 14" | |
| Manager's name | `Maya` | |
| Granola folder for the internship | `Internship` | |
| Update channel and style | Slack message, 5 bullets max | |
| Where the log lives | `Internship/log.md` | |
| Confidentiality | keep customer names and numbers out of any file that leaves the laptop | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`. Load a Slack or Gmail draft tool if the update should be drafted there.

## Mode 1 — Weekly update (run Friday)

1. Get every meeting in the folder this week, plus meetings anywhere whose title or attendees name the company or the manager. Internship meetings are often unfiled or filed in the wrong folder.
2. From transcripts (Microphone = the user; on phone or in-person recordings with "Speaker A/B" labels, work out who is who from context, and say so if you can't), pull:
   - **Asks:** what the manager or team asked the user to do, with the date and any deadline
   - **Done:** asks the user finished, confirmed in a later meeting or by the user
   - **Feedback:** anything evaluative, quoted ("this deck is too long", "great call with the customer")
   - **Blockers:** things the user is waiting on, and from whom
3. Update the log, then draft the update:

```
Week of [date] — [Name]

Done
• [result first, then what you did]

Next week
• [top 2–3 priorities]

Need from you
• [specific decision or input, if any]
```

Five bullets is plenty. Lead with results. Put the draft where Settings says; **never send it.**

## Mode 2 — 1:1 prep

Before a 1:1: open asks and their status, feedback not yet acted on, and two questions worth asking (one about the work, one about growth or what a strong intern looks like here).

## Mode 3 — End-of-internship summary

From the whole log:
- **What I worked on:** projects, each with the result and who used it
- **Feedback over time:** how it changed from week 2 to the end, in the manager's words
- **What I'd do next** if I came back
- **Resume bullets** (hand off to `granola-resume-builder` if installed)

## The log

```markdown
# [Company] internship log
## Open asks
- [ ] [ask] — from [person], [date], due [date]
## Feedback
- [date] — [person]: "[quote]"
## Weekly updates
- [week] — [link to draft]
```

## Rules

- **Your company's rules first.** Many companies don't allow recording meetings or putting work data into outside AI tools. Check before you record, and follow the confidentiality setting.
- Drafts only. Never post to Slack or email for the user.
- Feedback is quoted, never softened or sharpened.
- Granola's summaries sometimes mishear names (one test run turned a teammate named Claudia into "Claude"). Check names against the attendee list and transcript before writing them into an update.
