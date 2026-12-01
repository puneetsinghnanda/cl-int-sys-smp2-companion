---
schema: change.v1
run_id: run_01M8R0QNQ0TMH3N3DNMBTVVQVK
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/design.md
    sha256: daa94bb1862b9b096013d14b81eae85ca3f00348bfa890aa1e26a99754ead879
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/split.md
    sha256: 2921962ec485c095dcaf9637c74b097efac78076513435e86ef69a7363b5ada5
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The changed page is declared in `web/src/pages/DoctorsPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C2
    text: "The patient count, which the new line copies, uses `className=\"muted\" aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C3
    text: "The patient count text is chosen by `list.data.total === 1`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C4
    text: "The block that holds the new line renders only when `list.data` is set."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L63"]
  - id: C5
    text: "The doctor total is counted over all matching doctors: `SELECT count(*) AS n FROM doctor d`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]
  - id: C6
    text: "A new load keeps the previous data: the state is spread with `loading: true`."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L15"]
  - id: C7
    text: "A failed load clears the data with `data: undefined`."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L19"]
  - id: C8
    text: "Lists answer with a `total` beside the items of one page."
    cites: ["context/conventions.md#lists"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [CO-1]
assumed: []
unknown: []
questions: []
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 9e3ebff44d3f6dd31bfd85b41107cbb94ef302fc
    diff_sha256: cb11de4e62be8fc5f42ba852579b1bde986e6b59fc04deb90580ad1336e86a62
    files: ["web/src/pages/DoctorsPage.tsx"]
summary: "The doctor list page shows the number of matching doctors above its table, read from the list response total, with the style and announcement of the patient list count."
---
# Change: HMS-41

## Summary
The doctor list page shows the number of matching doctors above its table, read from the list
response total, with the style and announcement of the patient list count. This is design component
CO-1. The text is "1 doctor" when the total is 1, otherwise the total followed by " doctors". The line
sits inside the block that renders only when the list data is set, so no count shows before the first
data or after a failure, and the previous count stays while new results load. No API or database file
changes.

## Changes
- `web/src/pages/DoctorsPage.tsx` (CO-1): added the count paragraph and its comment directly above the
  table; nothing else on the page changed.

No test was added or changed: the design asks for no regression test and marks no tested behaviour
changed; the unit-test step covers the new line.

## Known
- CO-1: the count line is added as the design states, on the page the module map names.

## Assumed
None

## Unknown
None

## Open questions
None
