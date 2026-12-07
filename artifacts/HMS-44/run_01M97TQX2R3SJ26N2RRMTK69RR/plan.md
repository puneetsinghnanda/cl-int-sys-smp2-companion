---
schema: change-plan.v1
run_id: run_01M97TQX2R3SJ26N2RRMTK69RR
step: plan
attempt: 2
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md, sha256: 42a9b663985fb15ebe6723ec17922a7acbd2bc1b591d3398b4305667beacff5c}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list endpoint GET /api/doctors already exists and is served by `api/src/routes/doctors.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
  - {id: C2, text: "The web list response type Page carries a `total` field next to items, page and page_size.", cites: ["sample-system:web/src/api/types.ts#L9"]}
  - {id: C3, text: "The doctor repository computes the total with `count(*)` over the same filter clause as the page query, so it counts every matching doctor, not only the current page.", cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]}
  - {id: C4, text: "With with_today=true the doctor service still returns `total` in the list response.", cites: ["sample-system:api/src/services/doctorService.ts#L59"]}
  - {id: C5, text: "The doctor list page is the component `DoctorsPage` in web/src/pages/DoctorsPage.tsx.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C6, text: "DoctorsPage loads its rows with `doctorsWithToday` and re-fetches when the URL search params change.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C7, text: "The patient list count is a paragraph with class muted and `aria-live=\"polite\"`, rendered above the table.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C8, text: "The patient list count text is `1 patient` when the total is 1, otherwise the total followed by patients.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C9, text: "Lists answer items, page, page_size and `total`, 20 per page.", cites: ["context/conventions.md#lists"]}
  - {id: C10, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C11, text: "The count markup is written `Inline in DoctorsPage`, not as a shared component.", cites: ["runs/run_01M97TQX2R3SJ26N2RRMTK69RR/ide-answers.md#a-01"]}
  - {id: C12, text: "DoctorsPage shows `No doctors match.` when the page has no rows.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total above the doctor table, type: functional, status: known, statement: "Above the doctor table, the page shows the `total number of doctors` that match the current search and filters, across all pages, not only the current one.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L20-L21"]}
  - {id: REQ-2, title: Singular text, type: functional, status: known, statement: "When the total is 1, the text is `1 doctor`.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L22"]}
  - {id: REQ-3, title: Plural text, type: functional, status: known, statement: "When the total is not 1, the text is the total followed by `doctors` (for example 25 doctors, 0 doctors).", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L22-L23"]}
  - {id: REQ-4, title: Count follows search and filters, type: functional, status: known, statement: "When a search or filter changes the results, the count shows the `new total`.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L24"]}
  - {id: REQ-5, title: Same style and announcement as the patient list, type: non-functional, status: known, statement: "The count uses the same style and `screen-reader announcement` as the patient list count (a muted paragraph with aria-live polite), written inline in DoctorsPage.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L25", "runs/run_01M97TQX2R3SJ26N2RRMTK69RR/ide-answers.md#a-01"]}
  - {id: REQ-6, title: Rest of the doctor list unchanged, type: constraint, status: known, statement: "The `rest of the doctor list` (filters, columns, rows, empty message, pagination) is unchanged.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26"]}
  - {id: REQ-7, title: No API change, type: constraint, status: known, statement: "`no API` change is made; the count uses the total the list endpoint already returns.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26"]}
  - {id: REQ-8, title: No database change, type: constraint, status: known, statement: "No `database change` is made.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26"]}
unknowns: []
questions: []
glossary:
  - {term: Front-desk staff, found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: "Given 25 doctors match no search or filter and the list shows 20 doctors per page, when staff open the doctor list on page 1, then the text above the table reads \"25 doctors\" (not the 20 rows of the page).", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L16", "artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L22-L23"]}
  - {id: AC-2, reqs: [REQ-1], text: "Given 25 doctors match no search or filter, when staff move to page 2 (which lists the 21st to the 25th doctor), then the text above the table still reads \"25 doctors\".", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L20-L21"]}
  - {id: AC-3, reqs: [REQ-2], text: "Given a search that matches exactly one doctor, when the list loads, then the text reads \"1 doctor\" and not \"1 doctors\".", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L22"]}
  - {id: AC-4, reqs: [REQ-3], text: "Given filters that match no doctor, when the list loads, then the text reads \"0 doctors\".", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L22-L23"]}
  - {id: AC-5, reqs: [REQ-4], text: "Given the list shows \"25 doctors\" on page 2, when staff select a department that matches exactly one doctor, then the text changes to \"1 doctor\" (the total of the new results, not the previous one).", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L24"]}
  - {id: AC-6, reqs: [REQ-4], text: "Given the list shows \"25 doctors\", when staff type a search that matches no doctor, then the text changes to \"0 doctors\".", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L24"]}
  - {id: AC-7, reqs: [REQ-5], text: "Given the doctor list has loaded, when the count is inspected, then it is a paragraph with class \"muted\" and aria-live=\"polite\" placed between the filters and the table, matching the patient list count.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54", "runs/run_01M97TQX2R3SJ26N2RRMTK69RR/ide-answers.md#a-01"]}
  - {id: AC-8, reqs: [REQ-6], text: "Given doctors match the search, when the list loads, then the table keeps the columns Code, Name, Specialization, Department, Fee, Status and Today in that order, and each row still shows the doctor's code, a name link to /doctors/<id>, specialization, department, fee in rupees, a status badge and a Today count linking to /appointments filtered by that doctor with from and to set to today.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26", "sample-system:web/src/pages/DoctorsPage.tsx#L68-L74", "sample-system:web/src/pages/DoctorsPage.tsx#L80-L86"]}
  - {id: AC-9, reqs: [REQ-6], text: "Given no doctor matches the search, when the list loads, then the message \"No doctors match.\" is still shown below the table.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26", "sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: AC-10, reqs: [REQ-7, REQ-8], text: "Given the change is complete, when its diff is inspected, then no file under api/ or db/ changes and the page still calls GET /api/doctors with the same query parameters as before.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26"]}
  - {id: AC-11, reqs: [REQ-6], text: "Given staff are on page 2 of the doctor list, when they choose Inactive in the Status filter, then the search box \"Search by name or code\" and the Department, Specialization and Status selects are still shown with their current values, and the page parameter is dropped so the list returns to page 1.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26", "sample-system:web/src/pages/DoctorsPage.tsx#L32", "sample-system:web/src/pages/DoctorsPage.tsx#L45-L59"]}
  - {id: AC-12, reqs: [REQ-6], text: "Given 25 doctors match and the list shows 20 doctors per page (so the 21st to the 25th doctor fall on page 2), when staff open page 1, then the pagination below the table reads \"Page 1 of 2\" with Previous disabled and Next enabled, and selecting Next shows \"Page 2 of 2\".", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L16", "artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/ticket.md#L26", "sample-system:web/src/components/Pagination.tsx#L12-L19"]}
components:
  - {id: CO-1, name: DoctorsPage result count, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-11, AC-12], trade_off: "Inline copy of the patient list markup keeps the patient list untouched at the cost of a few duplicated lines (per A-01).", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "runs/run_01M97TQX2R3SJ26N2RRMTK69RR/ide-answers.md#a-01"]}
  - {id: CO-2, name: Doctor list endpoint and repository, module: "module:sample-system:api", change: existing, serves: [REQ-1, REQ-7, REQ-8, AC-10], trade_off: "Reusing the existing filtered total avoids any API or database change; the count is only as fresh as the last list fetch.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "sample-system:api/src/repositories/doctorRepo.ts#L92"]}
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: existing
    component: CO-2
    serves: [REQ-1, REQ-7, AC-1, AC-2, AC-10]
    trade_off: "No new field: the page reads the total the list response already carries."
    fields:
      - {name: total, type: number, nullable: false, format: "integer count of doctors matching the filters, across all pages", example: 25, status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "sample-system:web/src/api/types.ts#L9"]
resolves:
  - {id: F-1, how: "AC-8 now checks every row cell including the Today link, AC-11 checks the filter controls and AC-12 checks the pagination text and buttons."}
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Inline in DoctorsPage (proposed default)", decides: [REQ-5, AC-7, CO-1, C11]}
---
# Change plan: HMS-44

## Summary
HMS-44 asks for the number of doctors matching the current search and filters to be shown above the doctor table, worded "1 doctor" or "<total> doctors", updating when the search or filters change, and styled and announced like the patient list count. The list endpoint `GET /api/doctors` already returns a `total` computed with `count(*)` over the filtered set (C1, C3, C4), so this is a web-only change to `DoctorsPage` (C5). The main risks are showing the page row count instead of the total, getting the singular wrong, and accidentally changing the rest of the list. No API or database change is made.

## Requirements
- REQ-1 Total above the doctor table (known): above the table, show the total number of doctors matching the current search and filters across all pages.
- REQ-2 Singular text (known): when the total is 1 the text is "1 doctor".
- REQ-3 Plural text (known): otherwise the text is "<total> doctors", for example "25 doctors" or "0 doctors".
- REQ-4 Count follows search and filters (known): when a search or filter changes the results, the count shows the new total.
- REQ-5 Same style and announcement as the patient list (known): a muted paragraph with aria-live polite, written inline in DoctorsPage.
- REQ-6 Rest of the doctor list unchanged (known): filters, columns, rows, empty message and pagination stay as they are.
- REQ-7 No API change (known): the count uses the total the list endpoint already returns.
- REQ-8 No database change (known).

## Known
- REQ-1: ticket acceptance criterion 1 (ticket.md#L20-L21); the endpoint's total already counts every matching doctor (C3).
- REQ-2, REQ-3: ticket acceptance criterion 2 (ticket.md#L22-L23).
- REQ-4: ticket acceptance criterion 3 (ticket.md#L24); the page re-fetches when the URL params change (C6).
- REQ-5: ticket acceptance criterion 4 (ticket.md#L25), patient list markup (C7, C8), inline placement decided in A-01.
- REQ-6, REQ-7, REQ-8: ticket acceptance criterion 5 (ticket.md#L26).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3c51): how the doctor list should get the patient list's count style and announcement. Answer: "Inline in DoctorsPage (proposed default)". Decides REQ-5, AC-7, CO-1, C11. No mismatch with the ticket or inputs.

Glossary follow-ups: none; "Front-desk staff" is in the glossary.

## Out of scope
- A shared count component for the patient and doctor lists: not built, per A-01, so the patient list is not touched.
- Number formatting such as thousands separators: the patient list prints the raw total (C8), and the doctor list matches it.
- Any change to the API, the repository or the database (REQ-7, REQ-8).

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given 25 doctors match no search or filter and the list shows 20 doctors per page, when staff open the doctor list on page 1, then the text above the table reads "25 doctors" (not the 20 rows of the page).
- AC-2 (REQ-1): Given 25 doctors match no search or filter, when staff move to page 2 (which lists the 21st to the 25th doctor), then the text above the table still reads "25 doctors".
- AC-3 (REQ-2): Given a search that matches exactly one doctor, when the list loads, then the text reads "1 doctor" and not "1 doctors".
- AC-4 (REQ-3): Given filters that match no doctor, when the list loads, then the text reads "0 doctors".
- AC-5 (REQ-4): Given the list shows "25 doctors" on page 2, when staff select a department that matches exactly one doctor, then the text changes to "1 doctor" (the total of the new results, not the previous one).
- AC-6 (REQ-4): Given the list shows "25 doctors", when staff type a search that matches no doctor, then the text changes to "0 doctors".
- AC-7 (REQ-5): Given the doctor list has loaded, when the count is inspected, then it is a paragraph with class "muted" and aria-live="polite" placed between the filters and the table, matching the patient list count.
- AC-8 (REQ-6): Given doctors match the search, when the list loads, then the table keeps the columns Code, Name, Specialization, Department, Fee, Status and Today in that order, and each row still shows the doctor's code, a name link to /doctors/<id>, specialization, department, fee in rupees, a status badge and a Today count linking to /appointments filtered by that doctor with from and to set to today.
- AC-9 (REQ-6): Given no doctor matches the search, when the list loads, then the message "No doctors match." is still shown below the table.
- AC-10 (REQ-7, REQ-8): Given the change is complete, when its diff is inspected, then no file under api/ or db/ changes and the page still calls GET /api/doctors with the same query parameters as before.
- AC-11 (REQ-6): Given staff are on page 2 of the doctor list, when they choose Inactive in the Status filter, then the search box "Search by name or code" and the Department, Specialization and Status selects are still shown with their current values, and the page parameter is dropped so the list returns to page 1.
- AC-12 (REQ-6): Given 25 doctors match and the list shows 20 doctors per page (so the 21st to the 25th doctor fall on page 2), when staff open page 1, then the pagination below the table reads "Page 1 of 2" with Previous disabled and Next enabled, and selecting Next shows "Page 2 of 2".

Resolved review findings:
- F-1: AC-8 now checks every row cell including the Today link, AC-11 checks the filter controls and AC-12 checks the pagination text and buttons.

## Overview
The plan adds one paragraph to `DoctorsPage`, between the filter form and the table, inside the block that renders once list data has arrived. It mirrors the patient list exactly: `<p className="muted" aria-live="polite">` showing "1 doctor" when `list.data.total === 1`, otherwise `${list.data.total} doctors` (C7, C8). The total comes from the existing `GET /api/doctors` response that the page already fetches through `web/src/api/client.ts` (C2, C10). It counts every doctor that matches the filters, not only the current page (C3, C4). The page already re-fetches whenever the search params change, so the count follows searches and filters without new state (C6). Trade-off: copying the markup inline keeps the patient list untouched but duplicates a few lines (A-01). Reusing the existing total means no API or database change; the count is only as fresh as the last list fetch.

## Components
- CO-1 DoctorsPage result count (module:sample-system:web), changed. Serves REQ-1 to REQ-6, AC-1 to AC-9, AC-11 and AC-12.
- CO-2 Doctor list endpoint and repository (module:sample-system:api), existing. Serves REQ-1, REQ-7, REQ-8 and AC-10.

Endpoints:
- GET /api/doctors — existing (EP-1, component CO-2; serves REQ-1, REQ-7, AC-1, AC-2, AC-10). Field read by the page: `total` (number, not nullable, integer count of doctors matching the filters across all pages, example 25, known).
