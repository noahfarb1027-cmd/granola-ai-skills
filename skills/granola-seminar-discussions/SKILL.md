---
name: granola-seminar-discussions
description: Turn a recorded seminar, discussion section or reading group into a map of the argument — the question on the table, who argued what, the evidence and passages cited, where the professor pushed back — plus your own points to use in the paper. Use for "/seminar", "write up today's seminar", "what did we say about the reading", or "help me find a paper topic from discussion".
---

# Seminar discussions

In a discussion-based class, the lecture notes are the conversation. The best paper ideas usually start as a point someone made at minute 40, or as the professor's "but what about…" that nobody answered. This skill keeps the shape of the argument and pulls out what's useful for the paper.

**Never put words in anyone's mouth.** Attribute a point only when the transcript makes the speaker clear. Otherwise write "a classmate argued" or "someone pointed out". Your professor will notice if your paper credits them with a claim they never made.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Seminar courses and folders | `HIST 2xxx` → folder `History seminar` | |
| Where notes go | `Courses/[COURSE]/seminars/` | |
| Name classmates or keep anonymous? | anonymous | |
| Paper prompts (optional) | paste the prompt | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `get_meeting_attachment`.

## Step 2 — Get the session

The meeting the user names, or the latest in the course folder. Get the full transcript. On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing. Ask which readings the session covered if the transcript doesn't say.

## Step 3 — Map the argument

- **The question:** what the discussion was really about, in one line, ideally in the professor's framing.
- **Positions:** each distinct claim, who made it (or "a classmate" if anonymous), and the reasoning.
- **Evidence:** passages, page numbers, cases and data people cited. Quote passages only as they were read aloud.
- **The professor's moves:** where they pushed back, reframed or hinted at what they think.
- **Your contributions:** what the user said, and how others responded.
- **Unresolved:** tensions and questions left open. These are often the best paper topics.

## Step 4 — Write it up

`[COURSE]/seminars/YYYY-MM-DD — [reading or topic].md`:

```markdown
# [COURSE] — [Readings] — [date]

## The question
## Positions
### [Claim]
- **Who:** [...]   **Why:** [...]   **Evidence:** [...]
- **Pushback:** [...]
## What the professor signaled
## Your points
## Left open
## For the paper
- **Possible thesis:** [built only from points raised in discussion]
- **Strongest counterargument heard:** [...]
- **Passages to reread:** [...]
```

If a paper prompt is set, tie "For the paper" to it.

## Step 5 — Report

The question in one line, the two or three positions, and the best open thread for a paper.

## Rules

- Get the room's okay before recording a seminar; some professors don't allow it. If the transcript suggests people didn't know, flag it and don't attribute anything.
- Classmates' names stay out unless Settings says to include them.
- Don't write the paper. Offer theses and evidence from discussion; the argument and the prose stay the user's.
