# LetPeopleAlign

A markdown-native Claude Code plugin that turns transcribed meetings into grounded, alignment-grade
notes — Summary, Decisions, Actions, Open topics — where every decision and every action is traceable
to what was actually said, so divergent recollections die before they cost a decision cycle.

## Ethics posture (non-negotiable)

- **Consent-first.** A series' `profile.md` must record who permitted the analysis and when, before
  the first run. No covert path, no flag to skip it.
- **Local and gitignored.** Real transcripts and notes never enter version control — `meetings/` is
  ignored except the fictional `EXAMPLE-*` series.
- **Align, never expose.** The agent refuses "build a case against X" framing. Every note line is
  written as if every person named in it will read it — because they should be able to.
- **No network, no telemetry.** The plugin reads and writes local markdown files. Nothing else.

## Install

```
claude --plugin-dir .
```

## Example

Try it on the committed fictional example series:

```
Analyze meetings/EXAMPLE-project-horizon/transcripts/project-horizon-sync.md into series EXAMPLE-project-horizon
```

The expected output is `meetings/EXAMPLE-project-horizon/notes/project-horizon-sync-note.md`.

**Status: walking skeleton — analyze agent only.**
