<!-- Meeting-note schema (walking skeleton, US-1). The analyze agent follows this exactly.
     Grounding location degrades gracefully: (Speaker, [timestamp]) → (Speaker, line N) → (Speaker).
     Unknown frontmatter facts are written as `unknown` — never inferred or invented. -->
---
source_transcript: meetings/<series-alias>/transcripts/<file>.md
meeting_date: YYYY-MM-DD | unknown
participants: [Name, Name, ...]
consent_posture: "<verbatim reference from profile.md — who permitted, when>"
series: <series-alias>
---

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

## Open topics
- <topic discussed but not decided/owned> — <one line on where it was left>, grounding (<Speaker>, <location>)
