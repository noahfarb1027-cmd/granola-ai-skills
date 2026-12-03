---
name: granola-lecture-notes
description: Turn a class recorded in Granola, plus any handwritten notes and your own comments, into one dated study note per lecture, and keep each course's index, exam flags and open questions up to date. Use when the user mentions a class, lecture, seminar, professor or course code and wants it written up, saved or caught up on.
---

# Lecture notes

Every lecture leaves behind fragments: a Granola recording of what was said, maybe some handwritten notes, and whatever the student remembers afterward. On their own these are nearly useless. A transcript is too long to reread, handwriting can't be searched, and a passing thought disappears. This skill combines them into one note per lecture that a student would actually open the night before an exam.

A good note does two things. It **synthesizes**, organizing the lecture by idea rather than by time. And it stays **traceable**, keeping every raw source underneath so the user can check what the professor really said.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Where course notes live | A local folder `Courses/`, or a Claude Project | |
| Course list | `ECON 1110`, `HIST 1600` (one Granola folder per course, named the same) | |
| Handwritten notes (optional) | Notability or GoodNotes auto-backup folder of PDFs | |
| Calendar connected? | yes (used to find the exact class date and time) | |

## Step 1 — Pin down which class session

A note is only findable later if it's filed under the right date, so work out the session first.

- **A course and a date:** find that session.
- **A course, no date:** use the most recent past session of that course, and say which date you picked so the user can correct it.
- **A date, no course:** the calendar tells you which course it was.
- **Neither:** ask.

If a calendar is connected, take the class title, time and room from it. They go in the note's header.

## Step 2 — Gather every source

A missing source is normal. A lecture with only handwriting still gets a note.

**Granola recording.** Find the course's Granola folder with `list_meeting_folders`, then use `search_meetings` in that folder for the class date. If there's no match, search all of the user's meetings recorded during the class time; people forget to file recordings. Get both `get_meetings` (Granola's summary) and `get_meeting_transcript`. The transcript is where the professor's exact wording lives, and that wording is what gets tested.

**Check that the recording covers the whole class.** Recordings often start late or cut out, and a partial transcript produces a note that looks complete. Lecture speech runs at roughly 130–150 words per minute, so a 75-minute class should produce about 9,000–11,000 words. If it's well short of that, work out which end is missing and say so in the note, for example: "Recording covers ~12 min of a 75-min class; the opening is missing."

Length isn't the only problem. If the transcript is full-length but fragmented (broken sentences, long garbled stretches), flag the recording as unreliable at the top of the note and keep the note to what's clearly said. Don't fill gaps from the Granola summary or from general knowledge of the topic.

**Handwritten notes (optional).** If a backup folder is set, look for PDFs whose filename includes the course name or that were modified on the class date. Read them as images so you can see diagrams, arrows, boxes and stars. Anything the student boxed or starred mattered to them in the moment.

**The user's own comments.** Include whatever they typed in the request and any attached slides or readings. Their comments are the most valuable input per word, so never drop them or flatten them into generic phrasing.

## Step 3 — Write the note

```markdown
# [COURSE] — [Topic]
**[Weekday, Month D, YYYY] · [time] · [room]**
Sources: Granola recording ([coverage]) · Handwritten notes ([n] pp) · Your comments

## In one line
The single claim the lecture was built around.

## What was covered
### [Idea 1]
Organized by idea, in the order the argument developed. Quote definitions and formulas exactly from the transcript.

## Worth memorizing
Definitions, formulas and named frameworks. Keep it short.

## Your take
The user's own comments and reactions, kept separate from what the professor said.

## Loose ends
What was left unexplained, couldn't be read, or got cut off.
```

- **Organize by idea**, not as a timestamped play-by-play.
- **Use the professor's exact words** for definitions, formulas and anything flagged as important.
- **Let the handwriting decide emphasis.** Where it and the transcript disagree about what mattered, weight the handwriting.
- **State what's missing.** A gap nobody mentions is worse than one you flag.
- **Don't pad.** A thin lecture gets a short note.

## Step 4 — File it and update the course files

```
[COURSE]/
├── README.md            running index: date, topic, link
├── exam-flags.md        anything signaled as testable, plus every deadline mentioned
├── open-questions.md    things not understood, moved to Resolved once answered
└── lectures/YYYY-MM-DD — Topic slug.md
```

Add to all three running files every time. If a note already exists for that date, merge the new material into it instead of overwriting it.

## Step 5 — Report

Keep it short: which session and date you captured, where the note was saved, which sources you found and which you couldn't, and anything new in exam flags or open questions.
