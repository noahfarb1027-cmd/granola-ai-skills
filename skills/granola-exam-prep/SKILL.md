---
name: granola-exam-prep
description: Turn a whole course's Granola lecture recordings into an exam study kit — a study guide weighted by what the professor stressed, a practice exam with an answer key, and flashcards you can import into Anki or Quizlet. Use for "/exam-prep", "help me study for my [course] midterm", or "make flashcards from my [course] lectures".
---

# Exam prep

A semester of lectures is too much to reread the week of an exam. This skill reads every recording in a course folder and builds the three things students actually study from: a study guide, a practice exam, and flashcards.

What makes it better than asking a chatbot to "summarize my notes" is **weighting**. Professors tell you what matters. They repeat it across lectures, spend twenty minutes on it, or say "this will be on the exam." The skill counts those signals and puts the most-stressed material first.

**Only use what the lectures contain.** Every fact, definition and answer must trace back to a lecture (or a file the user gave you). If a practice question needs something the lectures never covered, leave it out. A confident wrong answer in a study guide costs points on the real exam.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Course folders in Granola | One folder per course, e.g. `ECON 1110` | |
| Where study kits go | A local folder `Courses/[Course]/exam-prep/`, or a Claude Project | |
| Flashcard format | `anki` (tab-separated) or `quizlet` (comma-separated) | |
| Lecture notes from `granola-lecture-notes` (optional) | `Courses/[Course]/` | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`.

## Step 2 — Scope the exam

Ask only for what you can't work out:
- **Which course:** match it to a Granola folder with `list_meeting_folders`.
- **Which lectures:** "the midterm" usually means from the first lecture to a date. Use a cutoff date or topic range if the user gives one; otherwise use every lecture in the folder, and say which dates you included.
- **Exam format, if known:** multiple choice, short answer, essays, problem sets. Match the practice exam to it. If unknown, mix short answer and multiple choice.

The user may also attach a syllabus, a review sheet or past exams. Treat a review sheet as the strongest signal of all: every topic on it gets covered.

## Step 3 — Gather the lectures

1. `search_meetings` in the course folder across the date range, following `next_cursor` until done.
2. For each lecture, get `get_meetings` (summary) and `get_meeting_transcript` (the professor's exact words). If saved `granola-lecture-notes` files exist for the course, read those too: they already hold the user's handwriting and exam flags.
3. **Find the course rules first.** Search the first lecture or two for what the professor said about the exam: whether it's cumulative, its format, and where past exams live. A "final covers only post-midterm material" line changes the whole kit.
4. **Check every recording.** A transcript that is much shorter than the class (roughly 130–150 spoken words a minute) or full of garbled stretches is unreliable. List those lectures in the kit's coverage note so the user knows what's thin, and don't fill the gap from general knowledge.

**Flag likely mishearings.** Transcripts and Granola summaries garble names, places and years, like an author's name, a city, or a law's date. Don't silently correct them, and don't silently copy them. List each one in a "Check against the slides" box at the top of the study guide, with what the transcript says and why it looks wrong.

## Step 4 — Weight the topics

Build a topic list, then score each topic on four signals:

| Signal | How to find it |
|---|---|
| **Explicit flags** | Run `search_transcripts` on the course's meetings for phrases like "on the exam", "you need to know", "important", "will be tested", "make sure you understand", "common mistake" |
| **Repetition** | The topic comes up in more than one lecture |
| **Time spent** | A large share of a lecture's transcript |
| **Review sheet or syllabus** | Listed there (strongest signal) |

Rank topics **High / Medium / Low** and show the reason, for example: *"High: flagged 'this will be on the midterm' (Oct 14), revisited Oct 21."* Students trust weighting they can check.

## Step 5 — Write the study kit

Save three files under the study-kit folder, named with the course and exam:

### 1. `[course]-[exam]-study-guide.md`

```markdown
# [Course] — [Exam] study guide
Lectures covered: [dates]. Thin or missing: [dates and why, or "none"].

## High priority
### [Topic]
**Why it's high:** [the signals, with lecture dates]
[The concept in plain language, then the definition or formula exactly as the professor said it, quoted, with the lecture date.]
**Worked example:** [only if the professor gave one]
**Watch out for:** [mistakes the professor warned about]

## Medium priority
...

## Low priority (skim)
- [one line per topic]
```

### 2. `[course]-[exam]-practice-exam.md`

- About 15–25 questions, matching the exam format, with more questions on High topics.
- Put questions first and the **answer key at the end**, so the user can test themselves.
- Every answer cites the lecture it comes from: *"(Oct 14 lecture)"*.
- Mix recall ("define…") with application ("given X, what happens to Y?"). Application questions are where students lose points.

### 3. `[course]-[exam]-flashcards.txt`

- One card per definition, formula, key term or cause-and-effect link. Aim for 40–100 cards.
- Front: a question or term. Back: the answer in the professor's wording, kept short.
- **Anki:** one card per line, front and back separated by a tab. **Quizlet:** front and back separated by a comma, with any commas inside a card's text removed.
- Tag High-priority cards `high` (Anki: a third tab-separated column).

## Step 6 — Report

Tell the user where the three files are, the top five High-priority topics in one line each, and which lectures were thin or missing so they can fill those gaps from a friend's notes or the slides. Offer to quiz them in the chat, one question at a time.

## Rules

- Never invent a fact, formula, example or citation. If the lectures don't support it, it isn't in the kit.
- Quote definitions and formulas exactly; paraphrase everything else.
- Don't present the practice exam as the real exam or guess what will be on it beyond what the professor signalled.
- If the user asks for help on a graded take-home or open assignment, help them study the material rather than writing answers to submit.
