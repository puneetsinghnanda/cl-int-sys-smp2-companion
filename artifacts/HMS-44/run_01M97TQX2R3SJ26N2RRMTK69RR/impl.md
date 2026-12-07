---
schema: change.v1
run_id: run_01M97TQX2R3SJ26N2RRMTK69RR
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/plan.md, sha256: 78ac5fa812b5faef60918ef25a88a6efceca912f0689e43625741042ffa7768b}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 6e021e21f3ab1483a693b5a20d17faf20ace0150
    diff_sha256: abb5b00846a145529b2654fe6fd3435fa5e7cd615c3d314ff4996e817fcd39dc
    files: [web/src/pages/DoctorsPage.tsx]
claims:
  - {id: C1, text: "The doctor list page is the component `DoctorsPage`, the only file changed.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "DoctorsPage loads rows with `doctorsWithToday` keyed on the URL search params, so the count re-renders after every search or filter change.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C3, text: "`doctorsWithToday` returns a Page of DoctorListRow from GET /api/doctors with no new query parameter.", cites: ["sample-system:web/src/api/client.ts#L61"]}
  - {id: C4, text: "The web Page type carries `total` next to items, page and page_size.", cites: ["sample-system:web/src/api/types.ts#L9"]}
  - {id: C5, text: "The patient list count markup copied is a paragraph with `aria-live=\"polite\"` and class muted.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C6, text: "The patient list wording `1 patient` versus the total followed by patients is mirrored as 1 doctor versus the total followed by doctors.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C7, text: "The count is written `Inline in DoctorsPage`, not as a shared component.", cites: ["runs/run_01M97TQX2R3SJ26N2RRMTK69RR/ide-answers.md#a-01"]}
  - {id: C8, text: "The empty message `No doctors match.` is kept unchanged below the table.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91", "sample-system:web/src/pages/DoctorsPage.tsx#L96"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown: []
questions: []
summary: "DoctorsPage now shows a muted, aria-live polite paragraph above the doctor table reading '1 doctor' or '<total> doctors' from the list response total; web-only, no API or database change."
---
# Change: HMS-44

## Summary
CO-1 (DoctorsPage result count) is implemented in `DoctorsPage` (C1). Inside the block that renders once list data has arrived, a paragraph is added between the filter form and the table: `<p className="muted" aria-live="polite">` showing "1 doctor" when `list.data.total === 1`, otherwise "<total> doctors". This copies the patient list markup and wording (C5, C6), inline as decided in A-01 (C7). The total comes from the existing `GET /api/doctors` response via `doctorsWithToday`, which already carries `total` (C3, C4), so CO-2 and EP-1 are unchanged and no API or database file is touched (REQ-7, REQ-8). The list is re-fetched whenever the search params change, so the count follows searches and filters (C2, REQ-4). Table, rows, empty message (C8), filters and pagination are unchanged (REQ-6). A one-line HMS-44 note is added to the component's doc comment.

## Changes
- sample-system:web/src/pages/DoctorsPage.tsx: CO-1, adds the result count paragraph above the table and an HMS-44 line in the doc comment.
- Tests: none. The plan names no regression test; broad tests are the unit-test step's job.

## Known
- REQ-1: the count reads `list.data.total`, the filtered total across all pages (C3, C4).
- REQ-2: total 1 renders "1 doctor" (C6).
- REQ-3: any other total renders "<total> doctors" (C6).
- REQ-4: the list re-fetches on search param change, so the count updates (C2).
- REQ-5: muted paragraph with aria-live polite, inline in DoctorsPage per A-01 (C5, C7).
- REQ-6: no other markup in DoctorsPage changed (C8).
- REQ-7: no file under api/ changed; the page calls the same endpoint with the same parameters (C3).
- REQ-8: no file under db/ changed.

## Assumed
None.

## Unknown
None.

## Open questions
None.
