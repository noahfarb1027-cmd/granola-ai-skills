---
name: granola-folder-notes
description: Turn every meeting in a Granola folder into a clean, structured note with a TL;DR, decisions, action items with owners, and the full transcript, and save them where your team works. Use for "/folder-notes", "write up my [folder] meetings", or "catch up on the [folder] folder".
---

# Granola folder → meeting notes

Point this skill at any Granola folder and it writes each meeting up as a clean note (TL;DR, key points, decisions, action items with owners) and saves it to one place. One folder per project or team keeps each one's record separate.

**Never invent discussion, decisions, names or numbers** that aren't in the Granola notes or transcript. A made-up action item is worse than a missing one.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Default folder | The one the user names, or the folder matching the current project's name | |
| Where notes go | The current Claude Project under `Meetings/[Folder]/`, or a local folder | |
| Include the full transcript | yes | |
| Your own email addresses | `you@school.edu` | |

**Optional extra section per folder.** Add a row to give a folder its own section in every note:

| Folder | Extra section |
|---|---|
| `[Your product team]` | **Product notes**: features, feedback, launch dates |
| `[Your startup]` | **Customer notes**: what customers said, objections, pricing |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `get_meeting_transcript`, `get_meeting_attachment`.

## Step 2 — Find the folder and meetings

1. Call `list_meeting_folders` and match the folder by title, ignoring case. If two folders match or none do, ask the user. If you're running unattended, list the folders and stop.
2. Call `search_meetings` with that `folder_id` and a wide date range, following `next_cursor` until you have every page.
3. Decide which meetings to write up:
   - **A specific meeting or date:** just that one.
   - **"Latest," or no specifics:** the most recent meeting.
   - **"Catch up" or "all":** every meeting that doesn't already have a note. Skip any meeting whose Granola link or date and topic already has a file.
4. Skip empty notes. If a transcript is still pending, say so and write the note from Granola's summary.

## Step 3 — Pull the content

- Call `get_meetings` (batch up to 10) for the summary, private notes, attendees, date and note link.
- Call `get_meeting_transcript` for the full conversation. If you can't get access, say so in the note.
- If screen-share or photo attachments matter (mockups, dashboards, slides), view them with `get_meeting_attachment` and describe what's relevant.

## Step 4 — Write the note

```markdown
# [Topic] — [YYYY-MM-DD]

**Folder:** [Folder]
**Attendees:** [names]
**Date:** [YYYY-MM-DD]
**Granola:** [note link]

## TL;DR
[2–4 sentences: what it was about and the single most important takeaway.]

## Key points
- [Substance, not transcription.]

## Decisions
- [Only decisions actually reached.]

## Action items
- [ ] **[Owner]** — [task] _(due: [date if said])_

## [Folder's extra section, if it has one]

## Open questions
- [Unresolved threads.]

---

## Full transcript
[Verbatim Granola transcript. If unavailable, say why.]
```

Rules that matter:
- **Every action item has an owner.** Listen for "I'll…", "can you…", "[name] will…". If the owner is unclear, write **Unassigned** rather than guessing. On the user's own recordings, the Microphone channel is the user.
- **A decision is not the same as a discussion.** "We talked about $5" is a key point. "We're going with $5" is a decision.
- **Use real dates.** Turn relative dates ("by Friday") into the actual date, counted from the meeting date.
- **Drop empty sections** instead of padding them.

## Step 5 — Save

Save each note as `Meetings/[Folder]/YYYY-MM-DD-topic-slug.md`, using a lowercase, hyphenated slug. If that path already exists, add `-2`, `-3` and so on. Never overwrite a past meeting.

## Step 6 — Report

Give one line per meeting: where it was saved and its main takeaway. Then list every action item the user owns across the batch, with dates, plus any **Unassigned** items so they can be fixed.
