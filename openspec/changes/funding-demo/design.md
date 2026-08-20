# Design: funding-demo

## Where the work lives

Code changes land in `~/Desktop/ir-experiment` (the kernel repo, Nim, gates m1–m10).
This repo (`hexa-webflow`) holds the company-level ledger: vision, roadmap, this
change, and the application/evidence documents. No code is cloned from OnLook or
any external editor — OnLook is a UX reference only; its React-code-editing
architecture is incompatible with the IR ontology.

## M11 — visual editor seed

**Principle:** a gesture is just another producer of IR patches. The edit graph,
storage, timeline, and renderer do not change.

- **Hit-testing:** the renderer already knows which IR node produced each DOM node;
  tag rendered elements with their IR path (`data-ir-path`). Click → resolve path →
  highlight overlay (absolutely positioned box, no DOM mutation of the app).
- **Inspector becomes write-capable for a whitelist:** text content, color tokens,
  spacing values. Editing emits a *patch* — a pure function
  `applyPatch(doc, path, value) -> doc'` in `src/ir/` (Nim, both backends,
  golden-tested).
- **Versioning:** a committed patch calls the same accept path generation uses —
  new immutable version, parent = current head, mode `"touch"`. The mode registers
  the standard two functions (produce/mount) per the M6 extension contract; the
  timeline and history code are untouched.
- **What is not claimed at M11:** drag-to-reflow layout, multi-select, component
  extraction. Those are the hosted-editor phase.

## Layout legibility gate

The renderer already lays out from the theme's spacing scale; the gate makes that a
law instead of a habit. A small script (Playwright, reusing the m11 harness) walks
the rendered DOM of each demo app and asserts:

- element bounding boxes are pairwise non-overlapping (excluding ancestor/descendant
  containment),
- every text node is fully inside its box (no clipping),
- computed margins/paddings/gaps are members of the theme spacing scale.

It runs on *generated* output — whatever the prompt produces during rehearsal —
so legibility is a property of the system, not of a lucky take. The demo window and
type scale are fixed constants in `demo/SCRIPT.md`, checked once against a 1080p
no-zoom viewing.

## Demo script + evidence kit

Plain markdown, versioned, each claim annotated with its proof
(`gate: m8`, `commit: <hash>`, `measured: scripts/bench.sh`). The demo video is
recorded from `build/MealShamer.app` — the real signed bundle, no mockups.

## Gate

`scripts/verify.sh m11`: runs m1–m10, then a Playwright spec — click a rendered
element, edit its text in the inspector, assert a new version appears in the
timeline and the parent version is byte-identical to before (immutability law).
