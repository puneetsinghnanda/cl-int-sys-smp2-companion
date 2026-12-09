---
schema: change-plan.v1
run_id: run_01M9DQ9YXRDQXETY3C7XTASSXX
step: plan
attempt: 1
skill: change-plan@1.1.0
inputs:
  - {path: artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md, sha256: dd2c7df2746dbaf080d9d5c584d221497e42e5b6e5960766b005b2610b9bf316}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list page is the `DoctorsPage` component in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The patient list count is a muted paragraph announced with `aria-live=\"polite\"`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C3, text: "The patient list count prints `'1 patient'` for a total of 1 and the total plus the plural noun otherwise.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C4, text: "The doctor list page already reads the response total and passes it to pagination as `total={list.data.total}`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]}
  - {id: C5, text: "The doctor list page loads its data through `doctorsWithToday`, which returns a page of doctor rows.", cites: ["sample-system:web/src/api/client.ts#L60"]}
  - {id: C6, text: "The API computes the doctor total with `count(*)` over the same filter clause as the page query, so it covers every matching doctor on all pages.", cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]}
  - {id: C7, text: "The doctor service returns `total` with the today counts as well as without them.", cites: ["sample-system:api/src/services/doctorService.ts#L59"]}
  - {id: C8, text: "The list endpoint `/api/doctors` already exists.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
  - {id: C9, text: "Changing a search or filter clears the page parameter with `next.delete('page')`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C10, text: "The doctor list refetches whenever the URL parameters change, keyed on `params.toString()`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C11, text: "Lists answer `{ items, page, page_size, total }`.", cites: ["context/conventions.md#lists"]}
  - {id: C12, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C13, text: "The doctor list page already has a test file with a `renderPage` helper.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C14, text: "An empty doctor result shows `No doctors match.` below the table.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total of matching doctors above the table, type: functional, status: known, statement: "Above the doctor table, the page shows the total number of doctors that match the current search and filters, across all pages, not only the current page.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L19-L20", "sample-system:api/src/repositories/doctorRepo.ts#L92"]}
  - {id: REQ-2, title: Singular text for one doctor, type: functional, status: known, statement: "When the total is 1, the text is \"1 doctor\".", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L21"]}
  - {id: REQ-3, title: Plural text otherwise, type: functional, status: known, statement: "When the total is not 1, including 0, the text is \"<total> doctors\", for example \"25 doctors\" or \"0 doctors\".", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L21-L22"]}
  - {id: REQ-4, title: Count follows search and filter changes, type: functional, status: known, statement: "When a search or filter changes the results, the count shows the new total.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L23", "sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: REQ-5, title: Same style as the patient list count, type: constraint, status: known, statement: "The count uses the same visual style as the patient list count, a paragraph with class muted placed between the filters and the table.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: REQ-6, title: Same screen-reader announcement as the patient list count, type: constraint, status: known, statement: "The count is announced to screen readers the same way as the patient list count, as a polite live region.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: REQ-7, title: Rest of the doctor list unchanged, type: constraint, status: known, statement: "The rest of the doctor list is unchanged: the same columns, rows, empty-result message and pagination.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L25", "sample-system:web/src/pages/DoctorsPage.tsx#L68-L74", "sample-system:web/src/pages/DoctorsPage.tsx#L91-L92"]}
  - {id: REQ-8, title: No API change, type: constraint, status: known, statement: "No API change is made; the page uses the total the doctor list endpoint already returns.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L25", "sample-system:api/src/services/doctorService.ts#L59"]}
  - {id: REQ-9, title: No database change, type: constraint, status: known, statement: "No database change is made.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L25"]}
unknowns: []
questions: []
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Doctor list, found: false, definition: "The /doctors page that lists doctors 20 per page by name, with search and department, specialization and status filters (PRD DOC-2)."}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: "Given 25 doctors match the current search and filters and the user is on page 2 (the 21st to the 25th doctor), when the list has loaded, then the text above the table reads \"25 doctors\", not the number of rows shown on that page.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L15", "artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L19-L22"]}
  - {id: AC-2, reqs: [REQ-2], text: "Given exactly one doctor matches the search \"D-0001\", when the list has loaded, then the text above the table reads \"1 doctor\" (not \"1 doctors\").", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L21"]}
  - {id: AC-3, reqs: [REQ-3], text: "Given no doctor matches the search, when the list has loaded, then the text above the table reads \"0 doctors\".", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L22"]}
  - {id: AC-4, reqs: [REQ-4], text: "Given the page shows \"25 doctors\" on page 2, when the user selects Status Inactive and the response total is 1, then the text changes to \"1 doctor\" without a page reload, and the page parameter is cleared as today.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L23", "sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: AC-5, reqs: [REQ-5], text: "Given the doctor list has loaded, when the page is rendered, then the count is a paragraph with class muted that sits after the filter form and before the table, as on the patient list.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-6, reqs: [REQ-6], text: "Given the doctor list has loaded, when a screen reader inspects the count, then the count element has aria-live polite, the same attribute as the patient list count.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-7, reqs: [REQ-7], text: "Given two doctors match (partition: with results), when the list has loaded, then the column headers are still Code, Name, Specialization, Department, Fee, Status and Today in that order, each row's Today count still links to that doctor's appointments, and pagination still receives the response total.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L68-L74", "sample-system:web/src/pages/DoctorsPage.tsx#L86", "sample-system:web/src/pages/DoctorsPage.tsx#L92"]}
  - {id: AC-8, reqs: [REQ-7], text: "Given no doctor matches (partition: empty result), when the list has loaded, then the message \"No doctors match.\" still appears below the table and pagination still renders.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91-L92"]}
  - {id: AC-9, reqs: [REQ-7], text: "Given the list request fails (partition: error), when the page renders, then the existing error banner is shown and no count is shown, because the count renders only when list data is present.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61-L63"]}
  - {id: AC-10, reqs: [REQ-8], text: "Given the change is applied, when the doctor list loads, then the page still requests /api/doctors with with_today=true through the existing client call, and the diff changes no file under api/.", cites: ["sample-system:web/src/api/client.ts#L60-L61", "artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L25"]}
  - {id: AC-11, reqs: [REQ-9], text: "Given the change is applied, when the diff is inspected, then it adds or changes no file under db/.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/ticket.md#L25"]}
components:
  - {id: CO-1, name: DoctorsPage count line, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9], trade_off: "Copy the patient list's inline paragraph instead of extracting a shared count component: matches the existing style exactly with a two-line change, at the cost of a small duplication.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: CO-2, name: DoctorsPage tests, module: "module:sample-system:web", change: changed, serves: [AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9], trade_off: "Extend the existing test file and its renderPage helper rather than add a new file, so the stubbed fetch is reused.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: CO-3, name: Doctor list API, module: "module:sample-system:api", change: existing, serves: [REQ-1, REQ-8, REQ-9, AC-1, AC-10, AC-11], trade_off: "Reuse the total the endpoint already returns; no new count endpoint or query.", cites: ["sample-system:api/src/services/doctorService.ts#L59", "sample-system:api/src/repositories/doctorRepo.ts#L92"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/doctors, change: existing, component: CO-3, serves: [REQ-1, REQ-8, AC-1, AC-10], trade_off: "Unchanged; the existing total field is read by the page.", fields: [{name: total, type: number, nullable: false, format: "non-negative integer count of doctors matching the filters across all pages", example: 25, status: known}], cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/conventions.md#lists"]}
answers: []
---
# Change plan: HMS-902

## Summary
HMS-902 asks for the total number of doctors that match the current search and filters to appear above the doctor table, worded "1 doctor" or "<total> doctors", styled and announced like the existing count on the patient list. The API already returns a filter-aware `total` for `GET /api/doctors` (C6, C7) and the page already reads it for pagination (C4), so the change is a single paragraph in `DoctorsPage` plus tests. The main risks are counting the rows on the current page instead of the response total, and getting the singular wrong for a total of 1. No API or database change is made.

## Requirements
- REQ-1 Total of matching doctors above the table (known): above the doctor table, the page shows the total number of doctors that match the current search and filters, across all pages.
- REQ-2 Singular text for one doctor (known): when the total is 1, the text is "1 doctor".
- REQ-3 Plural text otherwise (known): when the total is not 1, including 0, the text is "<total> doctors".
- REQ-4 Count follows search and filter changes (known): when a search or filter changes the results, the count shows the new total.
- REQ-5 Same style as the patient list count (known): a paragraph with class muted between the filters and the table.
- REQ-6 Same screen-reader announcement as the patient list count (known): a polite live region.
- REQ-7 Rest of the doctor list unchanged (known): same columns, rows, empty-result message and pagination.
- REQ-8 No API change (known): the page uses the total the endpoint already returns.
- REQ-9 No database change (known).

## Known
- REQ-1: ticket lines 19 to 20; the API total covers every matching doctor (C6).
- REQ-2: ticket line 21.
- REQ-3: ticket lines 21 to 22.
- REQ-4: ticket line 23; the page refetches when the URL parameters change (C10).
- REQ-5: ticket line 24; the patient list markup (C2).
- REQ-6: ticket line 24; the patient list live region (C2).
- REQ-7: ticket line 25; existing columns, empty message and pagination (C4, C14).
- REQ-8: ticket line 25; the total is already returned (C7).
- REQ-9: ticket line 25.

## Assumed
None.

## Unknown
None.

## Open questions
None. Every fact the plan needs was found in the context pack or the product code, and no product or contract decision was left open.

Answered in the IDE: none.

Glossary follow-ups:
- Doctor list: the /doctors page that lists doctors 20 per page by name, with search and department, specialization and status filters (PRD DOC-2).

## Out of scope
- A shared count component for the patient and doctor lists: not asked for; the ticket asks only for the same style and announcement (see CO-1 trade-off).
- Any change to the count on the patient list (LIVE-1): the ticket names it only as the reference.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given 25 doctors match the current search and filters and the user is on page 2 (the 21st to the 25th doctor), when the list has loaded, then the text above the table reads "25 doctors", not the number of rows shown on that page.
- AC-2 (REQ-2): Given exactly one doctor matches the search "D-0001", when the list has loaded, then the text above the table reads "1 doctor" (not "1 doctors").
- AC-3 (REQ-3): Given no doctor matches the search, when the list has loaded, then the text above the table reads "0 doctors".
- AC-4 (REQ-4): Given the page shows "25 doctors" on page 2, when the user selects Status Inactive and the response total is 1, then the text changes to "1 doctor" without a page reload, and the page parameter is cleared as today.
- AC-5 (REQ-5): Given the doctor list has loaded, when the page is rendered, then the count is a paragraph with class muted that sits after the filter form and before the table, as on the patient list.
- AC-6 (REQ-6): Given the doctor list has loaded, when a screen reader inspects the count, then the count element has aria-live polite, the same attribute as the patient list count.
- AC-7 (REQ-7): Given two doctors match (partition: with results), when the list has loaded, then the column headers are still Code, Name, Specialization, Department, Fee, Status and Today in that order, each row's Today count still links to that doctor's appointments, and pagination still receives the response total.
- AC-8 (REQ-7): Given no doctor matches (partition: empty result), when the list has loaded, then the message "No doctors match." still appears below the table and pagination still renders.
- AC-9 (REQ-7): Given the list request fails (partition: error), when the page renders, then the existing error banner is shown and no count is shown, because the count renders only when list data is present.
- AC-10 (REQ-8): Given the change is applied, when the doctor list loads, then the page still requests /api/doctors with with_today=true through the existing client call, and the diff changes no file under api/.
- AC-11 (REQ-9): Given the change is applied, when the diff is inspected, then it adds or changes no file under db/.

## Overview
`DoctorsPage` already gets a `Page<DoctorListRow>` with `total` from `doctorsWithToday` (C5) and passes that total to `Pagination` (C4). The API counts every doctor matching the same filter clause (C6), so the total is correct across pages and filters. The change adds, inside the `list.data` block and before the table, the same paragraph the patient list uses (C2, C3): class muted, aria-live polite, text "1 doctor" when the total is 1, otherwise the total followed by "doctors". The count updates on its own when a search or filter changes, because the list refetches on URL parameter changes (C10). Trade-off: the markup is copied rather than shared, which keeps the change to one file in the web module at the cost of a small duplication with the patient list. The regression partitions for REQ-7 are: with results (AC-7), empty result (AC-8) and load error (AC-9).

## Components
- CO-1 DoctorsPage count line (module:sample-system:web, changed): serves REQ-1 to REQ-7, AC-1 to AC-9.
- CO-2 DoctorsPage tests (module:sample-system:web, changed): serves AC-1 to AC-9.
- CO-3 Doctor list API (module:sample-system:api, existing): serves REQ-1, REQ-8, REQ-9, AC-1, AC-10, AC-11.

Endpoints:
- GET /api/doctors — existing (EP-1, CO-3; serves REQ-1, REQ-8, AC-1, AC-10). Fields read: `total` (number, not nullable, non-negative integer count of doctors matching the filters across all pages, example 25, known).
