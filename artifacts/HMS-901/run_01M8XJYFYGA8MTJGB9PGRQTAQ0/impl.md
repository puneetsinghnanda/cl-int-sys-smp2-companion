---
schema: change.v1
run_id: run_01M8XJYFYGA8MTJGB9PGRQTAQ0
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/plan.md, sha256: 35727ed099e329c919fed709c60ebe3132c1248b1dbead95daa315dd0687ddda}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list page is the `web/src/pages/DoctorsPage.tsx` component DoctorsPage, the only product file changed for CO-1.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The approved plan's changed component is the `Doctor list count line` (CO-1).", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/plan.md#item:CO-1"]}
  - {id: C3, text: "The patient list count is a paragraph with `aria-live=\"polite\"` and class muted; the new doctor count copies this markup.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C4, text: "The patient list text is `'1 patient'` for a total of 1, otherwise the total followed by patients; the doctor count uses the same rule with doctor and doctors.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C5, text: "The doctor page already reads the all-pages total as `list.data.total`, which the count now shows.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L96"]}
  - {id: C6, text: "The repository total is computed with `count(*)` over the same filters as the page query, so the count covers all pages.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/plan.md#claim:C4"]}
  - {id: C7, text: "A search or filter change drops the page with `next.delete('page')` and reloads the list, so the count follows the new total without extra code.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C8, text: "The count is placed directly before the existing `<table>` inside the loaded-data block.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L69"]}
  - {id: C9, text: "The empty-list message `No doctors match.` is kept unchanged below the table.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L95"]}
  - {id: C10, text: "The regression tests were added to the existing `web/src/__tests__/DoctorsPage.test.tsx`, whose renderPage helper now takes an optional page of data.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
assumed: []
unknown: []
questions: []
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: a6be3d2004ff857c068f7b79e4acd74f1d039d54
    diff_sha256: 7635bdc55c6e5ca196dade2c4db875849b922eb9293d4ba5ff4dd7c6d1b0f9a5
    files: [web/src/__tests__/DoctorsPage.test.tsx, web/src/pages/DoctorsPage.tsx]
summary: "DoctorsPage now shows '1 doctor' or '<total> doctors' from the list response total in a muted aria-live polite paragraph above the table, mirroring the patient list; no API or database change; three regression tests added."
---
# Change: HMS-901

## Summary
CO-1 (Doctor list count line, C2): `DoctorsPage` (C1) now renders, inside the loaded-data block and
just before the doctor table (C8), a paragraph with class `muted` and `aria-live="polite"` that reads
"1 doctor" when the total is 1 and "<total> doctors" otherwise. The markup and wording rule are
copied from the patient list count (C3, C4). The number is `list.data.total` (C5), which the API
counts over the same filters on all pages (C6), so the count is right on every page, and it
follows search and filter changes because the list reloads when the URL parameters change (C7).
CO-2 / EP-1 (GET /api/doctors) is reused unchanged: no file under api/ or db/ was touched.

## Changes
- `web/src/pages/DoctorsPage.tsx` (CO-1): added the four-line count paragraph above the `<table>`; nothing else in the page changed.
- `web/src/__tests__/DoctorsPage.test.tsx` (CO-1, regression tests): `renderPage` takes an optional data page (default unchanged); new tests:
  - "HMS-901 REQ-1, REQ-4: shows the total of all pages above the table, muted and announced politely" (total 25 with 2 rows on the page).
  - "HMS-901 REQ-2: says 1 doctor for a total of 1".
  - "HMS-901 REQ-2, REQ-5: says 0 doctors and keeps the empty message when nothing matches" (C9).

## Known
- REQ-1: count reads the response total, counted over all pages (C5, C6).
- REQ-2: singular "1 doctor", otherwise "<total> doctors" (C4).
- REQ-3: the list reloads on any search or filter change and the count re-renders from the new total (C7).
- REQ-4: same paragraph, class and aria-live as the patient list (C3).
- REQ-5: only the count was added; columns, filters, links, empty message and pagination unchanged (C8, C9).
- REQ-6: the diff touches only web files; the API contract is reused (C5).

## Assumed
None.

## Unknown
None.

## Open questions
None.

Trade-off kept from the plan: the three-line markup is copied inline rather than shared with the
patient page, so the patient page stays untouched.
