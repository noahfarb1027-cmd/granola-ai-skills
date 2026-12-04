---
name: granola-interview-coach
description: Prep for an internship or job interview from everything your past Granola calls taught you about the firm, then debrief mock or real interviews with scored answers and a growing bank of your best stories. Use for "/interview-coach", "prep me for my [company] interview", "debrief my mock interview", or "what stories do I have about leadership".
---

# Interview coach

Recruiting students already have the raw material for great interviews sitting in Granola: coffee chats with people at the firm, info sessions, mock interviews with friends. This skill puts it to work in two modes.

- **Prep:** before an interview, it pulls everything you've heard about that firm and the people there, and turns it into likely questions, talking points and questions to ask that reference real conversations.
- **Debrief:** after a recorded mock interview (or a real one, only if the interviewer agreed to be recorded), it scores each answer, quotes what you actually said, and shows one concrete fix. Your best stories go into a **story bank** you reuse across interviews.

**Never invent what someone said.** Every claim about the firm or a person traces to a Granola note, a transcript or a file the user gave you. A made-up "as Sarah mentioned" in an interview is worse than saying nothing.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Recruiting folders in Granola | `Networking`, `Mock interviews` | |
| Where prep docs and the story bank live | `Recruiting/` locally, or a Claude Project | |
| Story bank file | `Recruiting/story-bank.md` | |
| Your own email addresses | `you@school.edu` | |
| Target role type | e.g. investment banking, consulting, PM, GTM, SWE | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`.

## Mode 1 — Prep

### 1. Find every relevant conversation

- `search_meetings` with the company name as `participant` (it matches the company or domain), then again as a `query`, across all dates.
- `search_transcripts` for the company name and its common short forms, to catch calls where it only came up in passing ("my friend at Ramp said…").
- If the user names the interviewers, search for them too.

### 2. Pull what you learned

From each meeting (`get_meetings`, then `get_meeting_transcript` for exact wording), extract:
- **People:** who they are, their team, and one line they actually said that's worth referencing — quoted exactly, with the date.
- **What the firm values:** in their words ("they care a lot about ownership").
- **How the process works:** rounds, case or technical format, timelines.
- **Advice given to the user:** about this firm or this role.

### 3. Write `Recruiting/[company]-prep-[date].md`

```markdown
# [Company] — [role] interview prep — [interview date]

## What I've heard (from [N] conversations)
- **[Person], [role]** ([date]): "[exact quote]" → [what it means for the interview]

## What they value
- [value] — [who said it, when]

## Likely questions
1. [question] — *why likely:* [based on what someone said or the role type]
   *Story to use:* [best match from the story bank, or "gap — prepare one"]

## Questions I should ask
- [Question that builds on a real conversation, e.g. "When I spoke with Maya she mentioned X — how has that changed?"]

## Gaps to close before the interview
- [Things you don't know yet, or questions you have no story for]
```

Read the story bank first and match a story to each likely question. Flag questions with no good story as gaps.

## Mode 2 — Debrief

### 1. Find the interview

The meeting the user names, or the most recent meeting in the mock-interviews folder. Get the full transcript. On the user's own recordings, the Microphone channel is the user; the other channel is the interviewer. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.

### 2. Split it into question-and-answer pairs

For each question the interviewer asked, take the user's full answer from the transcript.

### 3. Score each answer

| Dimension | What good looks like |
|---|---|
| **Structure** | Clear situation, task, action, result (STAR) or a clear framework for case questions |
| **Specificity** | Real numbers, names of tools, concrete actions — not "I helped with stuff" |
| **Result** | Ends on an outcome, ideally measurable, and what was learned |
| **Length** | Roughly 1–2 minutes for behavioral answers (about 150–300 words) |
| **Fit** | Actually answers the question asked |

Give each dimension **Strong / OK / Weak**. Quote one sentence that shows the problem, then write **one** concrete fix — not a full rewritten answer, so the voice stays the user's.

### 4. Write `Recruiting/debrief-[company-or-mock]-[date].md`

Start with the top three things to fix across the whole interview, then the question-by-question scoring.

### 5. Update the story bank

For every answer scored Strong or OK on Structure and Specificity, add or update an entry in the story bank file:

```markdown
## [Short title, e.g. "Rebuilt club sign-up flow"]
- **Tags:** leadership, conflict, failure, teamwork, analytical, initiative
- **Situation → result:** [two lines, in the user's words]
- **Numbers:** [any metrics the user stated]
- **Used in:** [company/mock, date] — [how it landed: Strong/OK]
```

Never add a story the user didn't tell. If the same story is told twice, update the entry and note which version scored better.

## Report

**Prep:** where the doc is saved, the three most useful things heard about the firm, and the gaps to close.
**Debrief:** the top three fixes, how many stories were added to the bank, and which common question types (failure, conflict, leadership, "why us") still have no story.

## Rules

- Only debrief real interviews the interviewer agreed to have recorded. If the user didn't record, debrief from their own written or spoken recap instead.
- Quote exactly or not at all. If a transcript line is garbled, don't clean it into a quote.
- Coach; don't script. Suggested fixes keep the user's voice and only use facts the user has stated.
