---
schema: change.v1
run_id: run_01M97YNGKR3ZGAV5SWBHY3KM2S
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - path: artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md
    sha256: 809bfe491b857a0b04c36200e552dbc5214c1c9329c03ce64d31940d2a65d345
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 4ef560476e90a1745a5d604a530302626a26bc03
    diff_sha256: 21d756ba367b1c8b8f4bbbac817c823d51f78bb1e6f03f59917702df0d75abaa
    files: ["web/src/pages/DoctorsPage.tsx"]
claims:
  - id: C1
    text: "The changed component is the doctor list page `DoctorsPage`, declared in web/src/pages/DoctorsPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C2
    text: "The plan puts the count inline in `DoctorsPage`, mirroring the patient list."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-1"]
  - id: C3
    text: "The patient list count, copied for the doctor list, reads the list response `total`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C4
    text: "The copied count paragraph carries `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C5
    text: "The copied count paragraph uses `className=\"muted\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C6
    text: "The patient list writes the singular form for a total of one, `'1 patient'`; the doctor list writes '1 doctor' the same way."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C7
    text: "Every list response carries `total`, so no API change is needed."
    cites: ["context/conventions.md#lists"]
  - id: C8
    text: "The doctor list API is left `existing` in the plan."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-2"]
  - id: C9
    text: "The database is left `existing` in the plan; no migration is added."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-3"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
assumed: []
unknown: []
questions: []
summary: "Adds a count paragraph above the doctor table in DoctorsPage (CO-1), copied from the patient list: class muted, aria-live polite, text '1 doctor' for a total of 1 and '<total> doctors' otherwise, from the list response total. No API, database or other file changes."
---
# Change: HMS-45

## Summary
CO-1 (`DoctorsPage`, C1): one paragraph is added inside the loaded-results block, just above the doctor table. It copies the patient list count (C2-C6): class `muted`, `aria-live="polite"`, and the text "1 doctor" when `list.data.total` is 1, otherwise "<total> doctors". `total` is the existing list response field (C7), so the count covers every matching doctor on all pages (REQ-1, REQ-2, REQ-3, REQ-4). The page already reloads the list whenever the search, a filter or the page changes, so the count follows the results with no extra code (REQ-5). One line was added to the page's doc comment naming HMS-45. Columns, filters, the empty-list message and pagination are untouched (REQ-8). CO-2 (the API) and CO-3 (the database) stay as they are (C8, C9; REQ-9, REQ-10).
Trade-off: the three count lines are duplicated from the patient list instead of extracted into a shared component, as the plan chose, so the patient list is not touched.

## Changes
- web/src/pages/DoctorsPage.tsx: count paragraph above the table and a doc-comment line (CO-1). No tests were added: the plan names no regression test, and broad unit tests belong to the unit-test step.

## Known
- REQ-1: the count paragraph sits above the doctor table (CO-1).
- REQ-2: the count reads `list.data.total`, not the number of rows on the page.
- REQ-3: a total of 1 renders "1 doctor".
- REQ-4: any other total renders "<total> doctors", including "0 doctors".
- REQ-5: the count is computed from the current response, which reloads on every search or filter change.
- REQ-6: class `muted`, as on the patient list.
- REQ-7: `aria-live="polite"`, as on the patient list.
- REQ-8: no other part of the doctor list changed; the diff adds only the paragraph and a comment line.
- REQ-9: no file under api/ changed.
- REQ-10: no file under db/ changed and no migration was added.

## Assumed
None.

## Unknown
None.

## Open questions
None.
