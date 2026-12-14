---
schema: change.v1
run_id: run_01M9SQMQF8QFFBZT9VMG2MRSZP
step: impl
attempt: 2
skill: implement@1.6.0
inputs:
  - path: artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md
    sha256: 36a47763f1eb0af992bc0d89cd4d73bd1e7b590229d10bf4340d56191d215a80
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
resolves:
  - id: F-1
    how: 'Q-01 and U-1 are now blocking, so the run stops for the tech lead to take demo.md off the run branch before AC-13 is checked.'
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 6deedd7ac337d552a56d01666da9cb37ae65d9fc
    diff_sha256: 14c47ad2138956da8f15a5fc0b4296eb110e18418848ce6f1f83c5623bd4a94d
    files: [demo.md, web/src/pages/DashboardPage.tsx, web/src/styles.css]
claims:
  - id: C1
    text: 'The section is rendered by the page component `DashboardPage`, between the tiles and the Next appointments heading.'
    cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:CO-1']
  - id: C2
    text: 'The ring is a local component in DashboardPage.tsx beside the existing `Tile` component.'
    cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:Tile', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:CO-2']
  - id: C3
    text: 'The section heading takes its label from the existing `PERIODS` list.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L10']
  - id: C4
    text: 'The period label is looked up from the response''s own period name (`period: { name: Period; from: string; to: string }`), so heading and counts always come from the same response.'
    cites: ['sample-system:web/src/api/types.ts#L140']
  - id: C5
    text: 'While a new period loads, the async hook keeps the previous data (`...s, loading: true`), which is why the label follows the data rather than the select.'
    cites: ['sample-system:web/src/hooks/useAsync.ts#L15']
  - id: C6
    text: 'The counts come from the existing response totals (`noShows` and the others); no API change.'
    cites: ['sample-system:web/src/api/types.ts#L141']
  - id: C7
    text: 'Ring and swatch colours reuse the Completed badge colour `#1e6b34`.'
    cites: ['sample-system:web/src/styles.css#L77']
  - id: C8
    text: 'Ring and swatch colours reuse the Cancelled badge colour `#9b1c13`.'
    cites: ['sample-system:web/src/styles.css#L78']
  - id: C9
    text: 'Ring and swatch colours reuse the No-show badge colour `#5b2b9b`.'
    cites: ['sample-system:web/src/styles.css#L79']
  - id: C10
    text: 'The empty ring uses the existing border grey `#d5dae1`.'
    cites: ['sample-system:web/src/styles.css#L6']
  - id: C11
    text: 'The centre uses the existing surface colour variable `--surface` to hollow out the ring.'
    cites: ['sample-system:web/src/styles.css#L3']
  - id: C12
    text: 'The rate text size follows the existing tile value size, `font-size: 2rem`.'
    cites: ['sample-system:web/src/styles.css#L90']
  - id: C13
    text: 'role="img" covers the ring and centre only; the legend list sits outside it (`Ring and centre only`).'
    cites: ['runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-02']
  - id: C14
    text: 'An empty period gives the accessible name with zeros (`Same pattern, zeros`).'
    cites: ['runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-01']
  - id: C15
    text: 'The run branch diff also holds demo.md, a local guide titled `Running the Hospital Management demo locally` that this step did not write and the plan does not name.'
    cites: ['sample-system:demo.md#L1']
  - id: C16
    text: 'The plan limits the change to `web/src/pages/DashboardPage.tsx`, web/src/styles.css and the Dashboard test.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:REQ-17']
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20]
assumed: []
unknown: [{id: U-1, blocking: true}]
questions:
  - id: Q-01
    blocking: true
    ask: tech lead
    text: 'The run branch diff contains demo.md, which this change did not write and the plan does not allow (REQ-17, AC-13). Remove it from the run branch before the pull request?'
    why: 'AC-13 requires the changed files to be only DashboardPage.tsx, styles.css and the Dashboard test, so AC-13 cannot pass while demo.md is on the run branch. This step cannot remove it: demo.md is not a path the plan names, and taking it off the branch is a git change for the engineer.'
    evidence: ['sample-system:demo.md#L1', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:REQ-17', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:AC-13']
    options: ['Remove demo.md from the run branch before the PR (proposed default)', 'Keep demo.md in this PR']
    default: 'Remove demo.md from the run branch before the PR (proposed default)'
summary: 'Adds the Appointment outcomes section to the Dashboard: a CSS-only conic-gradient ring with the completion rate in the centre, a plain-text legend with counts and half-up percents, an empty-period state and an accessible name, in DashboardPage.tsx and styles.css only.'
---
# Change: HMS-47

## Summary
- **CO-1 DashboardPage:** renders the new `OutcomesRing` right after the tiles container and before the "Next appointments" heading (C1). It passes the three totals from the same response that feeds the tiles (C6), so the ring, centre and legend redraw in the same render as the tiles when the period changes (REQ-13).
- **CO-2 Outcomes ring:** a local function component in DashboardPage.tsx, placed next to `Tile` (C2).
  - It computes the total and each percent as `Math.round(count * 100 / total)`, which rounds a positive .5 up (REQ-6, REQ-8), or 0 when the total is 0 (REQ-12).
  - Its heading is "Appointment outcomes (<label>)". The label is looked up in `PERIODS` (C3) from the response's own period name (C4), not from the select. `useAsync` keeps the old data while a new period loads (C5), so heading and numbers never mismatch. The trade-off: the heading switches when the data arrives, at the same moment as the tile counts.
  - The ring plus its centre is one element with `role="img"` and the accessible name "Appointment outcomes, <label>: n completed (p%), n cancelled (p%), n no-shows (p%)" (REQ-14, C13). The same pattern with zeros is used for an empty period (REQ-15, C14).
  - The centre shows the rate and "completed", or only "No outcomes yet" when all counts are 0 (REQ-6, REQ-11).
  - The legend is a plain `<ul>` outside the image, with no links (REQ-7, REQ-9). Each line has a colour swatch and reads "<Label> <count> (<p>%)".
- **CO-3 Styles:** styles.css draws the ring with a conic gradient that starts at the top and runs clockwise: Completed, Cancelled, No-shows (REQ-3, REQ-5, REQ-16). The colours are the existing badge colours (C7 to C9).
  - Segment ends come inline as the custom properties `--completed-end` and `--cancelled-end`, from exact shares, not rounded percents (REQ-4). A test can read them with `style.getPropertyValue`.
  - An empty period gets the class `outcomes-ring-empty`, a plain `#d5dae1` ring (REQ-10, C10).
  - The centre is hollowed with `--surface` (C11), and the rate uses the tile value size (C12).
  - The ring diameter, thickness and swatch size are not given by the plan, which leaves them to this step. I picked them in line with the existing dashboard styles; no criterion tests them.
- **No API, database or package change** (REQ-16, REQ-17). The tiles, their links and the Next appointments table are untouched (REQ-18, REQ-19), and no existing test was edited (REQ-20).
- **Tests:** the plan's CO-4 adds new Dashboard test cases. That is the unit-test step's job, so this step wrote no tests.

## Changes
- web/src/pages/DashboardPage.tsx: CO-1 (renders the section) and CO-2 (the new `OutcomesRing` component; imports the `CSSProperties` type).
- web/src/styles.css: CO-3 (outcomes ring, centre, legend and swatch rules).
- demo.md: not written by this step and not part of the plan. It must come off the run branch before AC-13 can pass; see U-1 and Q-01 (C15, C16).

## Known
- REQ-1, REQ-2: the heading with the period label sits between the tiles and "Next appointments" (C1, C3, C4).
- REQ-3, REQ-4, REQ-5: the conic gradient runs clockwise from the top in the badge colours, with exact shares (C7 to C9).
- REQ-6, REQ-8: percents are rounded half up, each on its own.
- REQ-7, REQ-9: the legend lines are plain list items, with no links.
- REQ-10, REQ-11, REQ-12: the empty period gives a grey ring, "No outcomes yet" and 0 (0%) lines (C10).
- REQ-13: the section renders from the same response as the tiles (C5, C6).
- REQ-14, REQ-15: role="img" with the accessible name, the legend outside, and the zero pattern (C13, C14).
- REQ-16: CSS only; no package added.
- REQ-17: only DashboardPage.tsx and styles.css were edited by this step. demo.md in the branch diff is not from this step (U-1).
- REQ-18, REQ-19, REQ-20: the tile, table and test code were not changed.

## Assumed
None. The plan leaves the ring dimensions to this step, and no criterion depends on them.

## Unknown
- U-1 (blocking): the run branch diff includes demo.md (C15), which the plan does not allow (C16). Should it be removed from the run branch before the PR? See Q-01.

Resolved review findings:
- F-1: Q-01 and U-1 are now blocking, so the run stops for the tech lead to take demo.md off the run branch before AC-13 is checked.

## Open questions
- Q-01 (blocking, tech lead; answers U-1): the run branch diff contains demo.md, which this change did not write and the plan does not allow (REQ-17, AC-13). Remove it from the run branch before the pull request? Proposed default: remove demo.md from the run branch before the PR.
