---
schema: change.v1
run_id: run_01M8RGZEH0YN59RJT00G8BZC9Z
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/design.md
    sha256: f18be653faf1f933e29c97edc813ab04819cae433a327152312f5714debbfbba
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/split.md
    sha256: 1f38d402c4412bf033b45a421061313542e5bf7db7d2e48c4bb9a003f1fa41c7
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 9e3ebff44d3f6dd31bfd85b41107cbb94ef302fc
    diff_sha256: cb11de4e62be8fc5f42ba852579b1bde986e6b59fc04deb90580ad1336e86a62
    files: [web/src/pages/DoctorsPage.tsx]
claims:
  - id: C1
    text: "The design marks the doctor list component `DoctorsPage` as changed."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/design.md#item:CO-1"]
  - id: C2
    text: "The count element copies the patient list element, announced with `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C3
    text: "The count is inserted directly before the doctor `<table>` inside the loaded-data fragment."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/design.md#claim:C7"]
  - id: C4
    text: "The wording follows the patient list pattern `'1 patient'` for one and the total plus the plural otherwise, here with doctor."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/design.md#claim:C10"]
  - id: C5
    text: "The endpoint `/api/doctors` stays existing; no API change."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/design.md#item:EP-1"]
  - id: C6
    text: "Lists answer with a `total` over all pages, which the count reads."
    cites: ["context/conventions.md#lists"]
  - id: C7
    text: "The user confirmed the count shows only once the list has loaded: `Yes, confirm`."
    cites: ["runs/run_01M8RGZEH0YN59RJT00G8BZC9Z/ide-answers.md#a-01"]
  - id: C8
    text: "The doctor list page lives in the `web` module."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [CO-1, S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
summary: "DoctorsPage now shows the number of doctors matching the current search and filters above the table (1 doctor / N doctors), using the list response total, with the same muted style and polite live region as the patient list count. One file changed; no API, database or test changes."
---
# Change: HMS-41

## Summary
CO-1 `DoctorsPage` (C1, C8) now renders `<p className="muted" aria-live="polite">` with `1 doctor` when `list.data.total === 1` and otherwise `` `${list.data.total} doctors` ``, placed inside the existing `list.data` fragment immediately before the doctor `<table>` (C2, C3, C4). The value is the `total` the list response already carries over all pages (C6), so S-1 AC1 to AC3 hold; being inside the loaded-data fragment, the count is absent during the first load and after a failed load (S-1 AC4, AC5; C7). Search and filter changes already refetch and re-render with the new total (S-2). Class and live-region value match the patient list (S-3). Nothing else on the page, in the API or in the database changed (S-4; C5). A one-line comment names HMS-41, following the `LIVE-1` comment style on the patient list.

## Changes
- `web/src/pages/DoctorsPage.tsx`: adds the count paragraph and its comment (5 lines) before the table. Serves CO-1.
- Tests: none. The design asks for no regression test; unit tests are the unit-test step's job.

## Known
- CO-1: changed exactly as the design says (C1, C2, C3, C4).
- S-1: count over all pages, singular and plural wording, absent while loading or on error (C6, C7).
- S-2: the page refetches on every search or filter change, so the count shows the new total (design CO-3, no new code).
- S-3: same `muted` class and polite live region as the patient count (C2).
- S-4: only the paragraph is added; the endpoint and database are untouched (C5).

## Assumed
None.

## Unknown
None.

## Open questions
None.
