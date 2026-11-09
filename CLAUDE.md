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

## Current scope (slices 01-09 built + slice 10 built; EXAMPLE-verified, real-transcript dogfoods pending)
Six agents:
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
- `agents/self-coach.md` — slice 10 (D34, Speaker-Coach model): diarized + timestamped transcript
  (.vtt or labeled markdown) + requester's self-declared identity → the requester's OWN airtime
  share, longest monologue, talk/listen ratio; SELF-VIEW ONLY — refuses anyone else's stats and all
  comparison/ranking framings (group scorecard permanently banned, D35/AC-X7 untouched); honest
  "not computable" without diarization/timestamps; chat-first, optional save to
  `meetings/<series>/self/<name>-<date>.md` — never into shared notes/ledgers; consent gate applies.
  Undoggfoodable until a diarized .vtt export exists; Benji's explicit self-view ack is open.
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

<!-- BEGIN nWave-beta-section (managed by nwave-ai; do not edit) -->

## nWave (beta) — How to Work in This Project

Three routes are open to a Request:
- Spine waves (whole-feature default): wave gates, independent review and
  source-blind EXAMINE where applicable; durable authorities. Evolution retains
  lasting facts; integration closes delivered work.
- Host-led nwdes steps: the root runs roles with generated prompts. Roles record
  typed values with kind verbs and close. nwdes builds and
  writes authority/run records; the host submits/retains no role reply.
  Public oracle before code; nwdes launches no model. Details: nw-nwdes skill and nwdes --help.
- Working directly: fastest; no gates, independent review or retained authority,
  so nothing attests the result.

The LLM chooses the route by what survives and the cost of late refusal,
and invokes the applicable waves. The final whole-candidate review and integration happen once per Request; embedded per-slice refinement reviews provide early feedback, not final approval.
Each Request opens with the LLM's working S/M/L assessment and why, which never decides the route.
The LLM revises it as evidence changes and suggests the fastest route that
keeps what must survive, naming what a faster one gives up; the user decides genuine scope and trade-offs.
Working directly remains open when little must survive.
Human WIP limit: 2. Finish open work before starting new work; nWave refuses
nothing by count.
When a review or EXAMINE rejects work, or new work is ready, the Lane flow
of the nw-throughput skill holds what comes next.
Whichever route this Request takes, say which one.

nWave is a spine-driven delivery framework. Wave commands (`/nw-*`) carry the
gates; skills carry on-demand knowledge; agents execute. This section is an
INDEX.

Human authority decides genuine scope/trade-offs.

| User wants... | Load / run |
|---|---|
| Validate a problem is real | `/nw-discover` |
| Compare solution directions | `/nw-diverge` |
| Clarify jobs, journeys, outcomes | `/nw-discuss` |
| Architecture, reuse, boundaries | `/nw-design` |
| Deployment / operational constraints | `/nw-devops` |
| Executable public oracle | `/nw-distill` |
| Dispatch one Request | `/nw-deliver` |
| Fix one observed defect | `/nw-bugfix` |
| Review an artifact or diff | `/nw-review` |
| Reduce a noisy test suite | `/nw-optimize-tests` |
| Explicit mutation probe | `/nw-mutation-test` |
| Resume after an interruption | Read-only: `git worktree list`, then `lanes/<feature>/docs/feature/<feature>/handoff.json` and skill `nw-nwdes` |
| Run several lanes in parallel | skill `nw-swarm` |
| Fuller S/M/L evidence, splitting a Request | skill `nw-auto` |
| Anything else — methodology, routing, "what do I do" | skill `nw-buddy` |

**Batch independent tool calls in one turn (one per turn is a violation); sequence only when one result feeds the next.**

### Asking the User a Question

Fixed shape, every time: **context** -> **recommendation** -> **options** (each
with its consequence/risk) -> one direct question. Real section headers and
bold labels — never a wall of text. User-facing output follows **ASD-STE100**
(Simplified Technical English).

Owner answer pending: independent ready work continues; only dependent work waits. Boundary and durable record: `nw-auto` §4.

### Communication

<!-- GENERATED:communication-rules START — source of truth: nwave_ai.platform.effective_config() (ADR-CFG-001 Slice 2 -- ~/.nwave/config.json + .nwave/config.json); do not hand-edit (docgen renders this region) -->
- Communication verbosity: **standard**
- Commit attribution: **enabled**
<!-- GENERATED:communication-rules END -->

### Privacy — Non-Negotiable

nWave stores workflow data locally and collects no telemetry. Jev, a remote question service, is on by default for supported questions and sends only permitted data classes; refuse it with `--jev unauthorized` or `"jev": "unauthorized"` in `~/.nwave/config.json`. `TYPESAFE_API_KEY` is only Jev's technical prerequisite, not its authorization ([PRIVACY.md](../../PRIVACY.md)). Feedback via GitHub Issues is welcome, never required.

<!-- END nWave-beta-section -->
