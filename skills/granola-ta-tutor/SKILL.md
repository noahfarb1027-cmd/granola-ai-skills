---
name: granola-ta-tutor
description: For students who teach — TAs, section leaders, peer tutors, writing-center consultants — turn recorded sections and tutoring sessions into a log of what students struggled with, questions to address next time, and a short weekly summary for the professor. Use for "/ta-tutor", "write up my section", "what did students struggle with this week", or "draft my note to the professor".
---

# TA and tutor

When you teach a section, the most useful information is which questions came up three times, where everyone got lost, and what you promised to explain next week. It's also what professors want from their TAs, and what nobody has time to write down between sections. This skill logs it for you.

**Students are not named.** Logs describe confusions and questions, never who had them. This keeps the log useful, fair and safe to share with the professor.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Course and your role | "ECON 1110, TA for two sections" | |
| Granola folder(s) | `TA sections`, `Tutoring` | |
| Where the log lives | `Teaching/[course]-log.md` | |
| Weekly note to the professor? | yes, Fridays, by email draft | |
| Topics by week (optional) | paste the syllabus schedule | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`. Load Gmail `create_draft` if the weekly note is on.

## Step 2 — Get the session

The meeting the user names, or the latest in the folder. On the user's own recordings, the Microphone channel is the user (the teacher); everyone else is a student. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.

## Step 3 — Pull out

- **Questions students asked,** grouped by topic, with a count when the same one came up more than once
- **Where students got lost:** the moment confusion started ("wait, why is…"), and what explanation finally worked, if one did
- **Misconceptions:** wrong ideas stated with confidence. These are the most useful to report.
- **What you promised:** "I'll post the solution", "we'll cover that next week", "email me about the regrade"
- **Logistics questions** (deadlines, grading), which often mean the course page is unclear

## Step 4 — Update the log

```markdown
# [Course] — teaching log

## Recurring confusions (across sessions)
- **[topic]** — [n] sessions — what works: [explanation that landed]

## Sessions
### [date] — [section / tutoring]
**Questions:** [topic] ×[n], ...
**Got lost at:** ...
**Misconceptions:** ...
**You promised:** [ ] ...
```

## Step 5 — Weekly note to the professor (optional)

Five bullets at most: the top confusions this week, any misconception worth addressing in lecture, logistics questions that suggest the course page needs a fix. No student names. Gmail draft; **never send.**

## Step 6 — Report

Promises you made this week, the top confusion, and whether the professor note is waiting in drafts.

## Rules

- **Check your school's policy before recording a section.** Many require telling students, and some don't allow it. Recording tutoring sessions needs the student's okay every time.
- Never log grades, accommodations or anything personal a student shares.
- Don't name students, even in your private log.
