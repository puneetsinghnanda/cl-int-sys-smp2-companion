---
schema: change-plan.v1
run_id: run_01M8XJYFYGA8MTJGB9PGRQTAQ0
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md, sha256: 6cc84f0de67eb9c450ea478d226f43c42d2863e85725b4fa0ec28d0780c43c79}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list page is the `web/src/pages/DoctorsPage.tsx` component DoctorsPage.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The doctor list page loads its rows with `api.doctorsWithToday`, which calls GET /api/doctors with the current filters.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C3, text: "The doctor list response already carries the total, which the page passes to Pagination as `list.data.total`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]}
  - {id: C4, text: "The doctor repository computes the total with `count(*)` over the same WHERE clause as the page query, so it counts every matching doctor on all pages.", cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]}
  - {id: C5, text: "Lists answer items, page, page_size and total, `20 per page`.", cites: ["context/conventions.md#lists"]}
  - {id: C6, text: "The patient list count is a paragraph with `aria-live=\"polite\"` and class muted, shown above the table.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C7, text: "The patient list count text is `'1 patient'` for a total of 1, otherwise the total followed by patients.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C8, text: "The patient list count implements `LIVE-1` from the total of the list response.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L53"]}
  - {id: C9, text: "The doctor list shows `No doctors match.` when the page has no rows.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: C10, text: "Changing a search or filter on the doctor list drops the page parameter with `next.delete('page')`, so the list returns to page 1.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C11, text: "GET /api/doctors already exists in `api/src/routes/doctors.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
  - {id: C12, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C13, text: "Doctor list page tests exist in `web/src/__tests__/DoctorsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C14, text: "The doctor table starts with a `<table>` element right after the filters and the loading and error states.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L65"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total above the doctor table, type: functional, status: known, statement: "Above the doctor table, the page shows the total number of doctors that match the current search and filters, on `all pages`, not only the current one.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L19-L20"]}
  - {id: REQ-2, title: Singular and plural text, type: functional, status: known, statement: "The text is `1 doctor` when the total is 1, otherwise the total followed by doctors (for example 25 doctors, 0 doctors).", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L21-L22"]}
  - {id: REQ-3, title: Count follows search and filters, type: functional, status: known, statement: "When a search or filter changes the results, the count shows the `new total`.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L23"]}
  - {id: REQ-4, title: Same style and announcement as the patient list, type: constraint, status: known, statement: "The count uses the same style and `screen-reader` announcement as the count on the patient list.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L24"]}
  - {id: REQ-5, title: Rest of the doctor list unchanged, type: constraint, status: known, statement: "The rest of the doctor list is `unchanged`.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L25"]}
  - {id: REQ-6, title: No API or database change, type: constraint, status: known, statement: "No `API or database change` is made.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L25"]}
unknowns: []
questions: []
glossary:
  - {term: front-desk staff, found: true}
  - {term: Inactive, found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-2], text: "Given 25 doctors match no search or filter and the list shows 20 doctors per page, when staff open the doctor list on page 1, then the text 25 doctors appears above the doctor table while the table shows the 1st to 20th doctor.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L19-L22", "artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L15"]}
  - {id: AC-2, reqs: [REQ-1], text: "Given 25 doctors match and the list shows 20 doctors per page, when staff go to page 2, then the count still reads 25 doctors while the table shows only the 21st to 25th doctor.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L19-L20", "artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L15"]}
  - {id: AC-3, reqs: [REQ-2], text: "Given exactly 1 doctor matches the search, when the list loads, then the count reads 1 doctor (not 1 doctors).", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L21-L22"]}
  - {id: AC-4, reqs: [REQ-2, REQ-5], text: "Given no doctor matches the search, when the list loads, then the count reads 0 doctors and the existing message No doctors match. is still shown below the table.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L21-L22", "sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: AC-5, reqs: [REQ-3], text: "Given the list shows 25 doctors with no filter, when staff choose a department that 1 doctor belongs to and the list reloads, then the count changes to 1 doctor.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L23"]}
  - {id: AC-6, reqs: [REQ-3, REQ-1], text: "Given staff are on page 2 of 25 matching doctors, when they type a search that no doctor matches, then the list returns to page 1 and the count changes to 0 doctors.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L23", "sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: AC-7, reqs: [REQ-4], text: "Given the doctor list has loaded, when the page is inspected, then the count is a paragraph with class muted and aria-live polite placed above the table, exactly as on the patient list.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-8, reqs: [REQ-5], text: "Given 25 doctors match, when the list loads, then the filters, the columns Code, Name, Specialization, Department, Fee, Status and Today, the row links and the pagination are as before and the existing doctor list page tests still pass.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L25", "sample-system:web/src/pages/DoctorsPage.tsx#L65"]}
  - {id: AC-9, reqs: [REQ-6], text: "Given the change is complete, when its diff is reviewed, then no file under api/ or db/ changes and no migration is added, and GET /api/doctors answers with the same fields as before.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/ticket.md#L25", "context/generated/api-inventory.json#http:GET:/api/doctors"]}
components:
  - {id: CO-1, name: Doctor list count line, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8], trade_off: "Inline markup copied from the patient list instead of a shared component: no change to the patient page, at the cost of two copies of a three-line pattern.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: CO-2, name: Doctor list API (unchanged), module: "module:sample-system:api", change: existing, serves: [REQ-1, REQ-6, AC-9], trade_off: "Reuse the total the list response already returns; no new count endpoint or query.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "sample-system:api/src/repositories/doctorRepo.ts#L92"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/doctors, change: existing, component: CO-2, serves: [REQ-1, REQ-6, AC-9], trade_off: "Existing total field is enough; changing the contract is out of scope per the ticket.", fields: [], cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
answers: []
---
# Change plan: HMS-901

## Summary
Front-desk staff want the doctor list to show, above the table, how many doctors match the
current search and filters across all pages, worded "1 doctor" or "<total> doctors". It must look
and announce like the existing patient list count (LIVE-1), and no API or database change is
allowed. The list response already carries `total` counted over the same filters (C3, C4), so this
is a web-only change in `DoctorsPage`. The main risks are counting only the current page's rows
instead of `total`, getting the singular wrong, and touching the rest of the table.

## Requirements
- REQ-1 Total above the doctor table (known): above the table, show the total number of doctors matching the current search and filters on all pages.
- REQ-2 Singular and plural text (known): "1 doctor" when the total is 1, otherwise "<total> doctors".
- REQ-3 Count follows search and filters (known): when a search or filter changes the results, the count shows the new total.
- REQ-4 Same style and announcement as the patient list (known): same style and screen-reader announcement as the patient list count.
- REQ-5 Rest of the doctor list unchanged (known): the rest of the doctor list is unchanged.
- REQ-6 No API or database change (known): no API or database change is made.

## Known
- REQ-1: ticket acceptance criterion 1 (L19-L20).
- REQ-2: ticket acceptance criterion 2 (L21-L22).
- REQ-3: ticket acceptance criterion 3 (L23).
- REQ-4: ticket acceptance criterion 4 (L24); the patient list markup it refers to is C6, C7.
- REQ-5: ticket acceptance criterion 5 (L25).
- REQ-6: ticket acceptance criterion 5 (L25); feasible because GET /api/doctors already returns `total` (C3, C4).

## Assumed
None.

## Unknown
None.

## Open questions
None. No question or assumption was left: every fact was looked up in the context pack and the
product code at the pinned SHA (C1 to C14), and no contract choice is open.

Answered in the IDE: none.

## Out of scope
- A shared count component used by both lists: not asked, and changing the patient page goes beyond this ticket.
- Any change to GET /api/doctors or the doctor table's columns, filters or pagination (REQ-5, REQ-6).

## Acceptance criteria
- AC-1 (REQ-1, REQ-2): Given 25 doctors match no search or filter and the list shows 20 doctors per page, when staff open the doctor list on page 1, then the text 25 doctors appears above the doctor table while the table shows the 1st to 20th doctor.
- AC-2 (REQ-1): Given 25 doctors match and the list shows 20 doctors per page, when staff go to page 2, then the count still reads 25 doctors while the table shows only the 21st to 25th doctor.
- AC-3 (REQ-2): Given exactly 1 doctor matches the search, when the list loads, then the count reads 1 doctor (not 1 doctors).
- AC-4 (REQ-2, REQ-5): Given no doctor matches the search, when the list loads, then the count reads 0 doctors and the existing message No doctors match. is still shown below the table.
- AC-5 (REQ-3): Given the list shows 25 doctors with no filter, when staff choose a department that 1 doctor belongs to and the list reloads, then the count changes to 1 doctor.
- AC-6 (REQ-3, REQ-1): Given staff are on page 2 of 25 matching doctors, when they type a search that no doctor matches, then the list returns to page 1 and the count changes to 0 doctors.
- AC-7 (REQ-4): Given the doctor list has loaded, when the page is inspected, then the count is a paragraph with class muted and aria-live polite placed above the table, exactly as on the patient list.
- AC-8 (REQ-5): Given 25 doctors match, when the list loads, then the filters, the columns Code, Name, Specialization, Department, Fee, Status and Today, the row links and the pagination are as before and the existing doctor list page tests still pass.
- AC-9 (REQ-6): Given the change is complete, when its diff is reviewed, then no file under api/ or db/ changes and no migration is added, and GET /api/doctors answers with the same fields as before.

## Overview
`DoctorsPage` (C1) already loads its rows through `api.doctorsWithToday` (C2), and the response's
`total` is counted with `count(*)` over the same filters as the page (C4) and already passed to
Pagination (C3). The change adds one line inside the `list.data` block, just before the `<table>`
(C14): `<p className="muted" aria-live="polite">` with `total === 1 ? '1 doctor' : `${total} doctors``,
mirroring the patient list (C6, C7, C8). Because the count reads `total`, not the number of rows on
the page, it is right on every page (AC-2), and it follows search and filter changes because the
list reloads when the URL parameters change (C10). Trade-off: copying the three-line patient pattern
inline avoids touching the patient page, at the cost of two copies; a shared component can come
later. Tests go in the existing `web/src/__tests__/DoctorsPage.test.tsx` (C13).

## Components
- CO-1 Doctor list count line — changed (module:sample-system:web, `web/src/pages/DoctorsPage.tsx`); serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8.
- CO-2 Doctor list API (unchanged) — existing (module:sample-system:api); serves REQ-1, REQ-6, AC-9.

Endpoints:
- EP-1 GET /api/doctors — existing (component CO-2; serves REQ-1, REQ-6, AC-9). Fields: none new or changed; the page reads the existing `total`.
