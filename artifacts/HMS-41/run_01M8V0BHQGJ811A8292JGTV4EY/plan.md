---
schema: change-plan.v1
run_id: run_01M8V0BHQGJ811A8292JGTV4EY
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md, sha256: 5ef22e2ed3089d83d13c73234a458a17ac8daa6db5b37dae3aca2e682a5717a3}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: 'The doctor list page is the component `DoctorsPage` in web/src/pages/DoctorsPage.tsx.', cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage']}
  - {id: C2, text: 'The patient list count is a paragraph with class `muted` placed above the patient table.', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: C3, text: 'The patient list count is announced to screen readers with `aria-live="polite"`.', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: C4, text: 'The patient list count text is `1 patient` for a total of 1, otherwise the total followed by "patients", taken from the list response total.', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L55']}
  - {id: C5, text: 'The web list response type `Page` already carries the total number of matching rows.', cites: ['sample-system:web/src/api/types.ts#L5-L10']}
  - {id: C6, text: 'The doctor list page loads its rows with `doctorsWithToday`, which calls GET /api/doctors with the current search, filters and page.', cites: ['sample-system:web/src/api/client.ts#L60-L61', 'sample-system:web/src/pages/DoctorsPage.tsx#L26']}
  - {id: C7, text: 'The doctor list service already returns `total` for the whole filtered set, not only the current page.', cites: ['sample-system:api/src/services/doctorService.ts#L59']}
  - {id: C8, text: 'The doctor repository counts every doctor matching the filter with `SELECT count(*)`.', cites: ['sample-system:api/src/repositories/doctorRepo.ts#L92']}
  - {id: C9, text: 'GET /api/doctors already exists in `api/src/routes/doctors.ts`.', cites: ['context/generated/api-inventory.json#http:GET:/api/doctors']}
  - {id: C10, text: 'Lists answer `{ items, page, page_size, total }`, 20 per page.', cites: ['context/conventions.md#lists']}
  - {id: C11, text: 'The doctor list reloads whenever the search parameters change, keyed on `params.toString()`.', cites: ['sample-system:web/src/pages/DoctorsPage.tsx#L26']}
  - {id: C12, text: 'The doctor list shows `No doctors match.` when the page has no rows.', cites: ['sample-system:web/src/pages/DoctorsPage.tsx#L91']}
  - {id: C13, text: 'The doctor table columns today are Code, Name, Specialization, Department, Fee, Status and `Today`.', cites: ['sample-system:web/src/pages/DoctorsPage.tsx#L68-L74']}
  - {id: C14, text: 'The web app talks to the API only through `web/src/api/client.ts`.', cites: ['context/architecture.md#components']}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total above the doctor table, type: functional, status: known, statement: 'Above the doctor table, the page shows the total number of doctors that match the current search and filters, on all pages, not only the current one.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L19-L20']}
  - {id: REQ-2, title: Singular text, type: functional, status: known, statement: 'When the total is 1, the text is "1 doctor".', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L21']}
  - {id: REQ-3, title: Plural text, type: functional, status: known, statement: 'When the total is not 1, the text is "<total> doctors" (for example "25 doctors", "0 doctors").', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L21-L22']}
  - {id: REQ-4, title: Count follows search and filters, type: functional, status: known, statement: 'When a search or filter changes the results, the count shows the new total.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L23']}
  - {id: REQ-5, title: Same style as patient count, type: non-functional, status: known, statement: 'The count uses the same style as the count on the patient list.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L24', 'sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: REQ-6, title: Same screen-reader announcement, type: non-functional, status: known, statement: 'The count uses the same screen-reader announcement as the count on the patient list.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L24', 'sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: REQ-7, title: Rest of the doctor list unchanged, type: constraint, status: known, statement: 'The rest of the doctor list (filters, table, empty message, pagination) is unchanged.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25']}
  - {id: REQ-8, title: No API change, type: constraint, status: known, statement: 'No API change is made.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25']}
  - {id: REQ-9, title: No database change, type: constraint, status: known, statement: 'No database change is made.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25']}
unknowns: []
questions: []
glossary:
  - {term: front-desk staff, found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: 'Given 25 doctors match no search and no filters and the list shows 20 doctors per page (ticket), when the user opens the doctor list on page 1, then the text above the table reads "25 doctors" while the table shows only the first page of rows.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L15', 'artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L19-L22']}
  - {id: AC-2, reqs: [REQ-1], text: 'Given 25 doctors match and the list shows 20 doctors per page (ticket), so page 2 holds only the 21st to 25th doctors, when the user moves to page 2, then the text above the table still reads "25 doctors", not the number of rows on page 2.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L15', 'artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L19-L20']}
  - {id: AC-3, reqs: [REQ-2], text: 'Given exactly 1 doctor matches the current search, when the list loads, then the text above the table reads "1 doctor" (not "1 doctors").', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L21']}
  - {id: AC-4, reqs: [REQ-3], text: 'Given no doctor matches the current search and filters, when the list loads, then the text above the table reads "0 doctors".', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L21-L22']}
  - {id: AC-5, reqs: [REQ-4, REQ-2], text: 'Given the list shows "25 doctors", when the user types a search that matches exactly 1 doctor, then the count changes to "1 doctor".', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L23', 'sample-system:web/src/pages/DoctorsPage.tsx#L26']}
  - {id: AC-6, reqs: [REQ-4, REQ-3], text: 'Given the list shows "25 doctors", when the user picks a department filter that no doctor matches, then the count changes to "0 doctors".', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L23', 'sample-system:web/src/pages/DoctorsPage.tsx#L47']}
  - {id: AC-7, reqs: [REQ-5], text: 'Given the doctor list has loaded, when the user looks above the table, then the count is a paragraph with the class `muted`, the same element and class as the patient list count.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L24', 'sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: AC-8, reqs: [REQ-6], text: 'Given the doctor list has loaded, when a screen reader reads the page and the user changes a filter, then the count element carries `aria-live="polite"`, as the patient list count does, so the new total is announced.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L24', 'sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: AC-9, reqs: [REQ-7], text: 'Given 25 doctors match, when the doctor list loads, then the filters, the table columns (Code, Name, Specialization, Department, Fee, Status, Today) and the pagination are the same as before the change.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25', 'sample-system:web/src/pages/DoctorsPage.tsx#L68-L74']}
  - {id: AC-10, reqs: [REQ-7], text: 'Given no doctor matches, when the doctor list loads, then the message "No doctors match." is still shown below the table, as before the change.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25', 'sample-system:web/src/pages/DoctorsPage.tsx#L91']}
  - {id: AC-11, reqs: [REQ-8], text: 'Given the change is complete, when the diff is inspected, then no file under api/ changes and the page still calls GET /api/doctors through `doctorsWithToday` with the same query as before.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25', 'sample-system:web/src/api/client.ts#L60-L61']}
  - {id: AC-12, reqs: [REQ-9], text: 'Given the change is complete, when the diff is inspected, then no file under db/ changes and no migration is added.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/ticket.md#L25']}
components:
  - {id: CO-1, name: Doctor list count, module: 'module:sample-system:web', change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10], trade_off: 'Copy the patient list markup into DoctorsPage instead of extracting a shared count component: keeps PatientsPage untouched and the diff to one file, at the cost of two similar lines.', cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage', 'sample-system:web/src/pages/PatientsPage.tsx#L53-L56']}
  - {id: CO-2, name: Doctor list API (total), module: 'module:sample-system:api', change: existing, serves: [REQ-1, REQ-8, REQ-9, AC-1, AC-2, AC-11, AC-12], trade_off: 'Reuse the total the list already returns instead of a separate count call: no API or database change, as the ticket requires.', cites: ['sample-system:api/src/services/doctorService.ts#L59', 'sample-system:api/src/repositories/doctorRepo.ts#L92']}
endpoints:
  - {id: EP-1, method: GET, path: /api/doctors, change: existing, component: CO-2, serves: [REQ-1, REQ-8, AC-1, AC-2, AC-11], trade_off: 'Read the existing total field; nothing new on the wire.', fields: [{name: total, type: number, nullable: false, format: 'integer count of all doctors matching the search and filters', example: 25, status: known}], cites: ['context/generated/api-inventory.json#http:GET:/api/doctors', 'sample-system:web/src/api/types.ts#L9']}
answers: []
---
# Change plan: HMS-41

## Summary
HMS-41 asks for the number of doctors matching the current search and filters to be shown above the doctor table, on every page, with the text "1 doctor" or "<total> doctors". It must look and be announced like the existing patient list count (LIVE-1) and must not change the API or the database. The list response already carries `total` for the whole filtered set (C5, C7, C8), so this is a web-only change to `DoctorsPage` (C1). The main risks are counting the rows on the current page instead of the total, and the singular form on a total of 1.

## Requirements
- REQ-1 Total above the doctor table (known): above the doctor table, the page shows the total number of doctors that match the current search and filters, on all pages.
- REQ-2 Singular text (known): when the total is 1, the text is "1 doctor".
- REQ-3 Plural text (known): when the total is not 1, the text is "<total> doctors", for example "25 doctors" or "0 doctors".
- REQ-4 Count follows search and filters (known): when a search or filter changes the results, the count shows the new total.
- REQ-5 Same style as patient count (known): the count uses the patient list count's style.
- REQ-6 Same screen-reader announcement (known): the count uses the patient list count's screen-reader announcement.
- REQ-7 Rest of the doctor list unchanged (known): filters, table, empty message and pagination stay as they are.
- REQ-8 No API change (known).
- REQ-9 No database change (known).

## Known
- REQ-1: ticket acceptance criterion 1 (ticket.md#L19-L20).
- REQ-2, REQ-3: ticket acceptance criterion 2 (ticket.md#L21-L22).
- REQ-4: ticket acceptance criterion 3 (ticket.md#L23).
- REQ-5, REQ-6: ticket acceptance criterion 4; the patient count's style and announcement are read from PatientsPage.tsx#L54 (C2, C3).
- REQ-7, REQ-8, REQ-9: ticket acceptance criterion 5 (ticket.md#L25).

## Assumed
None.

## Unknown
None.

## Open questions
None. Every point was settled from the ticket, the context pack or the product code, so no question was put to the user in the IDE.

Answered in the IDE: none.

## Out of scope
- Extracting a shared count component used by both the patient and doctor lists: the ticket asks only for the doctor list and keeps the rest unchanged.
- Any change to GET /api/doctors or the doctor repository: the ticket forbids API and database changes, and the total is already returned (C7).

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given 25 doctors match no search and no filters and the list shows 20 doctors per page (ticket), when the user opens the doctor list on page 1, then the text above the table reads "25 doctors" while the table shows only the first page of rows.
- AC-2 (REQ-1): Given 25 doctors match and the list shows 20 doctors per page (ticket), so page 2 holds only the 21st to 25th doctors, when the user moves to page 2, then the text above the table still reads "25 doctors", not the number of rows on page 2.
- AC-3 (REQ-2): Given exactly 1 doctor matches the current search, when the list loads, then the text above the table reads "1 doctor" (not "1 doctors").
- AC-4 (REQ-3): Given no doctor matches the current search and filters, when the list loads, then the text above the table reads "0 doctors".
- AC-5 (REQ-4, REQ-2): Given the list shows "25 doctors", when the user types a search that matches exactly 1 doctor, then the count changes to "1 doctor".
- AC-6 (REQ-4, REQ-3): Given the list shows "25 doctors", when the user picks a department filter that no doctor matches, then the count changes to "0 doctors".
- AC-7 (REQ-5): Given the doctor list has loaded, when the user looks above the table, then the count is a paragraph with the class `muted`, the same element and class as the patient list count.
- AC-8 (REQ-6): Given the doctor list has loaded, when a screen reader reads the page and the user changes a filter, then the count element carries `aria-live="polite"`, as the patient list count does, so the new total is announced.
- AC-9 (REQ-7): Given 25 doctors match, when the doctor list loads, then the filters, the table columns (Code, Name, Specialization, Department, Fee, Status, Today) and the pagination are the same as before the change.
- AC-10 (REQ-7): Given no doctor matches, when the doctor list loads, then the message "No doctors match." is still shown below the table, as before the change.
- AC-11 (REQ-8): Given the change is complete, when the diff is inspected, then no file under api/ changes and the page still calls GET /api/doctors through `doctorsWithToday` with the same query as before.
- AC-12 (REQ-9): Given the change is complete, when the diff is inspected, then no file under db/ changes and no migration is added.

## Overview
`DoctorsPage` gets a `<p className="muted" aria-live="polite">` placed between the filters and the table. Like the patient list (C2, C3, C4), it renders "1 doctor" when `list.data.total` is 1 and "<total> doctors" otherwise. The total comes from the response `doctorsWithToday` already loads (C5, C6, C7). The list reloads whenever the search parameters change (C11), so the count follows search and filter changes without new code. Trade-off: the markup is copied rather than extracted into a shared component. That keeps the diff to one file and leaves the patient list untouched, at the cost of two similar lines. Reusing the existing total also avoids a separate count call, so the API and database stay unchanged.

## Components
- CO-1 Doctor list count, `module:sample-system:web`, changed (web/src/pages/DoctorsPage.tsx): serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1 to AC-10.
- CO-2 Doctor list API (total), `module:sample-system:api`, existing: serves REQ-1, REQ-8, REQ-9, AC-1, AC-2, AC-11, AC-12.

Endpoints:
- EP-1 GET /api/doctors — existing (CO-2; serves REQ-1, REQ-8, AC-1, AC-2, AC-11). Field read: `total`: number, not nullable, integer count of all doctors matching the search and filters, example 25, known.
