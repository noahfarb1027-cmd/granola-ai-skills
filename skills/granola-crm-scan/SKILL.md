---
name: granola-crm-scan
description: Turn the networking calls you record in Granola into CRM updates. Logs each call, adds new people, flags promises you made, and drafts thank-you emails. Use for "/granola-crm-scan", "scan my Granola into my CRM", "log this week's calls", or a weekly scheduled run.
---

# Granola → CRM scan

The details that make a coffee chat useful fade within days: what they offered, what you promised, the one thing they said. This skill reads the calls you recorded in Granola, updates your CRM, and shows you what you owe people.

**Never invent a fact about a person.** Every cell you fill must trace back to the Granola note, the transcript, or the user's email or calendar. A blank cell is always fine; a guess is not. CRM fields get pasted into real emails.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Granola folder to scan | `Networking` | |
| Your own email addresses (never added as contacts) | `you@school.edu`, `you@gmail.com` | |
| CRM location | A Google Sheet named `Networking CRM`, tab `Contacts` (or a CSV file path) | |
| Scan log location | A tab named `Scan log` in the same Sheet (or a markdown file) | |
| Draft thank-you emails? | yes (needs a Gmail connector) | |
| Folders that are never networking | `Classes`, `Team standups` | |

If a setting is blank the first time this runs, ask the user once, then suggest they save the answer in this table.

### CRM columns

The skill expects these columns, in any order. If the Sheet is empty, create them as the header row.

`Name · Email · Org · Role · How We Met · First Met · Last Contact · Owes Reply · What They Offered · Personal Detail · Notes`

- **Last Contact**: `YYYY-MM-DD`, the date of the most recent conversation.
- **Owes Reply**: what *you* promised and haven't done yet, quoted and dated. Clear it once it's done.
- **Personal Detail**: one line the person actually said, copied exactly, in quotation marks, or the word `NONE`. Never a paraphrase.

## Step 1 — Date and tools

Get today's date in the user's time zone with `date` before using any date.

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`, `list_meeting_folders`. Load the Google Sheets tools (`get_values`, `update_values`, `append_values`) if the CRM is a Sheet, and Gmail tools (`search_threads`, `create_draft`) if drafting is on.

## Step 2 — Find the new calls

1. Read the scan log. It lists every Granola meeting ID already processed and the date of the last run. With no log, look back 7 days.
2. Read the CRM so you can match people.
3. Search Granola from the last run through today:
   - **The networking folder.** Every meeting there is a candidate.
   - **Unfiled calls with people already in the CRM.** Search the user's meetings with no folder, and keep one only if an attendee's email matches a CRM row. People forget to file calls with contacts they already know.
4. Skip anything in the scan log, empty notes, and notes with no summary or transcript yet (report those as "not ready").

Unfiled calls with people who are *not* in the CRM: don't process them. List them in the report as "Unfiled — add to your networking folder?" and let the user decide. Never treat meetings in the "never networking" folders as networking.

## Step 3 — Read each call

Use `get_meetings` for the summary, attendees and note link, then `get_meeting_transcript` for what was actually said. From those, work out:

- **Who the other person is.** Use the attendee email first. For phone or in-person calls with no invite, take the name from the title or transcript and leave the email blank unless email confirms it. On the user's own recordings, the Microphone channel is the user. Phone and in-person recordings often label speakers "Speaker A", "Speaker B" instead; if you can't tell which one is the user, say so rather than guessing. Don't decide who is speaking from "I" in the text.
- **What they offered**: intros, a referral, forwarding something, a follow-up call.
- **What the user promised**: "I'll send you…", "I'll have it by Friday". Only the user's own promises.
- **One quotable line**: something substantive they said, copied exactly from the transcript. Choose advice or an offer, not small talk. If the line is garbled, write `NONE` instead of tidying it up.
- **Org and role**: only if stated in the call, the invite, or email.

## Step 4 — Update the CRM

Match on email first, then full name, then first name plus org. Check near-misses before you add anyone new.

**Someone already in the CRM:**
- Set `Last Contact` to the date of the call.
- Set `Owes Reply` to the user's promise, quoted and dated. If the call fulfilled an earlier promise, clear it.
- Replace `Personal Detail` only if it's `NONE` or a scheduling line and you have a better exact quote.
- Update `What They Offered` with what they offered on this call.
- Append to `Notes`: `YYYY-MM-DD (Granola): [one-line summary] [note link]`. Never rewrite earlier notes.

**A new person:** append a row. Set `How We Met` to how the call came about if that's stated (a referral, a cold email), otherwise `Granola call YYYY-MM-DD`. Before adding, search the user's email for the name to confirm their address and org.

With a Google Sheet, use `update_values` on the specific row and columns you changed, and `append_values` for new rows. Never rewrite the whole sheet. With a CSV, edit it with a small script, not by hand.

## Step 5 — Thank-you drafts (optional)

For calls from the last 3 days, check whether the user has already emailed that person since the call. If not, create a Gmail draft. Reply on the thread that scheduled the call if there is one, mention one specific thing from the call, and keep it short. Put **XXX** where a detail is unclear. **Create drafts only. Never send.**

## Step 6 — Scan log

Add a run entry to the scan log:

```
Run YYYY-MM-DD
- [meeting id] — [title] — LOG [name] | ADD [name] | SKIPPED ([reason])
```

Log every processed meeting, including skipped ones, so the next run doesn't reread them. Leave "not ready" and "unfiled" meetings out of the log so they come up again next run.

## Step 7 — Report

Keep it short:
- **Promises the user owes**, with dates. These go first.
- Calls processed: who, and whether you logged or added them, one line each.
- Drafts waiting in Gmail.
- Unfiled calls and notes that weren't ready.
- Blank fields worth filling in while the call is still fresh.

## Pairs well with

The `granola-advice-library` skill. Run it on the same meetings to collect the advice from these calls into one playbook.
