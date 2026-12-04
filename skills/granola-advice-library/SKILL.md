---
name: granola-advice-library
description: Pull the advice people give you on Granola-recorded calls into one running playbook grouped by theme, showing where several advisors agree. Use for "/granola-advice-library", "add this call's advice to my library", or "what advice have I gotten about X".
---

# Advice library

If you take a lot of coffee chats, the advice blurs together within a week. This skill keeps one living document of what people actually told you. It groups the advice by theme, traces each piece to who said it and when, and keeps a section at the top for advice several people gave independently. That's usually the advice worth acting on.

**Only record advice the other person actually gave.** Leave out the user's own ideas, your own suggestions, and generic tips the call happened to touch on. If you can't point to where in the transcript they said it, leave it out.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Where the library lives | A doc or markdown file named `advice-library.md` | |
| Granola folders to read | `Networking`, `Speaker events` | |
| Your own email addresses | `you@school.edu` | |

## Step 1 — Tools and current library

Load the Granola tools in one ToolSearch: `list_meeting_folders`, `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`.

Read the library. Its last section, **Processed meetings**, lists every Granola meeting ID already mined. If the library doesn't exist yet, create it from the template in Step 4.

## Step 2 — Pick the meetings

- **The user names a call** ("add yesterday's call with Sam"): that one, even if it isn't filed in a folder.
- **"Catch up," or no specifics:** every meeting in the settings folders that isn't listed under Processed meetings.
- **A question** ("what have people said about cold email?"): answer from the library. Only mine new meetings if the user asks, or if the library has nothing on it.

## Step 3 — Pull the advice

Read the summary with `get_meetings` to find the advice sections, then the transcript with `get_meeting_transcript` to confirm who said what and what they meant. On the user's own recordings, the Microphone channel is the user; the advice comes from the other side. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing.

For each real piece of advice, capture:
- **The advice**, in your own words, as one concrete, actionable line. "Build something for the company before you interview" is good; "be proactive" is too vague to act on.
- **Why, or the example they gave**, in one line. The stories are what make advice stick.
- **Who:** name, role and org (only as stated), the date, and the Granola note link.
- **In their words** (optional): one short line copied exactly, only when the exact wording matters.

A good call usually yields three to six entries. A call with no advice gets none; just mark it processed.

## Step 4 — Write it in

Put each entry under the theme that fits best. Start with these themes, and add a new one only when three or more entries don't fit any of them:

- Getting in the door
- Outreach & emails
- Proof of work
- Interviews & standing out
- Choosing roles & companies
- Startups & ideas
- Career path

If a new entry says the same thing as an existing one, **don't duplicate it.** Add the new person to that entry instead: "Also: [Name], YYYY-MM-DD". That's how agreement shows up.

Then update **Where advisors agree** at the top: every piece of advice now backed by two or more people, one line each, with the count and the names.

```markdown
# Advice library

_What people have told me on calls. Updated YYYY-MM-DD from Granola._

## Where advisors agree
- **[Advice, one line.]** ([count]) [Name], [Name]

## Getting in the door
- **[Advice, one line.]** [Why / their example, one line.]
  — [Name], [Role, Org] · YYYY-MM-DD · [Granola](link)
  Status: [ ]   (the user ticks this once they've acted on it)

---
## Processed meetings
- [meeting id] — [title] — YYYY-MM-DD — [n] entries
```

The `Status: [ ]` box belongs to the user. Never tick or clear it yourself. When you save, carry over every existing line, including the user's own edits.

## Step 5 — Report

Give one line per meeting you mined (who it was with, how many entries), then list any advice that newly reached **Where advisors agree**.
