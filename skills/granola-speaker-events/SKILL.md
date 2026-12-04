---
name: granola-speaker-events
description: Turn a recorded guest lecture, panel, fireside chat or club speaker event into the takeaways worth keeping, the best audience Q&A, a thank-you to the speaker, and an optional recap post for the club's socials or LinkedIn. Use for "/speaker-events", "write up the panel", "draft a thank-you to the speaker", or "make a recap post from tonight's event".
---

# Speaker events

Campus is full of great speakers: founders at the entrepreneurship club, alumni panels, guest lectures. You leave inspired and forget it by the weekend. If you organized the event, you also owe the speaker a thank-you and the club a recap. This skill does all three from one recording.

**Quote speakers exactly or not at all.** A recap post that misquotes a speaker is public and permanent. If a line is garbled, paraphrase it and say so.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Granola folder for events | `Events` | |
| Where write-ups go | `Events/YYYY-MM-DD-[speaker].md` | |
| Were you the organizer? | sometimes, ask per event | |
| Recap post style | Instagram caption for the club, or LinkedIn in first person | |
| Draft thank-yous? | yes (needs a Gmail connector) | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `get_meeting_attachment`. Load Gmail `search_threads` and `create_draft` if thank-yous are on.

## Step 2 — Get the event

The meeting the user names, or the latest in the events folder. Identify each speaker by name and role from the intro (the moderator usually says it), the calendar invite, or a photo of the event poster.

## Step 3 — Pull out

- **The big idea** of each speaker in one line
- **Takeaways:** 3–6 specific, non-obvious points, each with a short exact quote where it was clear
- **Stories and numbers** they shared, as told
- **Best Q&A:** the 2–3 questions that got the most useful answers
- **Resources** they named: books, tools, people, programs
- **Anything for the user:** an offer to connect, an email address shared, an open invitation

## Step 4 — Write it up

```markdown
# [Event] — [speaker(s)] — [date]

## In one line
## Takeaways
- [point] — "[quote]"
## Best Q&A
**Q:** [...]
**A:** [...]
## Resources mentioned
## Follow-ups for you
```

## Step 5 — Drafts

- **Thank-you** (if the user organized the event, or the speaker offered to connect): 3–4 sentences, naming one specific moment from the talk and, if the user organized it, one concrete outcome (attendance, a question students kept asking). Gmail draft, reply on the thread that set up the event if there is one. **Never send.**
- **Recap post** (if asked): 80–120 words in the Settings style, with one short quote and no claims the speaker didn't make. Tag the speaker only if the user says to.

## Step 6 — Report

The one-line takeaway, which drafts are waiting, and anything the speaker offered the user.

## Rules

- Ask the organizer or speaker before recording, and before posting quotes publicly. Off-the-record remarks never go in a post.
- Drafts only. Never post or send.
- Audience members who asked questions stay unnamed.
