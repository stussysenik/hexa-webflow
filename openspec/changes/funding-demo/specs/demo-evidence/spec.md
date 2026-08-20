# demo-evidence

## ADDED Requirements

### Requirement: The demo is a rehearsed, timed, versioned artifact
The demo SHALL be documented in `demo/SCRIPT.md` with per-act time budgets and
SHALL complete in at most 10 minutes against a stopwatch, performed on the real
signed bundle.

#### Scenario: full run within budget
- **WHEN** the script is performed end to end (prompt → touch-edit → morph →
  time-travel → cold Siri invocation)
- **THEN** total elapsed time is ≤ 10:00 and every act uses the real binary

### Requirement: Every evidence claim traces to a proof
`docs/EVIDENCE.md` SHALL annotate each quantitative claim with its source: a gate
script, a commit hash, or a measurement script — never an assertion.

#### Scenario: physics numbers are measured
- **WHEN** the evidence kit cites prompt-to-pixels latency or token counts
- **THEN** the cited number is reproducible by running the referenced script

### Requirement: Generated layouts are structurally legible
Every app rendered during the demo SHALL obey the theme's spacing scale and grid:
no overlapping elements, no clipped text, a consistent type scale — enforced by the
renderer's layout rules, not by cherry-picking lucky generations.

#### Scenario: layout laws hold on generated output
- **WHEN** any prompt in the demo script produces an app
- **THEN** an automated layout check (element bounds pairwise non-overlapping,
  spacing values drawn from the theme scale) passes on the rendered result

### Requirement: The demo is readable at presentation scale
The demo SHALL be performed at a fixed window size and type scale that is readable
on a 1080p projection from the back of a room — no zooming, panning, or cursor
theatrics required to follow any act.

#### Scenario: no-zoom run-through
- **WHEN** the recorded one-take video plays at 100% with no zoom
- **THEN** every on-screen text element in every act is legible at 1080p
