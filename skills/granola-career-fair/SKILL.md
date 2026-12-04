---
name: granola-career-fair
description: Turn a recorded career fair, employer table chats or a startup info session into a sorted list of every company you talked to — who you met, what they said they look for, deadlines, and the one detail to mention in your follow-up — then draft the follow-up emails. Use for "/career-fair", "write up the career fair", "who did I meet at the info session", or "draft my career fair follow-ups".
---

# Career fair

At a career fair you talk to fifteen companies in two hours, and by dinner they've blurred together. The recruiter's name, the role they said was still open, the thing that made the conversation real: that's what the follow-up email needs, and it's what you forget first. Record on your phone (with each person's okay) and this skill sorts it all out.

**Never invent a name, a role or a deadline.** Recruiter names are often half-heard on a noisy floor. If a name isn't clear, write `[name unclear]` and say so. An email to "Hi Jennifer" when her name is Jessica is worse than "Hi there".

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Where fair notes go | `Recruiting/fairs/` | |
| Target role types | GTM, product, data | |
| Your CRM (optional) | the sheet or CSV `granola-crm-scan` uses | |
| Draft follow-ups? | yes (needs a Gmail connector) | |
| Your one-line intro | "Junior studying economics, building GTM tools on the side" | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `get_meeting_attachment`. Load Gmail `create_draft` if drafting is on.

## Step 2 — Split the recording by company

A fair is usually one long recording. Read the full transcript and split it into conversations, using cues like a new greeting, "so what does [company] do", or a company name. Photos of business cards or booth signs (via `get_meeting_attachment`) are the best source for exact names and emails.

For an info session, it's one company: treat the presentation and the Q&A separately.

## Step 3 — Pull out what matters, per company

- **Company and person:** name and role, as heard or as printed on a card
- **Roles mentioned:** title, team, location, internship or full-time, and whether they said it's open
- **What they look for:** in their words ("they want people who've shipped something")
- **Process and dates:** application deadline, rolling or not, interview format, when they decide
- **The hook:** the one specific, personal thing from the conversation worth mentioning
- **What they asked you to do:** apply online, email them, send a resume, connect on LinkedIn
- **Fit:** strong / maybe / no, based on the target roles in Settings and what they said

## Step 4 — Write the summary

Save as `Recruiting/fairs/YYYY-MM-DD-[event].md`:

```markdown
# [Event] — [date]
[N] companies · [N] strong fits · [N] with deadlines in the next 2 weeks

## Act first
- [Deadlines soon, and anyone who asked you to email them]

## Companies
### [Company] — [strong / maybe / no]
**Talked to:** [name], [role]   **Contact:** [email if on a card]
**Roles:** [...]
**They look for:** "[their words]"
**Deadline / process:** [...]
**Hook for the follow-up:** [...]
**They asked you to:** [...]
```

## Step 5 — Follow-ups

For every strong or maybe fit with an email address, create a Gmail draft: under 100 words, sent the same or next day, mentioning the hook and the one thing they asked you to do. Put **XXX** where a detail is unclear. **Create drafts only. Never send.** If a CRM is set, add each person as a new contact with `How We Met` set to the event.

## Step 6 — Report

The "act first" list, how many drafts are waiting in Gmail, and any names marked unclear.

## Rules

- Recording at a fair needs each person's okay. If you didn't ask, use the user's own spoken recap instead of the recruiter's words.
- Quote exactly or not at all.
- Drafts only.
