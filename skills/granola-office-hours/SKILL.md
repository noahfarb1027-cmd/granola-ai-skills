---
name: granola-office-hours
description: Turn recorded office hours, TA sessions and study-group meetings into a clean Q&A log per course — every question you asked, the answer you got, any hints about the exam, and updates to that course's open-questions file. Use for "/office-hours", "write up office hours", "what did the TA say about problem 3", or "log my study group".
---

# Office hours

Office hours are where the most useful exam information comes out: which problem is like the one on the midterm, what the professor really meant, the shortcut nobody wrote down. Then it's gone, because you were talking rather than writing. This skill keeps every question and answer, filed by course, and closes the loop with your lecture notes.

**Never invent an answer.** If the TA's explanation is cut off or garbled, write that it's incomplete. A confident wrong answer in your notes is worse than a gap, because you'll study from it.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Course list and their Granola folders | `ECON 1110` → folder `ECON 1110` | |
| How office-hour meetings are named | titles with "OH", "office hours", "TA", "review session" | |
| Where course files live | `Courses/[COURSE]/` | |
| Uses `granola-lecture-notes`? | yes | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `get_meeting_attachment`.

## Step 2 — Find the session

The meeting the user names, or the latest meeting in the course folder whose title matches the office-hours pattern. If it's unclear which course a session belongs to, ask.

## Step 3 — Pull the questions and answers

Get the full transcript. On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.
- Split the session into **question → answer** pairs. Include questions from other students if they're audible, labeled "another student asked".
- Keep worked steps, formulas and the TA's exact wording for anything definitional.
- If a whiteboard or screen share matters, view it with `get_meeting_attachment` and describe it.

Listen for three kinds of signal:
- **Exam hints:** "this is the kind of thing I'd put on the exam", "you won't need to derive this".
- **Corrections:** where the TA says the slides, the textbook or a lecture got something wrong.
- **Policy:** regrade windows, extensions, what's allowed on a cheat sheet.

## Step 4 — Write the log

Save as `[COURSE]/office-hours/YYYY-MM-DD.md`:

```markdown
# [COURSE] — Office hours — [date]
**With:** [TA or professor]   **Granola:** [link]

## Exam hints
- "[exact words]" — about [topic]

## Questions
### 1. [Question in one line] _(asked by you / another student)_
**Answer:** [the explanation, in steps if it was worked]
**Still unclear:** [anything left hanging]

## Corrections and policy
- [What changed and where it came from]
```

## Step 5 — Update the course files

- **Open questions:** if a question here answers one in `[COURSE]/open-questions.md`, move it to **Resolved** with the date and a one-line answer. Add new unanswered questions under **Open**.
- **Exam flags:** add every exam hint to `[COURSE]/exam-flags.md`, with the date and "office hours".
- Never delete lines the user wrote.

## Step 6 — Report

How many questions were logged, any exam hints (quoted), which open questions were resolved, and anything still unclear that's worth asking again.

## Rules

- Recording a session needs the room's consent, especially in group office hours. If it sounds like others didn't know, flag it.
- Don't write graded homework answers from what was said. Log the explanation, not a finished solution to submit.
- Other students' names stay out unless the user asks.
