---
schema: change.v1
run_id: run_01MA9GTVW8YTEPRPR1FNX83CKB
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md, sha256: deba3df54d223b13d70a1223c96000f88a925d1f2c4d16f886846c8f1f305042}
  - {path: context/conventions.md, sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8}
  - {path: context/generated/module-map.json, sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d}
pack_sha: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
claims:
  - {id: C1, text: "The plan's component CO-1 is the PatientsPage Name cell and the `isNewPatient` helper.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md#item:CO-1"]}
  - {id: C2, text: "The plan's component CO-2 is the `badge-new style`.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md#item:CO-2"]}
  - {id: C3, text: "The plan's component CO-3 is the `Patient list tests for the New tag`.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md#item:CO-3"]}
  - {id: C4, text: "`todayIn` returns the YYYY-MM-DD date of an instant in a given time zone; the new helper uses it for both today and the registration day.", cites: ["sample-system:web/src/lib/format.ts#L32"]}
  - {id: C5, text: "`addDaysTo` gives the window start, today minus 6 days, as a YYYY-MM-DD string.", cites: ["sample-system:web/src/lib/format.ts#L94"]}
  - {id: C6, text: "The Dashboard window starts at `addDays(today, -6)`, which the list now matches.", cites: ["sample-system:api/src/services/dashboardService.ts#L111"]}
  - {id: C7, text: "PatientsPage already reads the hospital zone with `useSettings`, and the tag reuses that zone.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L40"]}
  - {id: C8, text: "An invalid or missing zone falls back to `Asia/Kolkata`, the same way `startsAt` does.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L13-L19"]}
  - {id: C9, text: "The name stays the existing `cell-link` link; the tag is rendered after it, outside the link.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L101-L105"]}
  - {id: C10, text: "The tag's value comes from `registeredAt`, which each list item already carries.", cites: ["sample-system:web/src/api/types.ts#L88"]}
  - {id: C11, text: "The screen-reader text uses the existing `sr-only` class.", cites: ["sample-system:web/src/styles.css#L98"]}
  - {id: C12, text: "The tag colour is the accent tint `#E7F1F2` with text #0B4F56.", cites: ["sample-system:web/src/styles.css#L314"]}
  - {id: C13, text: "The status badges in effect use other backgrounds, for example Active `#E1F3E7`.", cites: ["sample-system:web/src/styles.css#L518"]}
  - {id: C14, text: "The dot is hidden the way `badge-warning::before` already hides it.", cites: ["sample-system:web/src/styles.css#L223"]}
  - {id: C15, text: "The 8px gap after the name follows the existing `margin-left: 8px` of the warning badge.", cites: ["sample-system:web/src/styles.css#L222"]}
  - {id: C16, text: "The tag colour follows the answer `Teal accent`.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-01"]}
  - {id: C17, text: "The tag shows no leading dot, per the answer `No dot`.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-02"]}
  - {id: C18, text: "Today is read from the `Browser clock, hospital zone` choice.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: C19, text: "Existing patient list tests register their patients at `2026-10-01T04:30:00Z`, long before the window, so they never see the tag.", cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]}
  - {id: C20, text: "Each new test name starts with its requirement id, as the test strategy asks: every requirement has a test whose name `starts with its ID`.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C21, text: "The web module is rooted at `web/package.json`.", cites: ["context/generated/module-map.json#module:sample-system:web"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: [AS-1, AS-2]
unknown: []
questions: []
code:
  - repo: sample-system
    base_sha: 032acadf92615bdfa995288be37bd8d21414babd
    head_sha: e45e4299264741a9a33ab99ab371de3cb83514bc
    diff_sha256: 800fb9b67372acea74e19d022e3f252922399c926380b28a64705658cd8aaa96
    files: [web/src/__tests__/PatientsPage.test.tsx, web/src/pages/PatientsPage.tsx, web/src/styles.css]
summary: "The patient list shows a teal New tag, with no dot, after the name of each patient whose Asia/Kolkata registration day is today or one of the 6 days before. Today comes from the browser clock in the hospital zone. The change touches only PatientsPage.tsx, styles.css and the patient list test."
---
# Change: HMS-50

## Summary
- CO-1 (C1): web/src/pages/PatientsPage.tsx gains two helpers, `hospitalDay` and `isNewPatient`. `hospitalDay` turns an instant into a hospital-local YYYY-MM-DD day with `todayIn` (C4). It uses the settings zone from `useSettings` (C7) and falls back to Asia/Kolkata when that zone is missing or invalid, as `startsAt` already does (C8). `isNewPatient` marks a patient as new when the registration day is between `addDaysTo(today, -6)` (C5) and today. That is the Dashboard tile's window (C6). `now` is read from the browser clock once per render, per A-03 (C18). The Name cell keeps its single `cell-link` link (C9). When the patient is new, `<span class="badge badge-new"><span aria-hidden="true">New</span><span class="sr-only">New patient</span></span>` follows the link, outside it (C11). Only the `registeredAt` already in the response is used (C10), so there is no new request and no API or database change.
- CO-2 (C2): web/src/styles.css gains `.badge-new`, using the accent tint #E7F1F2 / #0B4F56 (C12, A-01 via C16), which differs from the in-effect status badges (C13), and `.badge-new::before { display: none; }` to hide the dot (C14, A-02 via C17). The rule sits after the in-effect status badge block, so the later `.badge` overrides apply to it as well.
- CO-3 (C3): new cases were added to web/src/__tests__/PatientsPage.test.tsx. They use a fixed fake Date and leave the existing cases' code untouched (C19).

## Changes
- web/src/pages/PatientsPage.tsx: CO-1. Adds the `hospitalDay` and `isNewPatient` helpers, reads `now` from the browser clock, and puts the New tag after the name link.
- web/src/styles.css: CO-2. Adds the `.badge-new` and `.badge-new::before` rules.
- web/src/__tests__/PatientsPage.test.tsx: CO-3. Adds `afterEach` and `waitFor` to the imports and a new describe block, "PatientsPage New tag (HMS-50)", with these tests (C20):
  - "HMS-50 REQ-1, REQ-3: a patient registered on the 7th hospital day back shows the New tag after the name" (AC-1)
  - "HMS-50 REQ-1, REQ-3: a patient registered today shows the New tag" (AC-5)
  - "HMS-50 REQ-5: a patient registered the day before the window shows no tag" (AC-2)
  - "HMS-50 REQ-4: registration just after hospital midnight counts by the hospital day, not the UTC day" (AC-3)
  - "HMS-50 REQ-4: today is the hospital's day on the browser clock, not the UTC day" (AC-4)
  - "HMS-50 REQ-6: an Inactive patient in the window shows the tag and keeps the Inactive badge" (AC-6)
  - "HMS-50 REQ-2: the name stays the only link and the tag sits outside it" (AC-7)
  - "HMS-50 REQ-8: the tag reads \"New patient\" to screen readers and shows \"New\"" (AC-8)
  - "HMS-50 REQ-7: the tag uses the badge style with the badge-new class" (AC-9, classes only, see AS-2)
  - "HMS-50 REQ-9, REQ-12, REQ-11: with a search, status filter and page the tag shows and the request is unchanged" (AC-10, AC-13)
  - "HMS-50 REQ-12: columns, cells and row order stay the same with tagged and untagged rows" (AC-11, AC-14)
  - "HMS-50 REQ-12: the count line still reads the total" (AC-12)
  - "HMS-50 REQ-12: paging is unchanged with a tagged row on the page" (AC-17)

## Known
- REQ-1, REQ-3, REQ-5: the tag shows when the hospital-local registration day is between today minus 6 days and today (C4, C5, C6).
- REQ-2: the name link is unchanged and the tag sits after it, outside it (C9).
- REQ-4: both days are computed in the settings zone (default Asia/Kolkata) from the browser clock (C7, C8, C18).
- REQ-6: the rule reads only `registeredAt`, never the status (C10).
- REQ-7: the tag uses `badge badge-new` with the teal tint and no dot (C12, C13, C14, C16, C17).
- REQ-8: the visible "New" is aria-hidden, and screen readers get "New patient" from the `sr-only` text (C11).
- REQ-9: the tag depends on the row only, so it shows on every page and with every filter.
- REQ-10: the diff touches only the three files the plan names (code[].files).
- REQ-11: no API, database or extra request; the tag uses the existing `registeredAt` (C10).
- REQ-12: the columns, count line, request parameters, row order and Pagination props are unchanged.
- REQ-13: the existing cases are unedited, and their patients fall outside any current window (C19).

## Assumed
- AS-1: the tag sits 8px after the name, following the warning badge's existing `margin-left: 8px` (C15). Trade-off: this is a fixed gap and does not depend on whitespace in the markup.
- AS-2: the AC-9 colours and the hidden dot come from the `.badge-new` rules in styles.css. The web test checks only the `badge` and `badge-new` classes and does not compute the colours.

## Unknown
None

## Open questions
None
