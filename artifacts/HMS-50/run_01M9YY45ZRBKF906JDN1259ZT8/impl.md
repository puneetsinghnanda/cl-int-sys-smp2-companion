---
schema: change.v1
run_id: run_01M9YY45ZRBKF906JDN1259ZT8
step: impl
attempt: 2
skill: implement@1.6.0
inputs:
  - path: artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md
    sha256: 7fc2e052830d97274ac55ed9e0985f43e12aeea4424f3413a1257def27bbd333
  - path: context/conventions.md
    sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8
  - path: context/generated/module-map.json
    sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
code:
  - repo: sample-system
    base_sha: 032acadf92615bdfa995288be37bd8d21414babd
    head_sha: 63c519a51c38b0c3268c27a839ffb647c6b87e8a
    diff_sha256: 10002232283ec019395d624670f7857c00488e43a4f7331998e3b6c4adcd7a62
    files:
      - web/src/__tests__/PatientsPage.test.tsx
      - web/src/pages/PatientsPage.tsx
      - web/src/styles.css
claims:
  - id: C1
    text: "The Name cell change implements the plan component `New tag` (CO-1)."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md#item:CO-1"]
  - id: C2
    text: "The style change implements the plan component `badge-new` (CO-2)."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md#item:CO-2"]
  - id: C3
    text: "The new test block implements the plan component `Patient list tests` (CO-3)."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md#item:CO-3"]
  - id: C4
    text: "The hospital-local day of an instant comes from the existing helper `todayIn`."
    cites: ["sample-system:web/src/lib/format.ts#L32"]
  - id: C5
    text: "The first day of the window comes from the existing helper `addDaysTo`."
    cites: ["sample-system:web/src/lib/format.ts#L94"]
  - id: C6
    text: "The new day helper reuses the page's existing zone fallback to `Asia/Kolkata`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L16"]
  - id: C7
    text: "The screen-reader text uses the existing `.sr-only` class."
    cites: ["sample-system:web/src/styles.css#L98"]
  - id: C8
    text: "The badge-new colours are the existing teal tint `#E7F1F2` with #0B4F56 and dot #0B6B74."
    cites: ["sample-system:web/src/styles.css#L216"]
  - id: C9
    text: "Status is ignored when tagging, as decided: `Active and Inactive`."
    cites: ["runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-01"]
  - id: C10
    text: "The tag colour was chosen as the `Teal accent tint`."
    cites: ["runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-02"]
  - id: C11
    text: "The gap before the tag follows the existing pill spacing `margin-left: 8px`."
    cites: ["sample-system:web/src/styles.css#L222"]
  - id: C12
    text: "The page reads the existing list field `registeredAt`; no API type changes."
    cites: ["sample-system:web/src/api/types.ts#L88"]
  - id: C13
    text: "Rows are still rendered in response order by `list.data.items.map`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L99"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "The stray whitespace edit to the const set handler line is reverted, so that line matches the base commit again."
summary: "Adds a New tag after the name on the patient list for patients whose hospital-local registration date is today or one of the 6 days before, for Active and Inactive patients alike, styled as a teal badge-new pill with the screen-reader text New patient. Web-only: PatientsPage.tsx, styles.css and the patient list test."
---
# Change: HMS-50

## Summary
CO-1 (C1): `web/src/pages/PatientsPage.tsx` adds two small helpers next to the existing `startsAt`. `localDay` returns the hospital-local YYYY-MM-DD of an instant via `todayIn` (C4), with the page's existing fallback to Asia/Kolkata when the settings zone is missing or invalid (C6). `isNewPatient` compares the local day of `registeredAt` (C12) with today and with `addDaysTo(today, -6)` (C5), and returns false for an unparsable instant. The page computes today once per render. The Name cell keeps its Link unchanged and adds a `badge badge-new` span after it, outside the link, holding a visible New marked `aria-hidden="true"` and a `.sr-only` New patient (C7). The check never reads status, so Active and Inactive rows are tagged alike (C9). It runs on whatever rows the response holds, so every page, search and status filter works the same, and the rows keep their response order (C13).

CO-2 (C2): `web/src/styles.css` adds `.badge-new` after the redesign's status pills, with the teal tint chosen in A-02 (C8, C10). It inherits the `.badge` base and keeps its dot. Default: a gap of `margin-left: 8px`, the spacing the warning pill already uses (C11). Trade-off: a fixed gap rather than a flex wrapper keeps the cell markup minimal.

CO-3 (C3): `web/src/__tests__/PatientsPage.test.tsx` gets a new `PatientsPage New tag (HMS-50)` block, named by REQ id. It fakes only `Date` (at 12:00 on 16 Dec 2026 local, or 00:30 on 16 Dec local for the midnight case) so the existing tests' async rendering is not affected. Its cases cover the window ends, the local-midnight cases, the link, an Inactive patient, and the class and accessible text. The existing cases and their data are unchanged; only the vitest import gains `afterEach`.

No API, database, CI or lock file changed. The local type-check and lint passed.

Resolved finding F-1: The stray whitespace edit to the const set handler line is reverted, so that line matches the base commit again.

## Changes
- web/src/pages/PatientsPage.tsx: CO-1, the `localDay` and `isNewPatient` helpers and the New tag after the name link (REQ-1 to REQ-6, REQ-8, REQ-9, REQ-12).
- web/src/styles.css: CO-2, the `.badge-new` rule (REQ-7).
- web/src/__tests__/PatientsPage.test.tsx: CO-3, the new HMS-50 tests, named HMS-50 REQ-1, REQ-3; REQ-5; REQ-4 (two cases); REQ-2; REQ-6; REQ-7, REQ-8 (REQ-10, REQ-13).

## Known
- REQ-1: the tag sits right after the name link in the Name cell (C1).
- REQ-2: the Link is unchanged and the tag is a sibling after it (C1).
- REQ-3: the window runs from `addDaysTo(today, -6)` to today, by local date (C4, C5).
- REQ-4: both today and the registration day are read in the hospital zone, not the browser's or UTC (C4, C6).
- REQ-5: a local day before the window returns false, so no tag shows (C5).
- REQ-6: status is not read, so Inactive patients are tagged too (C9).
- REQ-7: the `badge badge-new` classes use the teal tint (C2, C8, C10).
- REQ-8: the visible New is hidden from screen readers and `.sr-only` gives New patient (C7).
- REQ-9: the check depends only on each row's registeredAt, on any page or filter (C12).
- REQ-10: the diff holds only the three planned files (code[].files).
- REQ-11: no file under api/ or db/ changed; the page reads the existing field (C12).
- REQ-12: columns, search, filters, count and paging code is untouched, and rows keep response order (C13).
- REQ-13: the existing test cases and data are unchanged; only an import gained `afterEach` (C3).

## Assumed
None.

## Unknown
None.

## Open questions
None.
