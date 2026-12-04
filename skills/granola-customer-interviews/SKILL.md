---
name: granola-customer-interviews
description: For student founders — turn recorded customer, user and expert interviews into a synthesis that grows with every call: pain points with real quotes, what people do today, what they'd pay, patterns across interviews, and the assumptions each call confirmed or broke. Use for "/customer-interviews", "synthesize my user interviews", "what are customers saying", or "did anyone confirm X".
---

# Customer interviews

Early founders talk to dozens of users and remember the one who loved the idea. The value is in the patterns: what eight out of ten people do today, the exact words they use for the problem, the price nobody would pay. This skill keeps a running synthesis, so every interview sharpens it instead of piling up in a folder.

**Never invent a quote, a number or a pattern.** Every pain point traces to a specific interview. A pattern needs at least two people, and the count is shown. "Customers want X" with no names behind it is how founders talk themselves into building the wrong thing.

## Settings — fill these in once

| Setting | Example | Yours |
|---|---|---|
| Company and what you're testing | "Snack cups for campus; testing price and where people buy" | |
| Granola folder(s) for interviews | `Customer interviews` | |
| Assumptions to test | "Students will pay $4", "they buy snacks between classes" | |
| Segments | students, staff, gym-goers | |
| Where the synthesis lives | `Research/synthesis.md` | |

## Step 1 — Tools

Load the Granola tools in one ToolSearch: `search_meetings`, `get_meetings`, `get_meeting_transcript`, `search_transcripts`.

## Step 2 — Pick the interviews

New interviews in the folder since the last run (the synthesis keeps a list of processed meetings), or the ones the user names. Skip internal team meetings.

## Step 3 — Pull out, per interview

From the full transcript (the interviewee is the non-Microphone channel on the user's recordings; in-person recordings may use "Speaker A/B" labels instead):
- **Who:** segment and context, no full names in the synthesis (use "P7, student athlete")
- **Current behavior:** what they actually do today, and the last time they did it. This beats opinions.
- **Pains:** in their exact words, with how often and how much it hurts
- **Workarounds and alternatives:** what they use instead, and what they pay for it
- **Willingness to pay:** only stated numbers, or real past spending. Mark hypothetical answers as hypothetical.
- **Reactions** to the idea or prototype, kept apart from their behavior
- **Assumptions:** for each one in Settings, whether this interview confirmed, contradicted or didn't touch it

Watch for leading questions in the user's own lines ("wouldn't it be great if…"). Mark answers to them as weak evidence.

## Step 4 — Update the synthesis

```markdown
# [Company] — customer research
[N] interviews · last updated [date]

## Assumptions scorecard
| Assumption | Confirmed | Contradicted | Not tested |
|---|---|---|---|

## Top pains (by number of people)
### [Pain, in customers' words] — [n] of [N]
- "[quote]" — P[#], [segment]

## What people do today
## Willingness to pay
## Surprises
## Next interviews should ask
## Processed meetings
- [meeting id] — P[#] — [date]
```

Also save a short per-interview note at `Research/interviews/P[#]-[date].md`.

## Step 5 — Report

What changed in the scorecard, any new pain mentioned by 3 or more people, and the single most surprising quote.

## Rules

- Get consent to record, and tell people how the notes will be used.
- No full names, emails or phone numbers in the synthesis. Keep the key to P-numbers in a separate private file.
- Hypothetical answers ("I'd probably pay…") are weak evidence. Never count them as demand.
