---
schema: change-plan.v1
run_id: run_01M8XA0Z7G5W23WAKX073R7X0Y
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md, sha256: a4a70984d795b1b7012684631c278df84fa969680653282e13d5c4fab9377b64}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list page is the `DoctorsPage` component.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The doctor list page loads its rows with `doctorsWithToday`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C3, text: "The doctor list response already carries the match count, which the page passes to pagination as `total={list.data.total}`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]}
  - {id: C4, text: "The API counts every doctor matching the filter, not only the page, with `count(*)`.", cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]}
  - {id: C5, text: "List responses answer `{ items, page, page_size, total }`.", cites: ["context/conventions.md#lists"]}
  - {id: C6, text: "The doctor list endpoint `/api/doctors` already exists.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
  - {id: C7, text: "The patient list count line is announced to screen readers with `aria-live=\"polite\"`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C8, text: "The patient list count line uses the class `muted`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C9, text: "The patient list writes the singular as `'1 patient'` and otherwise the total plus patients.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C10, text: "The patient list shows the count only inside the loaded-data block `list.data &&`, so a failed request shows no count.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L51"]}
  - {id: C11, text: "The doctor list shows `No doctors match.` when no row matches.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: C12, text: "The doctor list shows a failed request through `ErrorBanner`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]}
  - {id: C13, text: "Search and filters live in the URL and a change resets the page via `next.delete('page')`, then the list reloads.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C14, text: "Doctor list page tests live in `web/src/__tests__/DoctorsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C15, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C16, text: "The engineer chose an `Inline copy in DoctorsPage` over a shared component.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-01"]}
  - {id: C17, text: "The engineer chose `No count on error` for a failed doctor list request.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-02"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total matches above the table, type: functional, status: known, statement: "Above the doctor table the page shows the `total` number of doctors that match the current search and filters, on all pages, not only the current one.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L19-L20"]}
  - {id: REQ-2, title: Singular text, type: functional, status: known, statement: "When the total is 1 the text is `1 doctor`.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L21"]}
  - {id: REQ-3, title: Plural text, type: functional, status: known, statement: "When the total is not 1 the text is `<total> doctors`, for example \"25 doctors\" or \"0 doctors\".", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L21-L22"]}
  - {id: REQ-4, title: Count follows search and filters, type: functional, status: known, statement: "When a search or filter changes the results, the count shows the `new total`.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L23"]}
  - {id: REQ-5, title: Same style and announcement as the patient list, type: non-functional, status: known, statement: "The count uses the `same style and screen-reader announcement` as the patient list count (class muted, polite live region).", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: REQ-6, title: Rest of the doctor list unchanged, type: constraint, status: known, statement: "The `rest of the doctor list is unchanged`: columns, rows, empty message, filters and pagination.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L25"]}
  - {id: REQ-7, title: No API change, type: constraint, status: known, statement: "`no API` change is made; the count comes from the existing list response.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L25"]}
  - {id: REQ-8, title: No database change, type: constraint, status: known, statement: "No `database change` is made.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L25"]}
  - {id: REQ-9, title: No count on a failed request, type: functional, status: known, statement: "When the doctor list request fails, the page shows the error banner and no count line (`No count on error`), as the patient list does.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-02", "sample-system:web/src/pages/PatientsPage.tsx#L51"]}
unknowns: []
questions: []
glossary:
  - {term: front-desk staff, found: true}
  - {term: Inactive, found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: "Given the doctor list API answers page 1 with 20 doctor rows (the page size, ticket line 15) and total 25, when the doctor list opens, then the line above the table reads \"25 doctors\" and the text \"20 doctors\" appears nowhere.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L15", "artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L21-L22"]}
  - {id: AC-2, reqs: [REQ-2], text: "Given the doctor list API answers one row and total 1, when the doctor list opens, then the line above the table reads exactly \"1 doctor\" and the text \"1 doctors\" appears nowhere.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L21"]}
  - {id: AC-3, reqs: [REQ-3, REQ-6], text: "Given the doctor list API answers no rows and total 0, when the doctor list opens, then the line above the table reads \"0 doctors\" and the message \"No doctors match.\" is still shown.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L22", "sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: AC-4, reqs: [REQ-4], text: "Given the doctor list shows \"25 doctors\", when the user types a name in the search box \"Search by name or code\" and the API answers total 1, then the count reads \"1 doctor\" and \"25 doctors\" is no longer shown.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L23", "sample-system:web/src/pages/DoctorsPage.tsx#L45"]}
  - {id: AC-5, reqs: [REQ-4], text: "Given the doctor list shows \"25 doctors\", when the user picks \"Inactive\" in the Status filter and the API answers total 0, then the count reads \"0 doctors\" and \"25 doctors\" is no longer shown.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L23", "sample-system:web/src/pages/DoctorsPage.tsx#L58"]}
  - {id: AC-6, reqs: [REQ-5], text: "Given the doctor list API answers total 25, when the doctor list opens, then the element holding \"25 doctors\" is a paragraph with class \"muted\" and aria-live \"polite\", placed before the table, the same as the patient list count.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L24", "sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-7, reqs: [REQ-9], text: "Given the doctor list request fails with an error message, when the doctor list opens, then the error banner shows that message and no text of the form \"<n> doctor\" or \"<n> doctors\" is shown.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-02", "sample-system:web/src/pages/DoctorsPage.tsx#L61"]}
  - {id: AC-8, reqs: [REQ-6], text: "Given the doctor list API answers 20 doctor rows and total 25, when the doctor list opens, then the table still has the columns Code, Name, Specialization, Department, Fee, Status and Today, every row still links its name to the doctor page, and pagination still shows.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L25", "sample-system:web/src/pages/DoctorsPage.tsx#L68-L74"]}
  - {id: AC-9, reqs: [REQ-7], text: "Given the change is complete, when the diff is inspected, then no file under api/ changes and the response of GET /api/doctors is unchanged.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L25"]}
  - {id: AC-10, reqs: [REQ-8], text: "Given the change is complete, when the diff is inspected, then no file under db/ is added or changed.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/ticket.md#L25"]}
components:
  - {id: CO-1, name: Doctor list count line, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-9, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8], trade_off: "An inline copy of the patient count line in DoctorsPage keeps the change in one file and leaves PatientsPage untouched, at the cost of two copies of a three-line pattern.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-01"]}
  - {id: CO-2, name: Doctor list API, module: "module:sample-system:api", change: existing, serves: [REQ-1, REQ-7, REQ-8, AC-1, AC-9, AC-10], trade_off: "Reusing the total the list already returns needs no API or database change.", cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92", "context/generated/api-inventory.json#http:GET:/api/doctors"]}
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: existing
    component: CO-2
    serves: [REQ-1, REQ-7, AC-1, AC-9]
    trade_off: "No change; the page reads the existing total field."
    fields:
      - {name: total, type: number, nullable: false, format: "integer count of all doctors matching the filters, across all pages", example: 25, status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/conventions.md#lists"]
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Inline copy in DoctorsPage (proposed default)", decides: [CO-1, C16]}
  - {id: A-02, kind: question, about: Q-02, answer: "No count on error (proposed default)", decides: [REQ-9, AC-7, C17]}
---
# Change plan: HMS-41

## Summary
Front-desk staff want to see how many doctors match the current search and filters above the doctor list, as the patient list already does. The doctor list API already returns the full match count as `total` (C3, C4), so this is a change to the web page only: one count line in `DoctorsPage` that copies the patient list's style and screen-reader announcement. The main risks are showing the row count of the current page (20) instead of the total, getting the singular "1 doctor" wrong, and changing anything else on the doctor list.

## Requirements
- REQ-1 Total matches above the table (known): above the doctor table the page shows the total number of doctors that match the current search and filters, on all pages.
- REQ-2 Singular text (known): when the total is 1 the text is "1 doctor".
- REQ-3 Plural text (known): when the total is not 1 the text is "<total> doctors", for example "25 doctors" or "0 doctors".
- REQ-4 Count follows search and filters (known): when a search or filter changes the results, the count shows the new total.
- REQ-5 Same style and announcement as the patient list (known): class muted, polite live region.
- REQ-6 Rest of the doctor list unchanged (known): columns, rows, empty message, filters and pagination stay as they are.
- REQ-7 No API change (known): the count comes from the existing list response.
- REQ-8 No database change (known).
- REQ-9 No count on a failed request (known): when the request fails, the page shows the error banner and no count line, as the patient list does.

## Known
- REQ-1 to REQ-8: stated in ticket acceptance criteria 1 to 5 (ticket lines 19 to 25).
- REQ-9: decided by the engineer in A-02; matches the patient list (C10).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3c51): Should the doctor page get its own copy of the count line or share a new component? Answer: "Inline copy in DoctorsPage (proposed default)". Decides CO-1, C16. No mismatch with the ticket or inputs.
- A-02 (Q-02, answered by eng-3c51): What shows when the doctor list request fails? Answer: "No count on error (proposed default)". Decides REQ-9, AC-7, C17. No mismatch with the ticket or inputs.

## Out of scope
- Moving the patient list count into a shared component (not chosen in A-01); PatientsPage stays unchanged.
- The dashboard doctors tile and any other doctor screen.
- Any API, repository or migration change (REQ-7, REQ-8).

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given the doctor list API answers page 1 with 20 doctor rows (the page size, ticket line 15) and total 25, when the doctor list opens, then the line above the table reads "25 doctors" and the text "20 doctors" appears nowhere.
- AC-2 (REQ-2): Given the doctor list API answers one row and total 1, when the doctor list opens, then the line above the table reads exactly "1 doctor" and the text "1 doctors" appears nowhere.
- AC-3 (REQ-3, REQ-6): Given the doctor list API answers no rows and total 0, when the doctor list opens, then the line above the table reads "0 doctors" and the message "No doctors match." is still shown.
- AC-4 (REQ-4): Given the doctor list shows "25 doctors", when the user types a name in the search box "Search by name or code" and the API answers total 1, then the count reads "1 doctor" and "25 doctors" is no longer shown.
- AC-5 (REQ-4): Given the doctor list shows "25 doctors", when the user picks "Inactive" in the Status filter and the API answers total 0, then the count reads "0 doctors" and "25 doctors" is no longer shown.
- AC-6 (REQ-5): Given the doctor list API answers total 25, when the doctor list opens, then the element holding "25 doctors" is a paragraph with class "muted" and aria-live "polite", placed before the table, the same as the patient list count.
- AC-7 (REQ-9): Given the doctor list request fails with an error message, when the doctor list opens, then the error banner shows that message and no text of the form "<n> doctor" or "<n> doctors" is shown.
- AC-8 (REQ-6): Given the doctor list API answers 20 doctor rows and total 25, when the doctor list opens, then the table still has the columns Code, Name, Specialization, Department, Fee, Status and Today, every row still links its name to the doctor page, and pagination still shows.
- AC-9 (REQ-7): Given the change is complete, when the diff is inspected, then no file under api/ changes and the response of GET /api/doctors is unchanged.
- AC-10 (REQ-8): Given the change is complete, when the diff is inspected, then no file under db/ is added or changed.

## Overview
`DoctorsPage` (C1) already loads its rows with `doctorsWithToday` (C2), and the response carries `total` (C3, C5), which the API computes over every matching doctor (C4). A search or filter change updates the URL and reloads the list (C13), so a count read from `list.data.total` follows each change. The change adds, inside the existing loaded-data block and before the table, the same paragraph the patient list uses (C7, C8, C9): `<p className="muted" aria-live="polite">` showing "1 doctor" or "<total> doctors". Because it sits inside the loaded-data block, a failed request shows only the error banner (C10, C12, A-02). Trade-off: an inline copy (A-01) keeps the change to one file and leaves PatientsPage untouched, at the cost of two copies of a three-line pattern. Tests go in `web/src/__tests__/DoctorsPage.test.tsx` (C14), following the patient list's LIVE-1 tests. No API, store or service is added (C15).

## Components
- CO-1 Doctor list count line (module:sample-system:web, `web/src/pages/DoctorsPage.tsx`): changed. Serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-9, AC-1 to AC-8.
- CO-2 Doctor list API (module:sample-system:api): existing, not changed. Serves REQ-1, REQ-7, REQ-8, AC-1, AC-9, AC-10.

Endpoints:
- GET /api/doctors — existing (EP-1, CO-2; serves REQ-1, REQ-7, AC-1, AC-9). Field read: `total` (number, not nullable, integer count of all doctors matching the filters across all pages, example 25, known).
