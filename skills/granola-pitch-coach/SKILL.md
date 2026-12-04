---
name: granola-pitch-coach
description: Coach a recorded practice run of a presentation, class talk, case, pitch or speech — pace, filler words, structure, whether you hit your key points and stayed on time — and compare against earlier runs so you can see yourself improve. Use for "/pitch-coach", "how was my practice run", "score my presentation", or "did I hit all my points".
---

# Pitch coach

The fastest way to get better at presenting is to record a practice run and hear it back, but nobody has time to rewatch themselves. This skill listens for you: it counts the filler words, checks the timing, tells you which key points you skipped, and quotes the sentence that lost the room.

**Only score what's in the transcript.** Transcripts don't capture tone, slides or body language, so don't comment on them. Filler-word counts depend on the transcript keeping them; if it looks cleaned up, say the count is a minimum.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Granola folder for practice runs | `Practice` | |
| Where feedback goes | `Practice/[talk]-feedback.md` | |
| Filler words to count | um, uh, like, you know, so, basically, kind of | |
| Target pace | 130–160 words per minute | |

For each talk, the user gives: **title, time limit, audience, and 3–5 key points** they must hit. A script or slides help too.

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`. Ask for the transcript with `include_timestamps: true`.

## Step 2 — Get the run

The meeting the user names, or the latest in the practice folder. On the user's own recordings, the Microphone channel is the user; ignore other voices unless it's a Q&A practice. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.

## Step 3 — Measure

- **Length:** from the first timestamp to the meeting's end time. If there's no end time, add an estimate for the last block (its words ÷ 2.5 per second); the last timestamp alone undercounts.
- **Pace:** the user's words divided by minutes, overall and per block (words in a block ÷ seconds until the next timestamp). Long pauses drag the overall number down, so report the fastest stretch too. Flag stretches much faster than the target, which usually means nerves.
- **Fillers:** count each one from Settings, total and per minute. Only count filler uses: "like" in "something like a hundred" or "so" in "so that we can" is not a filler. Quote the worst 30-second stretch.
- **Key points:** for each one, hit / partly / missed, with the timestamp and the sentence that covers it
- **Structure:** does the opening say what the talk is about within 30 seconds? Is there a clear close, or does it trail off ("so yeah, that's it")?
- **Long sentences:** any over ~40 words, quoted. Those are where listeners get lost.

## Step 4 — Write the feedback

```markdown
# [Talk] — practice run [n] — [date]

| Length | Pace | Fillers | Key points hit |
|---|---|---|---|
| [m:ss] / [limit] | [wpm] | [n] ([n]/min) | [x] of [y] |

## Fix these three first
1. [Most important] — "[quote]" → [one concrete change]
2. ...
3. ...

## Key points
- [Point] — hit at [m:ss]: "[sentence]"
- [Point] — **missed**

## Compared with last run
- [Length, pace, fillers, points: better / worse, by how much]
```

## Step 5 — Report

The scorecard, the three fixes, and the change since the last run. Keep it encouraging and specific; one concrete change beats ten general tips.

## Rules

- Coach; don't rewrite. Suggest a better opening line only if the user asks, and keep it in their voice.
- If the recording includes classmates or an audience, only score the user.
