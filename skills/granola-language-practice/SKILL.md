---
name: granola-language-practice
description: Turn recorded conversation practice — language exchange partners, tutoring sessions, conversation classes, study abroad chats — into a personal log of your recurring mistakes with corrections, new vocabulary as flashcards, and what to practice next time. Use for "/language-practice", "log my Spanish session", "what mistakes do I keep making", or "make flashcards from today's conversation".
---

# Language practice

You learn a language by talking, but you can't take notes while you're talking. Your tutor corrects the same mistake three sessions in a row and you never notice. This skill listens back for you: every correction, every word you had to ask for, every phrase you circled around, logged and turned into flashcards.

**Never invent a correction.** Log only corrections your partner or tutor actually made, or clear errors where you corrected yourself. Speech-to-text in a second language is error-prone, so when a transcript line looks garbled, skip it rather than "correcting" a transcription mistake.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Language and level | Spanish, intermediate (B1) | |
| Granola folder for sessions | `Spanish practice` | |
| Native language | English | |
| Where the log lives | `Language/[language]-log.md` | |
| Flashcard format | Anki (tab-separated) or Quizlet | |
| Focus areas | subjunctive, past tenses, travel vocab | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`. Make sure Granola's transcription language is set to the practice language, or transcripts will be unusable.

## Step 2 — Get the session

The meeting the user names, or the latest in the practice folder. On the user's own recordings, the Microphone channel is the user and the other channel is the partner or tutor. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.

## Step 3 — Pull out

- **Corrections:** what the user said → what the partner said instead, with the rule if the partner explained it. Group by type: verb tense, gender and agreement, prepositions, word choice, pronunciation (only if the partner commented on it).
- **Words the user asked for:** "how do you say…", "¿cómo se dice…?", or switching to English mid-sentence. These are the best flashcards.
- **New expressions** the partner used that the user asked about or repeated
- **Topics covered,** so next time can stretch to new ones
- **Speaking share:** roughly how much of the session the user spoke. Under a third means the partner carried it.

## Step 4 — Update the log

```markdown
# [Language] practice log

## Recurring mistakes (3+ times)
- **[pattern]** — e.g. "es" vs. "está" for location — seen [dates]
  ✗ [what you said]  ✓ [correction]

## Sessions
### [date] — [partner/tutor] — [topics]
**Corrections:** ...
**New words:** ...
**You spoke:** ~[n]% of the time
**Next time:** [one thing to practice]
```

When a mistake shows up for the third time, move it to **Recurring mistakes**. When it hasn't appeared in the last three sessions, mark it ✓ improving.

## Step 5 — Flashcards

Add a card for every new word and every correction: front in the native language (or the wrong form), back in the target language with one example sentence from the session. Append to `Language/[language]-cards.txt` in the Settings format, skipping cards that already exist.

## Step 6 — Report

New cards added, the top recurring mistake, and one thing to try next session.

## Rules

- Ask your partner before recording, and keep their personal stories out of the log.
- Corrections come from the partner, not from you.
