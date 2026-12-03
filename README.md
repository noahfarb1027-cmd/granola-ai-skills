# Skills for Granola

Four AI skills that turn your [Granola](https://granola.ai) meetings into actions: a CRM that updates itself, a playbook of the advice people give you, team meeting notes with owners on every action item, and lecture notes you'll actually study from.

They connect to Granola through its MCP connector, so your AI assistant can read your meetings and then act on them in other tools.

**Where they run:** built for and used daily in Claude (app and Claude Code). All four have also been tried in ChatGPT against a real Granola account. Three run as written there; the CRM scan needs one change (see below).

| Skill | What it does |
|---|---|
| [`granola-crm-scan`](skills/granola-crm-scan/SKILL.md) | Reads your networking calls and updates your CRM (a Google Sheet or CSV): logs each call, adds new people, flags promises you owe, and drafts thank-yous in Gmail. Can run weekly on a schedule. |
| [`granola-advice-library`](skills/granola-advice-library/SKILL.md) | Collects the advice from your calls into one doc grouped by theme, with a section at the top for advice several people gave you independently. |
| [`granola-folder-notes`](skills/granola-folder-notes/SKILL.md) | Point it at any Granola folder and every meeting becomes a clean note: TL;DR, decisions, action items with owners, and the transcript. |
| [`granola-lecture-notes`](skills/granola-lecture-notes/SKILL.md) | Turns a class recording, any handwritten notes, and your own comments into one study note per lecture, and keeps each course's exam flags and open questions up to date. |

**Not using Claude?** [`recipes/`](recipes/README.md) has lite versions you can paste into Granola Chat as Recipes.

## What you need

- A Granola account, with meetings filed into folders (for example `Networking`, or one folder per class)
- Claude (or ChatGPT, see below), with the **Granola** connector turned on
- Optional: Google Sheets and Gmail connectors (CRM scan), and a calendar connector (lecture notes)

## Install

**Claude app:** download a skill's folder, zip it, and add it in Claude's skills settings. Then open the skill's `SKILL.md`, fill in the **Settings** table at the top, and save it.

**Claude Code:** copy the skill folder into `~/.claude/skills/`.

Then just ask, for example: "scan my Granola into my CRM", "what advice have I gotten about cold email?", "catch up on my Product folder", or "write up today's econ lecture".

## Using ChatGPT or Gemini?

Granola's MCP also connects to other assistants, and these skills are plain-English instructions. Here's how each one did in ChatGPT:

| Skill | In ChatGPT |
|---|---|
| `granola-advice-library` | Works as written. |
| `granola-folder-notes` | Works as written. |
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
- **Drafts only.** The CRM scan creates Gmail drafts and never sends anything.
- **Exact quotes stay exact.** If a transcript line is garbled, the skill writes `NONE` instead of cleaning it up.

## Why I built this

I'm a college student who runs most of my week through Granola: coffee chats, startup work and classes. Granola captures the conversations, and these skills make sure something actually happens after each one.

— [Noah Farb](https://noahfarb.com)

## License

MIT
