# Proposal: funding-demo

## Why

Everything in VISION.md gates on one artifact: a 10-minute live demo that no other
AI app builder can perform, packaged as (a) the South Park Commons application and
(b) a pre-seed-ready evidence kit — while the company remains bootstrap-first and
never *needs* the check. Funding is leverage, the demo is the lever.

## What changes

- **ir-experiment M10 lands** (cold Siri invocation — change already scaffolded there),
  closing the last "not claimed" gap in the platform-escape story.
- **ir-experiment gains M11: the visual editor seed** ("OnLook from day one"):
  click an element in the live render → highlight → inspect its IR node → edit →
  the gesture becomes an IR patch → a new version in the existing edit graph,
  sibling to prompt-morphs. Scope is deliberately thin: select, highlight,
  text/color/spacing edits. No drag-layout in this change.
- **The demo script** becomes a versioned artifact (`demo/SCRIPT.md` in ir-experiment):
  prompt → app (~1s) → touch-edit → morph with state intact → time-travel →
  Siri runs it cold. Rehearsed against a stopwatch; ≤10 minutes.
- **The evidence kit** (`docs/EVIDENCE.md`): the physics numbers (tokens, latency,
  validation), the velocity log (M1–M9 dates from git), the wedge math, the
  bootstrap P&L. Every claim traces to a gate script or a commit hash.
- **SPC application submitted** with the demo video recorded from the real binary.

## Capabilities touched

- `visual-editing` (new): direct manipulation of the live render as IR patches.
- `demo-evidence` (new): the demo script + evidence kit as maintained, versioned docs.

## Non-goals

Hosted platform, CMS/commerce blocks, AI-graph builder, Android, brownfield —
all later phases per VISION.md. No fundraising outreach beyond the SPC application
until OSS-pull evidence exists.

## Definition of done

`scripts/verify.sh m11` green in ir-experiment (editor e2e + gates m1–m10), the
10-minute run-through recorded in one take, application submitted.
