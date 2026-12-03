---
schema: change.v1
run_id: run_01M8XA0Z7G5W23WAKX073R7X0Y
step: impl
attempt: 2
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/plan.md, sha256: 32bb7159e5e3c43bb3df46f4c3cfaf1bbe171b709f901e24369c63336edcbe02}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The changed component is the doctor list page `DoctorsPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The doctor list response already carries the match count, read as `total={list.data.total}`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91-L96"]}
  - {id: C3, text: "The count line copies the patient list paragraph `aria-live=\"polite\"` with class muted.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C4, text: "The patient list text rule `'1 patient'` versus total plus patients is mirrored for doctors.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C5, text: "The new line sits inside the doctor page's loaded-data block `list.data &&`, so a failed request shows no count.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L63"]}
  - {id: C6, text: "A failed request still shows only the `ErrorBanner`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]}
  - {id: C7, text: "The engineer chose an `Inline copy in DoctorsPage` over a shared component.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-01"]}
  - {id: C8, text: "The engineer chose `No count on error` for a failed doctor list request.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-02"]}
  - {id: C9, text: "Regression tests were added to `web/src/__tests__/DoctorsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C10, text: "The search box the REQ-4 test types into is labelled `Search by name or code`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L45"]}
  - {id: C11, text: "The empty message `No doctors match.` is kept unchanged.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91-L96"]}
  - {id: C12, text: "With the doc comment closer restored, the page again loads its rows with `doctorsWithToday` at the same line as at the base.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
questions: []
resolves:
  - {id: F-1, how: "Restored the doc comment closer on its own line above DoctorsPage, so the page diff is only the inserted count paragraph."}
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 4eea4ebfaf7529b466ec1ea3be479f8c12ab47c2
    diff_sha256: f6631e37bd3650f19e3a4157eec02d6bb0fce2388e0302b410c32ae729a3f543
    files: [web/src/__tests__/DoctorsPage.test.tsx, web/src/pages/DoctorsPage.tsx]
summary: "DoctorsPage now shows a muted, polite live-region count line above the table reading '1 doctor' or '<total> doctors' from the existing list total, only when the list loaded; the stray edit to the doc comment above the component is reverted; regression tests added. No API or database change."
---
# Change: HMS-41

## Summary
CO-1 (doctor list count line): `DoctorsPage` (C1) now renders, inside the existing loaded-data block and before the table (C5), a paragraph with class `muted` and `aria-live="polite"` copied from the patient list (C3, C7). It reads "1 doctor" when the total is 1 and "<total> doctors" otherwise (C4), using `list.data.total` that the existing response already carries (C2). Because the line lives inside the loaded-data block, a failed request shows only the error banner and no count (C6, C8). Search and filter changes already reload the list, so the count follows them (REQ-4). CO-2 (doctor list API) is unchanged: no file under api/ or db/ was touched (REQ-7, REQ-8).

Retry fix (F-1): attempt 1 had also folded the doc comment closer `*/` onto the HMS-6 comment line above the component, deleting one line and shifting `DoctorsPage` from line 15 to 14. Restored the doc comment closer on its own line above DoctorsPage, so the page diff is only the inserted count paragraph. The component and the lines above the insertion are back at their base line numbers (C12).

## Changes
- `web/src/pages/DoctorsPage.tsx`: CO-1, adds the four-line count paragraph (a comment line plus the three-line paragraph) before the table (REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-9); no other line in the file differs from the base, so columns, rows, empty message (C11), filters and pagination are unchanged (REQ-6).
- `web/src/__tests__/DoctorsPage.test.tsx` (C9): new describe block "DoctorsPage match count (HMS-41)", following the patient list's LIVE-1 tests. The shared imports and the DATA fixture at the top of the file were adjusted so the new tests can use them (this accounts for the remaining deleted lines in the diff); the bodies of the existing HMS-6 tests are unchanged.
  - `HMS-41 REQ-1, REQ-3, REQ-5: shows every match from total, not only the rows on this page` (AC-1, AC-6)
  - `HMS-41 REQ-2: one match reads "1 doctor"` (AC-2)
  - `HMS-41 REQ-3, REQ-6: no match shows "0 doctors" and keeps the empty message` (AC-3)
  - `HMS-41 REQ-4: the count follows a change of the search text` (AC-4, uses the search box from C10)
  - `HMS-41 REQ-9: a failed list request shows the error and no count line` (AC-7)

## Known
- REQ-1: count reads the full match total from the list response (C2).
- REQ-2: total 1 renders "1 doctor" (C4).
- REQ-3: any other total renders "<total> doctors" (C4).
- REQ-4: the count is derived from each reloaded response, so it follows search and filters.
- REQ-5: same class and live region as the patient list (C3).
- REQ-6: in DoctorsPage only the count paragraph was inserted; the doc comment edit from attempt 1 is reverted, so the rest of the page matches the base (C11, C12).
- REQ-7: no API file changed; the diff lists only web files.
- REQ-8: no database file changed.
- REQ-9: no count on a failed request, per A-02 (C5, C6, C8).

## Assumed
None.

## Unknown
None.

## Open questions
None.

## Resolves
- F-1: Restored the doc comment closer on its own line above DoctorsPage, so the page diff is only the inserted count paragraph.
