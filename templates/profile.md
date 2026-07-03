<!-- Series-profile schema (walking skeleton). One profile per meeting series.
     The consent posture is a STRUCTURAL PRECONDITION: the analyze agent writes no note without it. -->
---
series: <series-alias>
participants: [Name, Name, ...]
cadence: <weekly | biweekly | ad-hoc | ...>
consent_posture: "<who permitted the analysis of this series' transcripts, and when — REQUIRED before first analysis>"
---

## Series
One or two lines on what this meeting series is.

## Speaker map (optional)
<!-- For machine-diarized transcripts ("Speaker 1", "Speaker 2"): map labels to names here.
     Placeholder for OQ-1 — exact format pinned in a later slice. -->
- Speaker 1: <Name>
