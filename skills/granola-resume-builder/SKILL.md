---
name: granola-resume-builder
description: Mine your Granola meetings for things you actually did — shipped, sold, led, fixed, decided — and turn them into a brag doc and strong resume bullets with real numbers, each linked to the meeting that proves it. Use for "/resume-builder", "update my brag doc", "write resume bullets for my internship", or "what have I accomplished this semester".
---

# Resume builder

Students undersell themselves because they forget. The 100 units sold in week one, the workflow that saved the team a day, the event that got 200 people: it was said out loud in a meeting and never written down. This skill keeps a running brag doc from your meetings and turns it into resume bullets you can defend in an interview.

**Never invent or inflate.** Every number and claim traces to something said in a meeting or written in your notes, with a link. A bullet you can't back up in an interview is a liability. If a result was only planned, it's a plan, not an accomplishment.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Folders to scan | `Internship`, `Startup`, `Club`, `Networking` | |
| Roles to build bullets for | "GTM intern, Northwind (summer 2026)", "Co-founder, Crisp" | |
| Target roles | GTM, consulting, product | |
| Where the brag doc lives | `Career/brag-doc.md` | |
| Your name as it appears in transcripts | `Sam` | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `search_transcripts`, `get_meeting_transcript`.

## Step 2 — Find accomplishments

For each folder, since the last run (the brag doc lists processed meetings) or for the period the user names:
1. `get_meetings` for summaries.
2. `search_transcripts` for evidence of doing, not planning: "shipped", "launched", "sold", "finished", "closed", "we got", "signed", "saved", "grew", "booked", "built", "I set up", numbers and percentages.
3. Read the matching chunks with `get_meeting_transcript`. On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing. Count it only if:
   - the user did it, or clearly led it (not just attended), and
   - it happened (past tense, or confirmed in a later meeting).

Praise from others is gold ("this saved me a whole day"). Quote it exactly, with the person and date.

## Step 3 — Update the brag doc

```markdown
# Brag doc

## [Role / org]
- **[date] — [what you did]** — [result, with the number as said] — [Granola link]
  > "[quote from someone, if any]" — [person]
```

Newest first. Mark anything still in progress as _(in progress)_ and move it once a later meeting confirms the result.

## Step 4 — Write resume bullets

For each role, write 3–5 bullets from the strongest entries:
- **Start with a strong verb, then the result, then how.** "Sold 100 units in the first week by running four campus tastings and a waitlist."
- **One number per bullet,** exactly as stated in the meeting. If there's no number, don't make one up; say what changed instead.
- **Under 2 lines** each.
- **Tailor the order** to the target roles in Settings.

After each bullet, add the evidence in brackets: `[Nov 13 meeting; Nov 25 meeting]`. The user deletes these before pasting into the resume, but keeps them for interview prep.

Also list **missing numbers**: strong entries where a metric would make the bullet much better and the user probably knows it ("how many people came to the event?").

## Step 5 — Report

New brag-doc entries since last run, the bullets, and the missing numbers to fill in. If `granola-interview-coach` keeps a story bank, suggest which new entries deserve a full story.

## Rules

- Only the user's own work. Team results say "team of 5" and what the user's part was.
- Don't copy confidential numbers from an internship (revenue, customer names) into bullets unless the user confirms they can share them.
- The brag doc stays private; bullets are drafts for the user to edit.
