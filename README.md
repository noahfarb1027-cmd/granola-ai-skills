# Skills for Granola

Six AI skills that turn a student's [Granola](https://granola.ai) recordings into the work that comes after: study notes and exam prep for class, a CRM, an advice playbook and interview coaching for recruiting, and minutes with owners for clubs and group projects.

They connect to Granola through its MCP connector, so your AI assistant can read your meetings and then act on them in other tools.

**Where they run:** built for and used daily in Claude (app and Claude Code). Four of them have also been tried in ChatGPT against a real Granola account (see below); the three newest haven't been tried there yet.

| | Skill | What it does |
|---|---|---|
| **Study** | [`granola-lecture-notes`](skills/granola-lecture-notes/SKILL.md) | Turns a class recording, any handwritten notes, and your own comments into one study note per lecture, and keeps each course's exam flags and open questions up to date. |
| | [`granola-exam-prep`](skills/granola-exam-prep/SKILL.md) | Turns a whole course folder into a study guide weighted by what the professor stressed, a practice exam with an answer key, and flashcards for Anki or Quizlet. |
| **Recruit** | [`granola-crm-scan`](skills/granola-crm-scan/SKILL.md) | Reads your networking calls and updates your CRM (a Google Sheet or CSV): logs each call, adds new people, flags promises you owe, and drafts thank-yous in Gmail. Can run weekly on a schedule. |
| | [`granola-advice-library`](skills/granola-advice-library/SKILL.md) | Collects the advice from your calls into one doc grouped by theme, with a section at the top for advice several people gave you independently. |
| | [`granola-interview-coach`](skills/granola-interview-coach/SKILL.md) | Preps you for an interview from everything your calls taught you about the firm, then scores your mock-interview answers and builds a bank of your best stories. |
| **Lead** | [`granola-club-meetings`](skills/granola-club-meetings/SKILL.md) | Turns club, group-project or any folder's meetings into minutes with owners, a recap to send members, a running to-do list, a contribution log for group projects, and an end-of-year officer handoff doc. |

**Not using Claude?** [`recipes/`](recipes/README.md) has lite versions you can paste into Granola Chat as Recipes.

## What you need

- A Granola account, with meetings filed into folders (for example `Networking`, or one folder per class)
- Claude (or ChatGPT, see below), with the **Granola** connector turned on
- Optional: Google Sheets and Gmail connectors (CRM scan), and a calendar connector (lecture notes)
- **Granola Business for full history.** On the free plan, the MCP connector only reaches your last 30 days of notes and no transcripts. Students in the US, UK and Canada can get [12 months of Business free](https://www.granola.ai/students).

## Install

**Claude app:** download a skill's folder, zip it, and add it in Claude's skills settings. Then open the skill's `SKILL.md`, fill in the **Settings** table at the top, and save it.

**Claude Code:** copy the skill folder into `~/.claude/skills/`.

Then just ask, for example: "scan my Granola into my CRM", "what advice have I gotten about cold email?", "write up today's econ lecture", "make me flashcards for my micro midterm", "prep me for my Ramp interview", or "write up our e-board meeting".

## Using ChatGPT or Gemini?

Granola's MCP also connects to other assistants, and these skills are plain-English instructions. Here's how each one did in ChatGPT:

| Skill | In ChatGPT |
|---|---|
| `granola-advice-library` | Works as written. |
| `granola-club-meetings` | Its Notes mode is the former `granola-folder-notes`, which worked as written. Club and Project modes are untested there. |
| `granola-lecture-notes` | Works. It also caught a lecture with a fragmented transcript and flagged it instead of writing notes from bad audio. |
| `granola-crm-scan` | Reading calls, logging them and spotting promises all work. ChatGPT had no Google Sheets connector, so keep the CRM as a CSV there. Gmail drafts work if Gmail is connected. |

The ChatGPT runs were read-only trials: they produced the notes and CRM rows but didn't save files or create drafts. Gemini hasn't been tried yet.

To set one up:

1. Connect Granola to your assistant. For the CRM scan, also connect Google Sheets and Gmail.
2. Create a custom GPT (ChatGPT) or a Gem (Gemini), and paste the body of a skill's `SKILL.md` into its instructions. Leave out the `---` header block at the top.
3. Fill in the **Settings** table before you paste.
4. Skip the lines about loading tools with "ToolSearch". Those are Claude-specific, and other assistants can ignore them.

Scheduled weekly runs and Gmail drafts depend on what your assistant supports. If you try this, open an issue and say what worked and what didn't.

## Run it weekly

The CRM scan works best on a schedule. Ask Claude to set up a weekly scheduled task that runs `granola-crm-scan`, for example on Sunday night, before you plan the week.

## Rules the skills follow

- **Nothing invented.** Every name, quote and action item traces back to a Granola note, a transcript, or your own email. Blank is better than a guess.
- **Drafts only.** Nothing is sent or posted for you: the CRM scan creates Gmail drafts, and club recaps are handed to you to send.
- **Exact quotes stay exact.** If a transcript line is garbled, the skill writes `NONE` instead of cleaning it up.

## Why I built this

I'm a college student who runs most of my week through Granola: coffee chats, startup work and classes. Granola captures the conversations, and these skills make sure something actually happens after each one.

— [Noah Farb](https://noahfarb.com)

## License

MIT
