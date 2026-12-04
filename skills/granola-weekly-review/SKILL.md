---
name: granola-weekly-review
description: Turn every Granola meeting from the past week, across all your folders, into one page — what you committed to, what's due next week, who you owe a reply, and what fell through the cracks. Use for "/weekly-review", "review my week", "what did I promise this week", or a scheduled Sunday-night run.
---

# Weekly review

A student's week runs across classes, clubs, recruiting calls, a group project and maybe a startup. Each lives in its own Granola folder, so nobody sees the whole picture, and promises made on a Tuesday call are forgotten by Friday. This skill reads the whole week at once and gives you one page to plan the next one from.

**Never invent a commitment, a date or a name.** Every line traces to a Granola note or transcript. A made-up "you promised Sarah a deck" sends you chasing nothing, or worse, emailing someone about a promise you never made.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Folders to include (or "all") | all | |
| Folders to skip | `Personal`, `Health`, any test or practice folder | |
| Week runs | Monday to Sunday | |
| Where reviews go | `Weekly/YYYY-MM-DD-week.md`, or a Claude Project | |
| Your own name and email addresses | `Sam`, `you@school.edu` | |
| Check Gmail for whether you replied? | yes (needs a Gmail connector) | |
| Other skills' files to pull from (optional) | `Recruiting/story-bank.md`, `[Course]/exam-flags.md`, `[Folder]/action-items.md` | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `search_transcripts`, `get_meeting_transcript`. Load Gmail `search_threads` if the reply check is on, and a calendar tool if one is connected, for next week's events.

## Step 2 — Gather the week

1. `search_meetings` with `from_date` and `to_date` set to the week, following `next_cursor` until done. Drop meetings in skipped folders and meetings with empty notes. Meetings with no folder still count: unfiled calls are often where promises hide.
2. `get_meetings` in batches of up to 10 for summaries, attendees and links.
3. For each meeting, `search_transcripts` for the user's commitments: "I'll", "I will", "I can send", "let me", "by Friday", "next week". On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing. Read the matching chunks with `get_meeting_transcript` before you count anything as a promise.
4. If other skills keep running files (a club's `action-items.md`, a course's `exam-flags.md`), read them too, so the review doesn't repeat or contradict them.

## Step 3 — Sort what you found

- **You promised:** the user's own commitments, with the person, the exact words and the due date turned into a real date. Mark each one done only if a later meeting this week, or Gmail, shows it happened.
- **Owed a reply:** people who asked the user something, or who the user said they'd get back to, with no later email from the user. With Gmail on, search the thread before listing anyone.
- **Due next week:** deadlines, exams and events mentioned in any meeting, plus calendar events if connected.
- **Others owe you:** things people promised the user. Useful for follow-ups; keep this list short.
- **Loose ends:** questions raised and never answered, decisions postponed, meetings with no clear next step.

A thing said in passing ("we should grab coffee sometime") isn't a commitment. Only count it if there's a clear action and a clear owner.

## Step 4 — Write the review

```markdown
# Week of [Mon date] – [Sun date]

[N] meetings across [N] folders: [folder (count), ...]

## Do first
1. [The 3–5 most urgent items: overdue promises, replies owed for more than a week, deadlines in the next 3 days]

## You promised
- [ ] **[Person]** ([folder], [date]): "[exact words]" → due [date]

## Owed a reply
- **[Person]** — [what they asked] ([date]). [Last email from you: none / date]

## Due next week
| Date | What | From |
|---|---|---|

## Others owe you
- **[Person]** — [what], said [date]

## Loose ends
- [Open question] — [folder, date]

## This week in one line per folder
- **[Folder]:** [what moved]
```

Drop empty sections. Keep "Do first" to five items at most; it's the part the user will actually read.

## Step 5 — Save and report

Save to `Weekly/[Monday's date]-week.md`. If the path exists, add `-2`. Then tell the user the "Do first" list and how many promises and replies are open. Don't paste the whole review.

## Run it weekly

This works best as a scheduled task on Sunday evening. Ask your assistant to set up a weekly scheduled task that runs `granola-weekly-review`.

## Rules

- Quote commitments exactly. If the transcript is garbled, say so rather than cleaning it into a promise.
- Drafts only. If you suggest follow-up emails, create Gmail drafts; never send.
- Keep private things private. Skip folders on the skip list, and leave health, money and personal matters out of the review even if they come up in a meeting.
