# CLAUDE.md — LetPeopleAlign

Guidance for Claude Code working in this repo. Keep this current; it's loaded every session.

## What this is
A markdown-native meeting-transcript alignment toolkit, shipped as a **Claude Code plugin**: the repo
root *is* the plugin (`.claude-plugin/plugin.json` + `agents/` + `templates/`). No app, no runtime, no
build. "Logic" lives in agent prompts; "data" is markdown + YAML frontmatter on the filesystem.
Sibling of LetPeopleGrow / LetPeopleWorkShop / CaseStudyBuilder — same architecture; **series-shaped**
(the durable entity is a meeting series over time).

**Developing here:** test with `claude --plugin-dir .` (loads this repo as a plugin).

## Two path worlds (important)
- **Toolkit files** (bundled in the plugin) are read via **`${CLAUDE_PLUGIN_ROOT}/...`** — e.g.
  `${CLAUDE_PLUGIN_ROOT}/templates/note.md`. Resolves both when installed and under `--plugin-dir`.
- **User content** is **project-relative**: `meetings/<series-alias>/`. Never read/write user content
  via `${CLAUDE_PLUGIN_ROOT}`.

## The ethics spine (non-negotiable — this is the product's trust)
- **Consent gate.** `profile.md` must record a consent posture before the first analysis. No covert
  path. The agent stops and writes no note without it.
- **Write-as-if-they-read-it.** Every note line must be shareable with every person named in it.
- **Align, never expose.** Refuse case-building, covert analysis, "everything X got wrong" framing.
- **Local & gitignored.** `meetings/` is ignored except the fictional `EXAMPLE-*` series. Real
  transcripts never enter git.
- **Grounded, never generic.** Every Decision and Action traces to a verbatim quote or speaker
  reference. Unknown metadata is written as `unknown`, never invented. Spliced quotes preserve
  transcript order. Transcripts are read-only, always.
- **No network, no telemetry.** The plugin never calls out.

## Current scope (all slices 01-09 built; EXAMPLE-verified, real-transcript dogfoods pending)
Five agents:
- `agents/analyze.md` — transcript → grounded note + missing-action flags + follow-up drafts +
  `actions.md` ledger + series carry-over (2nd+ meetings open with still-open actions and their age);
  honest refusal on garbage input — no note, no fabrication.
- `agents/drift.md` — ≥2 analyzed notes of ONE series → both-sides-grounded, alignment-framed
  position-change observations in `patterns.md`; refuses <2 meetings and all exposure framings.
- `agents/improve.md` — ONE existing analyze note → meeting-AS-SYSTEM critique (purpose, time-boxing,
  decision latency, circularity, loop-closure, meeting-vs-async). AC-X7 hard rule: NO per-person
  talk-time tallies, domination verdicts, or rankings — participation only as whole-room facilitation
  moves; refuses who-wasted-time/rank-the-participants requests. Never reads the raw transcript.
- `agents/prep.md` — before the next meeting of a series: reads notes + `actions.md` + `patterns.md`
  (+ `decisions.md` if present) → alignment-framed prep sheet (open actions with age, undecided
  topics, position shifts as confirm-together prompts). Never ambush; thin history stated honestly.
- `agents/decisions.md` — reads a series' notes → maintains `decisions.md` (the SECOND ledger,
  ADR-010): decision + date decided + first-raised + lead-time where groundable; honest
  "first raised: not found in series notes — lead-time not computable" otherwise; STRICTLY
  single-series (D28); append/update, never overwrite.
Skill: `skills/analysis-practices/` — the method home (grounding, decision routing, alignment
framing, meeting effectiveness, drift framing, prep framing, decision lead-time); agents cite
practices by slug. The skill's meeting-improvement content is itself scoring-free (D33).
Templates: `note.md`, `profile.md`, `actions-ledger.md`, `patterns.md`. `actions.md` is the SINGLE
source of truth for action open/done status — append/update, never overwrite (ADR-009). Agents never
call each other — they compose only via the series folder (ADR-008/ADR-010).
Templates also: `decisions-ledger.md`. Packaging: manifest + marketplace + full README (posture
before usage) shipped; the committed fictional `EXAMPLE-project-horizon` series demonstrates every
artifact type. Remaining: founder-only real-transcript dogfoods per slice and the timed non-founder
install test (K6).
