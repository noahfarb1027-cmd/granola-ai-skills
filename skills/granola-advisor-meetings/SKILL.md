---
name: granola-advisor-meetings
description: Keep a running log for recurring one-on-ones with an advisor — thesis or research supervisor, independent-study professor, research-assistant PI, mentor — so each meeting starts where the last one ended. Captures feedback, decisions, next steps with dates, and what to bring next time. Use for "/advisor-meetings", "write up my thesis meeting", or "prep me for my meeting with my advisor".
---

# Advisor meetings

Thesis and research meetings run on continuity. The advisor remembers what they told you three weeks ago; you need to as well. This skill keeps one running log per advisor, writes up each meeting into it, and before the next one tells you what you promised to bring.

**Never invent feedback.** Every piece of advice, decision or deadline comes from a Granola note or transcript, quoted where the exact wording matters. Telling your advisor "as you suggested" about something they never said is a fast way to lose trust.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Advisors and their Granola folders | `Prof. Lee (thesis)` → folder `Thesis` | |
| Project for each advisor | "Senior thesis on housing vouchers" | |
| Where logs live | `Advisors/[name]-log.md` | |
| Key dates | proposal due Feb 1, draft due Apr 1 | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `get_meeting_attachment`.

## Mode 1 — Write up a meeting

1. Find the meeting the user names, or the latest one in that advisor's folder. Get the summary and the full transcript. On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.
2. Read the existing log first, so you know which next steps were open going into this meeting.
3. Extract:
   - **Feedback**, sorted into *must change*, *suggested* and *praise*. Quote the advisor on anything they framed as a requirement.
   - **Decisions:** research question, method, data, scope, title. Only what was settled.
   - **Next steps:** owner (you or the advisor) and a real date. "By next meeting" becomes the next meeting's date if it's known.
   - **Readings and contacts** the advisor suggested, exactly as named.
   - **Status of last time's next steps:** done, partly done or not discussed, based on what was said.
4. Add a dated entry to the top of the log:

```markdown
## [YYYY-MM-DD] — [one-line topic]   [Granola link]
**Last time's next steps:** [item — done / partly / not discussed]
**Feedback**
- Must change: [...]
- Suggested: [...]
- Praise: [...]
**Decisions:** [...]
**Next steps**
- [ ] **You** — [task] _(due [date])_
- [ ] **[Advisor]** — [task]
**Readings / people:** [...]
```

Keep a short **Current state** block at the top of the log (research question, method, next deadline) and update it when a decision changes it.

## Mode 2 — Prep for the next meeting

Read the log and produce a half-page brief:
- What you promised to bring, and whether it's ready (ask the user if you can't tell)
- Feedback you haven't addressed yet
- Two or three questions worth asking, built on what the advisor actually said
- Upcoming deadlines from Settings

## Rules

- Ask before recording. Many advisors are happy with it; some aren't. If the transcript suggests the advisor didn't know, flag it and don't quote them.
- Keep the advisor's words theirs. Paraphrase in the log, quote only where wording matters, and never put advice in their mouth.
- Don't draft graded thesis text from the meeting. Log ideas and feedback; the writing stays the user's.
