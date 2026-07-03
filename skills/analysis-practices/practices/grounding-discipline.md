---
slug: grounding-discipline
name: Grounding Discipline
type: discipline
used_by: [analyze, drift, decisions]
use_when: [extracting-from-transcript, writing-any-claim-about-what-was-said, unknown-metadata]
tags: [quotes, traceability, honesty]
---

# Grounding Discipline

- **Purpose:** Make every claim in an artifact traceable to what was actually said, so the record
  beats memory and can settle divergent recollections without an argument.
- **When it applies:** Any time an agent writes a statement about a meeting — a decision, an action,
  an owner, a flag, a position. If it can't be grounded, it isn't written.
- **The moves:**
  1. For every claim, attach either a short **verbatim quote** or a **speaker+location reference**.
  2. Degrade the location gracefully to what the source supports: `(Speaker, [timestamp])` →
     `(Speaker, line N)` → `(Speaker)`.
  3. Quotes are verbatim substrings. When splicing fragments with an ellipsis, preserve the
     transcript's order — never reorder, even within one speaker's turn.
  4. Unknown stays unknown: a missing date, participant, or fact is written as `unknown`, never
     inferred from plausibility.
  5. Ownership follows acceptance: attribute an action only when the words show the person took it;
     an assignment nobody accepted is recorded with the flag "assigned by X; not confirmed on
     transcript".
- **What good looks like:** A skeptical participant can open the transcript at every citation and
  find the words; nothing in the artifact exists that couldn't survive that check.
- **Failure modes:** Paraphrase drift (the quote says less than the claim); confidence laundering
  (an inference presented in grounded clothing); filling template sections because they exist —
  an honest "none" beats a manufactured entry.
- **Stance note:** Grounding is the trust budget of the whole toolkit. One invented detail costs
  more than ten missing ones.
