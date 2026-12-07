---
schema: change-plan.v1
run_id: run_01M97YNGKR3ZGAV5SWBHY3KM2S
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - path: artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md
    sha256: c987a2ec588233fdc6278d8bf78778dc14066c8b2533364016a0dc8bfb2a5781
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
  - path: context/generated/api-inventory.json
    sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The patient list takes its count from the list response: `total from the list response`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L53"]
  - id: C2
    text: "The patient list count is announced to screen readers with `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C3
    text: "The patient list count is a paragraph styled with `className=\"muted\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C4
    text: "The patient list writes the singular form when the total is one: `'1 patient'`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C5
    text: "Every list response carries the number of matching rows across all pages in `total`."
    cites: ["context/conventions.md#lists"]
  - id: C6
    text: "The web app's list response type is `Page`, declared in web/src/api/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:Page"]
  - id: C7
    text: "The doctor list page is `DoctorsPage`, declared in web/src/pages/DoctorsPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C8
    text: "The doctor list is served by `api/src/routes/doctors.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C9
    text: "The doctor list query, including its count, lives in `DoctorRepo`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorRepo"]
  - id: C10
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C11
    text: "The doctor list already has a page test in `web/src/__tests__/DoctorsPage.test.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]
  - id: C12
    text: "Lists show `20 per page`."
    cites: ["context/conventions.md#lists"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Count above the doctor table
    type: functional
    status: known
    statement: "`Above the doctor table`, the doctor list shows the number of doctors that match the current search and filters."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L20"]
  - id: REQ-2
    title: Count covers all pages
    type: functional
    status: known
    statement: "The count is the total over `all pages, not only the current one`, taken from the list response `total`, not the number of rows on the page."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L21", "context/conventions.md#lists"]
  - id: REQ-3
    title: Singular text
    type: functional
    status: known
    statement: "When the total is 1 the text is `1 doctor`."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L22"]
  - id: REQ-4
    title: Plural text
    type: functional
    status: known
    statement: "For any other total the text is `<total> doctors`, for example 25 doctors or 0 doctors."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L22-L23"]
  - id: REQ-5
    title: Count follows search and filter changes
    type: functional
    status: known
    statement: "When a search or filter changes the results, the count `shows the new total`."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L24"]
  - id: REQ-6
    title: Same style as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the `same style` as the patient list count (a `muted` paragraph)."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: REQ-7
    title: Same screen-reader announcement as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same `screen-reader announcement` as the patient list count (a polite live region)."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: REQ-8
    title: Rest of the doctor list unchanged
    type: constraint
    status: known
    statement: "`The rest of the doctor list is unchanged`: columns, search, filters, empty-list message and pagination stay as they are."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26"]
  - id: REQ-9
    title: No API change
    type: constraint
    status: known
    statement: "`no API` change is made; the existing `GET /api/doctors` response is used as is."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26"]
  - id: REQ-10
    title: No database change
    type: constraint
    status: known
    statement: "No `database change` is made: no new migration and no schema change."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26"]
unknowns: []
questions: []
glossary:
  - term: Front-desk staff
    found: true
  - term: Doctor list
    found: false
    definition: "The /doctors page that lists doctors 20 per page by name, with search by name or code and filters (PRD DOC-2)."
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-2, REQ-4]
    text: "Given 25 doctors match an empty search and no filters, so page 1 shows the first 20 doctors (20 doctors per page), when staff open the doctor list, then the text '25 doctors' appears above the doctor table, not '20 doctors'."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L16", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L20-L23"]
  - id: AC-2
    reqs: [REQ-2]
    text: "Given 25 doctors match and staff are on page 1, when they go to page 2, which shows only the 21st to the 25th doctor, then the text above the table still reads '25 doctors'."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L21", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L16"]
  - id: AC-3
    reqs: [REQ-3]
    text: "Given exactly one doctor matches the search, when the doctor list loads, then the text above the table reads '1 doctor' and not '1 doctors'."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L22"]
  - id: AC-4
    reqs: [REQ-4, REQ-8]
    text: "Given no doctor matches the search, when the doctor list loads, then the text above the table reads '0 doctors' and the existing empty-list message is still shown below the table."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L23", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26"]
  - id: AC-5
    reqs: [REQ-5]
    text: "Given the doctor list shows '25 doctors' with no filters, when staff pick a department filter that only one of those doctors belongs to, then without a page reload the text changes to '1 doctor'."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L24", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L22-L23"]
  - id: AC-6
    reqs: [REQ-5]
    text: "Given the doctor list shows '25 doctors' on page 2, when staff type a search that matches no doctor, then the text changes to '0 doctors'."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L24", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L23"]
  - id: AC-7
    reqs: [REQ-6]
    text: "Given the doctor list shows its count, when the count element is inspected, then it is a paragraph with the class muted, the same as the patient list count."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: AC-8
    reqs: [REQ-7]
    text: "Given the doctor list shows its count, when the count element is inspected, then it has aria-live set to polite, the same as the patient list count, so a screen reader announces the new total after a search."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: AC-9
    reqs: [REQ-8]
    text: "Given 25 doctors match, when the doctor list loads, then the table shows the same columns in the same order, the search and filter controls are unchanged, and the pagination control still offers page 2."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L16"]
  - id: AC-10
    reqs: [REQ-9]
    text: "Given the change is applied, when the diff is inspected, then no file under api/ changes and GET /api/doctors still answers items, page, page_size and total."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26", "context/conventions.md#lists"]
  - id: AC-11
    reqs: [REQ-10]
    text: "Given the change is applied, when the diff is inspected, then no file under db/ changes and no new migration is added."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/ticket.md#L26"]
components:
  - id: CO-1
    name: Doctor list count (DoctorsPage)
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9]
    trade_off: "Add the count inline in DoctorsPage, mirroring the patient list, instead of extracting a shared count component: three duplicated lines, but the patient list is not touched."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "sample-system:web/src/pages/PatientsPage.tsx#L53-L56"]
  - id: CO-2
    name: Doctor list API (route, service, repository)
    module: module:sample-system:api
    change: existing
    serves: [REQ-2, REQ-9, AC-1, AC-2, AC-10]
    trade_off: "Reuse the existing total, which already counts every matching doctor; no new count endpoint."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorRepo"]
  - id: CO-3
    name: Database schema
    module: module:sample-system:db
    change: existing
    serves: [REQ-10, AC-11]
    trade_off: "No migration: the count comes from the existing list query."
    cites: ["context/generated/module-map.json#module:sample-system:db"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: existing
    component: CO-2
    serves: [REQ-2, REQ-9, AC-1, AC-2, AC-10]
    trade_off: "Read the existing total field; the response shape does not change."
    fields:
      - name: total
        type: integer
        nullable: false
        format: "count of doctors matching the search and filters, across all pages"
        example: 25
        status: known
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/conventions.md#lists"]
answers: []
---
# Change plan: HMS-45

## Summary
HMS-45 asks the doctor list to show, above the table, how many doctors match the current search and filters, counted over all pages, with the text "1 doctor" or "<total> doctors". The count must look and be announced like the patient list count, and nothing else on the doctor list, the API or the database may change. The existing `GET /api/doctors` response already carries `total`, so this is a web-only change in `DoctorsPage`. The main risks are counting only the rows on the current page instead of `total`, getting the singular form wrong, and drifting from the patient list's style or live-region announcement.

## Requirements
- REQ-1 Count above the doctor table (known): above the doctor table, the doctor list shows the number of doctors matching the current search and filters.
- REQ-2 Count covers all pages (known): the count is the total over all pages, from the list response `total`, not the rows on the page.
- REQ-3 Singular text (known): when the total is 1 the text is "1 doctor".
- REQ-4 Plural text (known): otherwise the text is "<total> doctors", for example "25 doctors" or "0 doctors".
- REQ-5 Count follows search and filter changes (known): when a search or filter changes the results, the count shows the new total.
- REQ-6 Same style as the patient list count (known): a `muted` paragraph, like the patient list.
- REQ-7 Same screen-reader announcement as the patient list count (known): a polite live region, like the patient list.
- REQ-8 Rest of the doctor list unchanged (known): columns, search, filters, empty-list message and pagination stay as they are.
- REQ-9 No API change (known): the existing `GET /api/doctors` response is used as is.
- REQ-10 No database change (known): no new migration and no schema change.

## Known
- REQ-1: ticket acceptance criterion 1 (ticket L20).
- REQ-2: ticket acceptance criterion 1 (ticket L21); lists already return `total` (conventions, lists).
- REQ-3: ticket acceptance criterion 2 (ticket L22).
- REQ-4: ticket acceptance criterion 2 (ticket L22-L23).
- REQ-5: ticket acceptance criterion 3 (ticket L24).
- REQ-6: ticket acceptance criterion 4 (ticket L25); the patient list count's style is read from PatientsPage L54.
- REQ-7: ticket acceptance criterion 4 (ticket L25); the patient list count's live region is read from PatientsPage L54.
- REQ-8: ticket acceptance criterion 5 (ticket L26).
- REQ-9: ticket acceptance criterion 5 (ticket L26).
- REQ-10: ticket acceptance criterion 5 (ticket L26).

## Assumed
None.

## Unknown
None.

## Open questions
None. The ticket, the context pack and the product code settle every point, so no question was put to the engineer.

Answered in the IDE: none.

Glossary follow-ups:
- Doctor list: the /doctors page that lists doctors 20 per page by name, with search by name or code and filters (PRD DOC-2).

## Out of scope
- Extracting a shared count component used by both the patient and doctor lists: it would change the patient list, which this ticket does not ask for.
- Any count on the dashboard tiles or other lists (appointments): not asked.
- Any change to the count shown while a new page of results is loading: the doctor list keeps the patient list's behaviour of showing the count only once results are loaded.

## Acceptance criteria
- AC-1 (REQ-1, REQ-2, REQ-4): Given 25 doctors match an empty search and no filters, so page 1 shows the first 20 doctors (20 doctors per page), when staff open the doctor list, then the text '25 doctors' appears above the doctor table, not '20 doctors'.
- AC-2 (REQ-2): Given 25 doctors match and staff are on page 1, when they go to page 2, which shows only the 21st to the 25th doctor, then the text above the table still reads '25 doctors'.
- AC-3 (REQ-3): Given exactly one doctor matches the search, when the doctor list loads, then the text above the table reads '1 doctor' and not '1 doctors'.
- AC-4 (REQ-4, REQ-8): Given no doctor matches the search, when the doctor list loads, then the text above the table reads '0 doctors' and the existing empty-list message is still shown below the table.
- AC-5 (REQ-5): Given the doctor list shows '25 doctors' with no filters, when staff pick a department filter that only one of those doctors belongs to, then without a page reload the text changes to '1 doctor'.
- AC-6 (REQ-5): Given the doctor list shows '25 doctors' on page 2, when staff type a search that matches no doctor, then the text changes to '0 doctors'.
- AC-7 (REQ-6): Given the doctor list shows its count, when the count element is inspected, then it is a paragraph with the class muted, the same as the patient list count.
- AC-8 (REQ-7): Given the doctor list shows its count, when the count element is inspected, then it has aria-live set to polite, the same as the patient list count, so a screen reader announces the new total after a search.
- AC-9 (REQ-8): Given 25 doctors match, when the doctor list loads, then the table shows the same columns in the same order, the search and filter controls are unchanged, and the pagination control still offers page 2.
- AC-10 (REQ-9): Given the change is applied, when the diff is inspected, then no file under api/ changes and GET /api/doctors still answers items, page, page_size and total.
- AC-11 (REQ-10): Given the change is applied, when the diff is inspected, then no file under db/ changes and no new migration is added.

## Overview
The doctor list page (`DoctorsPage`, C7) already loads `GET /api/doctors` through `web/src/api/client.ts` (C10), and every list response carries `total` (C5, C6), counted by `DoctorRepo` over all matching doctors (C9). The change adds one paragraph above the doctor table in `DoctorsPage`, copied from the patient list (C1-C4): class `muted`, `aria-live="polite"`, and the text "1 doctor" when `total` is 1, otherwise "<total> doctors". Because the page already reloads the list whenever the search, a filter or the page changes, the count follows the results with no extra code. The existing page test (C11) is the natural place for the unit tests.
Trade-off: the count is written inline in `DoctorsPage` rather than as a shared component. That duplicates three lines from the patient list, but it leaves the patient list untouched and keeps the change to one file.

## Components
- CO-1 Doctor list count (DoctorsPage), module web — changed; serves REQ-1 to REQ-8 and AC-1 to AC-9.
- CO-2 Doctor list API (route, service, repository), module api — existing; serves REQ-2, REQ-9, AC-1, AC-2, AC-10.
- CO-3 Database schema, module db — existing; serves REQ-10, AC-11.

Endpoints:
- EP-1 GET /api/doctors — existing (CO-2); serves REQ-2, REQ-9, AC-1, AC-2, AC-10.
  - total: integer, not nullable, count of doctors matching the search and filters across all pages, example 25 (known).
