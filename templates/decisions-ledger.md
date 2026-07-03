<!-- Decision-ledger schema (slice 09, US-9, D28/D32). One ledger per series:
     meetings/<series-alias>/decisions.md — the SECOND series ledger (ADR-010): actions.md owns
     action open/done; THIS file owns the decision record + lead-time. Append/update only; the
     decisions agent never deletes, rewrites, or regenerates prior entries. STRICTLY single-series:
     no cross-series totals, trends, or org-wide analytics. Lead-time only where both anchors are
     grounded in this series' notes — otherwise the honest "not computable" line, never an estimate. -->
---
series: <series-alias>
ledger: decisions
updated: YYYY-MM-DD
---

# Decision ledger — <series-alias>

> Cumulative, append/update-only. One entry per decision the series' notes record as decided.
> Lead-time measures the series' decision hygiene — never a person.

### <decision stated plainly>
- **decided:** <YYYY-MM-DD | unknown> · notes/<file>.md
- **grounding:** "<short verbatim quote of the assent>" (<Speaker(s)>)
- **first raised:** <YYYY-MM-DD · notes/<file>.md — "<what shows the question was already on the
  table>" | not found in series notes — lead-time not computable.>
- **lead-time:** <N days | omitted when not computable>
