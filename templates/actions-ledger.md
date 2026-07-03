<!-- Action-ledger schema (slice 02, US-2). One ledger per series: meetings/<series-alias>/actions.md.
     THE SINGLE SOURCE OF TRUTH for action open/done status (ADR-009). Notes render from it and feed
     it; they never fork it. The analyze agent APPENDS and UPDATES entries — it never deletes,
     rewrites, or regenerates prior entries. Hand-edits by the user are allowed and win. -->
---
series: <series-alias>
ledger: actions
updated: YYYY-MM-DD
---

# Action ledger — <series-alias>

> Cumulative, append/update-only. One entry per agreed action. Status lives HERE, nowhere else.

## Open

### <action, stated plainly>
- **owner:** <Name | unassigned>  <!-- append "— assigned by X; not confirmed on transcript" when applicable -->
- **status:** open
- **from:** <YYYY-MM-DD | unknown> · notes/<file>.md
- **grounding:** "<short verbatim quote>" (<Speaker>, <location>)
- **due:** <only if stated in the transcript; omit otherwise>

## Done

### <action>
- **owner:** <Name>
- **status:** done — <YYYY-MM-DD | unknown>
- **from:** <YYYY-MM-DD | unknown> · notes/<file>.md
- **grounding:** "<quote that agreed it>" (<Speaker>, <location>)
- **done grounding:** "<quote from the later transcript that shows completion>" (<Speaker>, <location>)
