<!-- Meeting-note schema (US-1/US-2/US-3). The analyze agent follows this exactly.
     Grounding location degrades gracefully: (Speaker, [timestamp]) → (Speaker, line N) → (Speaker).
     Unknown frontmatter facts are written as `unknown` — never inferred or invented. -->
---
source_transcript: meetings/<series-alias>/transcripts/<file>.md
meeting_date: YYYY-MM-DD | unknown
participants: [Name, Name, ...]
consent_posture: "<verbatim reference from profile.md — who permitted, when>"
series: <series-alias>
---

## Carried over
<!-- 2nd+ meetings of a series only — omit entirely on the first meeting. Rendered FROM actions.md
     (the single source of truth), never re-derived from old notes. Age from real dates only;
     if a date is unknown, write "(open since unknown)" — never a fabricated day count. -->
- Carried over from <date>: <owner> — <action> (open, N days)
- Carried over from <date>: <owner> — <action> — → done this meeting: "<quote>" (<Speaker>, <location>)

## Summary
2-4 sentences on what the meeting was actually about and what it produced, grounded — no editorializing.

## Decisions
- **<decision stated plainly>** — grounding: "<short verbatim quote>" (<Speaker>, <location>)
- (one bullet per decision; every bullet carries a quote or speaker+location reference)
- If no decisions were made: "No decisions were reached in this meeting."

## Actions
- **<action>** — owner: <Name | unassigned> — grounding: "<short verbatim quote>" (<Speaker>, <location>)
- (one bullet per agreed action; owner grounded or `unassigned`, never guessed;
  if the assignee never verbally accepted, append "assigned by X; not confirmed on transcript")
- If none: "No actions were agreed."

## Missing actions
<!-- Topics that ended without closure. Reason is one of: discussed-no-decision | decision-no-owner.
     Flags point at TOPICS, never at people. Grounded like everything else. -->
- **<topic>** — <discussed-no-decision | decision-no-owner>: <one line on the gap> — grounding: "<quote>" (<Speaker>, <location>)
- If none: "No missing actions flagged."

## Follow-up drafts
<!-- One paste-ready message per OWNED action (none for owner: unassigned). Alignment-first:
     quotes what the owner themselves said; no gotcha tone; written as if the owner reads it.
     Text only — the plugin never sends anything; the human copies, edits, sends, or drops. -->
### To <Name> — re: <action>
> <the draft message, quoting the owner's own words>

## Open topics
- <topic discussed but not decided/owned> — <one line on where it was left>, grounding (<Speaker>, <location>)
