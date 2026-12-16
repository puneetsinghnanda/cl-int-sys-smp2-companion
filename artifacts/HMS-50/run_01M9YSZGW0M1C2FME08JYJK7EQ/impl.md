---
schema: change.v1
run_id: run_01M9YSZGW0M1C2FME08JYJK7EQ
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - path: artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/plan.md
    sha256: ef0ffeb7576fc4a688e77260c8fc2c12a89360f4294e6fca79f39c0517b704a3
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 032acadf92615bdfa995288be37bd8d21414babd
    head_sha: 328c0c24937dea6e2ac6216c51c2750c76930ab4
    diff_sha256: f329bd9e83b0dc5789cdf5773fb99aa055eb1506bd95dcce127a59ce4cf35c31
    files:
      - web/src/pages/PatientsPage.tsx
      - web/src/styles.css
claims:
  - id: C1
    text: "The patient list page lives in `web/src/pages/PatientsPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
  - id: C2
    text: "`todayIn` gives today's date as YYYY-MM-DD in a time zone and is reused for both today and the registration date."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:todayIn"]
  - id: C3
    text: "The plan's CO-1 puts the New tag in the `PatientsPage` Name cell with a local helper."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/plan.md#item:CO-1"]
  - id: C4
    text: "The plan's CO-2 adds a `badge-new` rule to styles.css."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/plan.md#item:CO-2"]
  - id: C5
    text: "The tag colour is `Filled blue`, as answered in the plan step."
    cites: ["runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-02"]
  - id: C6
    text: "A registration date after today also shows the tag: `Show the tag`."
    cites: ["runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-03"]
  - id: C7
    text: "The window follows the ticket's own rule: `Ticket AC2 rule`."
    cites: ["runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions: []
summary: "Patient list shows a filled-blue New tag (accessible text New patient) after the name link of patients registered today or the 6 hospital-local days before, or later; only PatientsPage.tsx and styles.css change."
---
# Change: HMS-50

## Summary
CO-1: `PatientsPage.tsx` gains a local `isNewPatient(registeredAt, timeZone)` helper. It takes the hospital zone from settings (falling back to Asia/Kolkata like `startsAt` does), computes today with `todayIn`, computes the registration date with `todayIn` on `registeredAt`, and returns true when the registration date is on or after today minus 6 days. That covers the ticket window (A-01) and any date after today (A-03). The Name cell keeps its link unchanged and renders the tag after it as `<span class="badge badge-new">` with an aria-hidden "New" and an `.sr-only` "New patient" (REQ-1, REQ-2, REQ-7). Columns, order, search, filter, count and paging code are untouched (REQ-11 to REQ-16).
CO-2: `styles.css` gets `.badge-new` with background `var(--focus)` and text `var(--surface)` (A-02, REQ-6), the dot hidden and the same left margin as `.badge-warning`.
No API, database or `web/src/api` file changes (REQ-9, REQ-10). The patient list tests (CO-3) are left to the unit-test step; the existing tests are not edited (REQ-17).

## Changes
- web/src/pages/PatientsPage.tsx — CO-1: `minusDays` and `isNewPatient` helpers; New tag after the name link in the Name cell.
- web/src/styles.css — CO-2: `.badge-new` rule (filled `--focus` blue, `--surface` text, no dot).

## Known
- REQ-1 to REQ-18: built as the approved plan states; window and edge cases per A-01 and A-03, colour per A-02.

## Assumed
None

## Unknown
- U-1 (non-blocking): the run's checkout is newer than the pinned pack commit (stale context pack), so the plan's line cites into PatientsPage.tsx and styles.css point at older lines; the badge rules now sit at a different place in styles.css and `.badge-scheduled` is a light blue tint. The filled `--focus` blue with white text still differs from every status badge. No question: the context owner should refresh the pack.

## Open questions
None
