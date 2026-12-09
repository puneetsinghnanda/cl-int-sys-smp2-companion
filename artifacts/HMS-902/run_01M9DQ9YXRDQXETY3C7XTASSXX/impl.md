---
schema: change.v1
run_id: run_01M9DQ9YXRDQXETY3C7XTASSXX
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/plan.md, sha256: 6d97049ab88e66527dedbad1581d9f1bce385a07a602ed345ddddacb5c1feeaa}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: d5f2877dc310187f1f23398fc66b0dc355283d26
    diff_sha256: 11eb9123c4d1d09e8d5ba361aeb1bc256278cee2f85ab1a016562f9b9c366201
    files: [web/src/__tests__/DoctorsPage.test.tsx, web/src/pages/DoctorsPage.tsx]
claims:
  - {id: C1, text: "The doctor list page is the `DoctorsPage` component in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The plan's changed component CO-1 is the `DoctorsPage count line`.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/plan.md#item:CO-1"]}
  - {id: C3, text: "The patient list count is a muted paragraph with `aria-live=\"polite\"`; the doctor count copies this markup.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C4, text: "The patient list count prints `'1 patient'` for a total of 1 and the total plus the plural noun otherwise; the doctor count uses the same expression with doctor.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C5, text: "The doctor page already passes the response total to pagination as `total={list.data.total}`, so the count reads the same field.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L97"]}
  - {id: C6, text: "The doctor page loads its rows through `doctorsWithToday`, which is unchanged.", cites: ["sample-system:web/src/api/client.ts#L60"]}
  - {id: C7, text: "The doctor list refetches when the URL parameters change, keyed on `params.toString()`, so the count follows search and filter changes without new code.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C8, text: "A filter change clears the page parameter with `next.delete('page')`, unchanged.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C9, text: "The empty-result message `No doctors match` stays below the table, unchanged.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L95-L97"]}
  - {id: C10, text: "Lists answer `{ items, page, page_size, total }`, so the total is part of every list response.", cites: ["context/conventions.md#lists"]}
  - {id: C11, text: "The doctor page tests live in the existing file with the `renderPage` helper, which the new tests extend.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C12, text: "Neighbouring doctor page tests are named with the ticket and requirement ids, for example `HMS-6 REQ-1, REQ-11`.", cites: ["sample-system:web/src/__tests__/DoctorsPage.test.tsx#L43"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
questions: []
summary: "DoctorsPage now shows the response total of matching doctors above the table as '1 doctor' or '<total> doctors', in a muted polite live-region paragraph copied from the patient list (CO-1), with regression tests HMS-902 REQ-1 to REQ-8 in the existing DoctorsPage test file (CO-2). No API or database change (CO-3 reused)."
---
# Change: HMS-902

## Summary
CO-1 (DoctorsPage count line): inside the `list.data` block of `DoctorsPage` (C1, C2), before the table, a paragraph with class muted and aria-live polite now prints "1 doctor" when the response total is 1 and "<total> doctors" otherwise, the same markup and expression as the patient list count (C3, C4). It reads the same `total` field the page already passes to pagination (C5, C10), so it counts every match across pages. It follows search and filter changes because the list already refetches on URL parameter changes (C7), and the page parameter is still cleared on a filter change (C8). Because it sits inside the `list.data` block, a failed request shows only the existing error banner and no count.

CO-2 (DoctorsPage tests): new regression tests in the existing test file (C11), named with the ticket and requirement ids as the neighbouring tests are (C12).

CO-3 (doctor list API): reused unchanged; the client call `doctorsWithToday` is untouched (C6). No file under api/ or db/ changed.

## Changes
- sample-system:web/src/pages/DoctorsPage.tsx: CO-1, adds the count paragraph before the table and a one-line HMS-902 note in the page doc comment.
- sample-system:web/src/__tests__/DoctorsPage.test.tsx: CO-2, adds the describe block "DoctorsPage match count (HMS-902)" with these tests:
  - "HMS-902 REQ-1, REQ-3: on page 2 shows the total of every match, not the rows on this page" (AC-1)
  - "HMS-902 REQ-2: one match reads \"1 doctor\"" (AC-2)
  - "HMS-902 REQ-3, REQ-7: no match shows \"0 doctors\" and keeps the empty message and pagination" (AC-3, AC-8)
  - "HMS-902 REQ-4: the count follows a filter change and the page parameter is cleared" (AC-4)
  - "HMS-902 REQ-5, REQ-6: the count is a muted polite live region between the filters and the table" (AC-5, AC-6)
  - "HMS-902 REQ-7, REQ-8: columns, Today links and pagination are unchanged and the page still asks for today counts" (AC-7, AC-10)
  - "HMS-902 REQ-7: a failed list request shows the error and no count line" (AC-9)

## Known
- REQ-1: the count reads the response total, which covers every match (C5, C10).
- REQ-2: total 1 prints "1 doctor" (C4).
- REQ-3: any other total, including 0, prints "<total> doctors" (C4).
- REQ-4: the list refetches on URL parameter changes, so the count updates (C7, C8).
- REQ-5: paragraph with class muted between the filter form and the table (C3).
- REQ-6: aria-live polite, as on the patient list (C3).
- REQ-7: columns, rows, empty message and pagination untouched (C5, C9).
- REQ-8: no file under api/ changed; the client call is unchanged (C6).
- REQ-9: no file under db/ changed.

Defaults taken: the JSX comment and test names follow the patient list and the HMS-6 tests (C3, C12); trade-off: a small duplication of the patient count markup instead of a shared component, as the plan chose for CO-1.

## Assumed
None.

## Unknown
None. Local type-check and lint passed on the changed files.

## Open questions
None.
