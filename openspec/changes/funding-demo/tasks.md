# Tasks: funding-demo

## 1. Close the kernel gap (ir-experiment)

- [ ] 1.1 Implement M10 cold-invocation per its existing OpenSpec change; gate green
- [ ] 1.2 Hand-verify the spoken Siri sentence; record result honestly in README

## 2. M11 visual editor seed (ir-experiment)

- [ ] 2.1 Renderer tags DOM nodes with `data-ir-path`
- [ ] 2.2 Click → highlight overlay + inspector focuses the IR node
- [ ] 2.3 `applyPatch` pure function in `src/ir/patch.nim`; golden tests on C and JS backends
- [ ] 2.4 Inspector edits (text, color, spacing) emit patches; commit creates a `"touch"`-mode version via the M6 extension contract
- [ ] 2.5 Playwright e2e: edit → new version in timeline, parent version unchanged
- [ ] 2.6 `scripts/verify.sh m11` wraps m1–m10 + the new e2e; green is done

## 3. Demo artifact

- [ ] 3.1 `demo/SCRIPT.md`: the 10-minute sequence with per-act stopwatch budgets
- [ ] 3.1b Layout legibility gate: automated check that rendered apps have
      non-overlapping bounds and theme-scale spacing; demo window/type size fixed
      and verified readable at 1080p with no zoom
- [ ] 3.2 Three full rehearsals against the clock; tighten until ≤10:00
- [ ] 3.3 Record one-take video from the real signed bundle

## 4. Evidence kit

- [ ] 4.1 `docs/EVIDENCE.md`: physics numbers (token counts, prompt-to-pixels p50, validation latency) measured by a script, not asserted
- [ ] 4.2 Velocity log auto-generated from git history (milestone dates, LOC)
- [ ] 4.3 Wedge math + bootstrap P&L (one page, numbers from VISION.md/this ledger)

## 5. Submit

- [ ] 5.1 SPC application drafted from VISION.md + evidence kit; demo video attached
- [ ] 5.2 Submit; log the date; return to building (no outreach loop)
