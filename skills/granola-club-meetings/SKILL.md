---
name: granola-club-meetings
description: Turn the meetings in any Granola folder — club e-board meetings, group projects, team syncs — into clean minutes with owners on every action item, a ready-to-send recap for members, a running to-do list, and an end-of-year handoff doc for the next officers. Use for "/club-meetings", "write up our e-board meeting", "catch up on my group project folder", or "make the officer handoff doc".
---

# Club and team meetings

Student clubs and project teams lose most of what they decide. The secretary's notes go in a doc nobody opens, the group chat scrolls away, and every spring the new officers start from zero. This skill turns each recorded meeting into minutes with owners, a short recap members will actually read, and a running record that survives officer turnover.

It works on any Granola folder. Pick the mode that fits the folder:

| Mode | Use it for | What you get |
|---|---|---|
| **Club** | E-board, committee and general meetings | Minutes, a member recap, the running action list, and a handoff doc on request |
| **Project** | Class group projects and student teams | Minutes, a weekly "where we are" update, and a contribution log |
| **Notes** | Any other folder | Clean meeting notes: TL;DR, decisions, action items with owners, transcript |

**Never invent discussion, decisions, names, dates or numbers** that aren't in the Granola notes or transcript. A made-up action item is worse than a missing one, and in a club it gets someone blamed for something they never agreed to.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Folders and their mode | `Finance Club E-board` → Club, `ECON 2000 Group` → Project, `Startup` → Notes | |
| Where notes go | A local folder `Meetings/[Folder]/`, or a Claude Project | |
| Include the full transcript | yes | |
| Recap channel style | GroupMe / Slack / email — short and skimmable either way | |
| Your own email addresses | `you@school.edu` | |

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

- `get_meetings` (batch up to 10) for the summary, private notes, attendees, date and note link.
- `get_meeting_transcript` for the full conversation. If you can't get access, say so in the note.
- If screen shares or photos matter (an event budget, a slide, a whiteboard), view them with `get_meeting_attachment` and describe what's relevant.

## Step 4 — Write the minutes (all modes)

```markdown
# [Folder] — [Topic] — [YYYY-MM-DD]

**Attendees:** [names]   **Granola:** [note link]

## TL;DR
[2–4 sentences: what the meeting was about and the one thing everyone needs to know.]

## Decisions
- [Only decisions actually reached. Votes with the result, if taken.]

## Action items
- [ ] **[Owner]** — [task] _(due: [date])_

## Key discussion
- [Substance, not transcription.]

## Open questions
- [Unresolved threads, and who is chasing each one.]

---

## Full transcript
[Verbatim, if the setting is on.]
```

Rules that matter:
- **Every action item has an owner.** Listen for "I'll…", "can you…", "[name] will…". If it's unclear, write **Unassigned** rather than guessing. On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.
- **A decision is not a discussion.** "We talked about a $10 ticket price" is discussion. "We're charging $10" is a decision.
- **Use real dates.** Turn "by Friday" into the actual date, counted from the meeting date.
- **Drop empty sections** instead of padding them.

## Step 5 — Mode extras

### Club mode

**Member recap.** Write a message to paste into the club's group chat or email. Under 120 words: what was decided, what's coming up with dates, and what members need to do. No internal debate, no names attached to disagreements, nothing marked confidential in the meeting. Show it to the user to send; never post it yourself.

**Running action list.** Keep one file, `[Folder]/action-items.md`, across meetings. Add new items, tick off items the transcript shows were done ("I booked the room"), and keep a short **Overdue** section at the top. This is what the next meeting's agenda should open with.

**Handoff doc (on request).** When the user asks for an officer handoff or transition doc, read the whole folder's history and write `[Folder]/handoff-[year].md`:
- What the club does and its yearly calendar (recurring events and when planning had to start)
- Contacts: venues, sponsors, campus offices, speakers — only names that appear in the meetings, with what they helped with
- Money: budget amounts, funding sources and deadlines mentioned
- What worked and what didn't, in the officers' own words where possible
- Decisions still in force, and open items the next board inherits

### Project mode

**Weekly update.** A short "where we are" message for the team: done this week, next steps with owners and dates, blockers, and days left until the deadline.

**Contribution log.** Keep `[Folder]/contributions.md`: for each person, the tasks they took on and the ones the transcripts show they delivered, with meeting dates. Record what happened, never judge effort or character, and only use what was said in meetings. It's there so peer evaluations rest on a record, not on memory.

### Notes mode

The minutes in Step 4 are the whole output. If the folder has an extra section set in Settings (for example **Customer notes** for a startup folder), add it.

## Step 6 — Save

Save each meeting as `[Folder]/YYYY-MM-DD-topic-slug.md` with a lowercase, hyphenated slug. If the path exists, add `-2`, `-3` and so on. Never overwrite a past meeting.

## Step 7 — Report

One line per meeting: where it was saved and its main takeaway. Then the action items the user owns, with dates, plus any **Unassigned** items. In Club mode, paste the member recap so the user can send it.

## Rules

- Recording a meeting needs the room's consent. If the transcript suggests someone didn't know they were being recorded, flag it to the user.
- Never send, post or share anything on the user's behalf. Drafts only.
- Keep private discussion private: recaps and handoff docs leave out personal matters, health, money owed by individuals, and anything someone asked to keep off the record.
