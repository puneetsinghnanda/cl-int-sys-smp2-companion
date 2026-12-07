---
schema: change-plan.v1
run_id: run_01M97ZJP6RQDJCDW3A8T2RXGGJ
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - path: artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md
    sha256: c2b01ce577138d8862dff5aee86612e0c50b78988bfc02573b01ea5f7a0e0639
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
    text: "The doctor list page is the `DoctorsPage` component in the web app."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C2
    text: "The patient list count is announced to screen readers with `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C3
    text: "The patient list count is styled with `className=\"muted\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C4
    text: "The patient list count text is `'1 patient'` when the total is 1, otherwise the total followed by patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C5
    text: "The web app loads the doctor list rows through `doctorsWithToday`."
    cites: ["sample-system:web/src/api/client.ts#L60"]
  - id: C6
    text: "List responses already carry a `total` of all matching rows next to items, page and page_size."
    cites: ["context/conventions.md#lists"]
  - id: C7
    text: "Lists show `20 per page`."
    cites: ["context/conventions.md#lists"]
  - id: C8
    text: "The doctor list endpoint is implemented in `api/src/routes/doctors.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C9
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C10
    text: "The engineer chose to `Plan on main as written` at the pinned commit, although another branch already adds the same count."
    cites: ["runs/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ide-answers.md#a-01"]
  - id: C11
    text: "The patient list already shows a total such as `12 patients`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L17"]
  - id: C12
    text: "The web workspace is a module rooted at `web/package.json`."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Total of matching doctors above the table
    type: functional
    status: known
    statement: "Above the doctor table, the page shows the `total` number of doctors that match the current search and filters, counted over all pages, not only the current page."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L20-L21"]
  - id: REQ-2
    title: Singular label for one doctor
    type: functional
    status: known
    statement: "When the total is 1, the text is exactly `1 doctor`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L22"]
  - id: REQ-3
    title: Plural label for any other total
    type: functional
    status: known
    statement: "When the total is not 1, the text is `<total> doctors`, for example `25 doctors` or `0 doctors`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L22-L23"]
  - id: REQ-4
    title: Count follows search and filter changes
    type: functional
    status: known
    statement: "When a search or filter changes the results, the count shows the new `total`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L24"]
  - id: REQ-5
    title: Same style as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same `style` as the count on the patient list (a muted paragraph above the table)."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: REQ-6
    title: Same screen-reader announcement as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same `screen-reader announcement` as the patient list count (a polite live region), so a changed total is read out."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: REQ-7
    title: Rest of the doctor list unchanged
    type: constraint
    status: known
    statement: "The rest of the doctor list (search, filters, columns, rows, empty-list message and pagination) is `unchanged`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26"]
  - id: REQ-8
    title: No API change
    type: constraint
    status: known
    statement: "No `API` change is made; the count uses the existing total of the doctor list response."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26", "context/conventions.md#lists"]
  - id: REQ-9
    title: No database change
    type: constraint
    status: known
    statement: "No `database` change is made."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26"]
unknowns: []
questions: []
glossary:
  - term: Front-desk staff
    found: true
  - term: Doctor list
    found: false
    definition: "The Doctors page (`/doctors`) that lists doctors sorted by name, 20 per page, with a search on name or doctor code and filters for department, specialization and status (PRD DOC-2)."
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-3]
    text: "Given 25 doctors match an empty search and no filters (at 20 doctors per page, page 1 shows the 1st to 20th doctor and page 2 the 21st to 25th), when staff open the doctor list on page 1, then the text above the table reads \"25 doctors\", not the number of rows on page 1."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L16", "artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L20-L23"]
  - id: AC-2
    reqs: [REQ-1]
    text: "Given 25 doctors match an empty search and no filters, when staff go to page 2 (which shows only the 21st to 25th doctor), then the text above the table still reads \"25 doctors\", not the number of rows on page 2."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L20-L23"]
  - id: AC-3
    reqs: [REQ-2]
    text: "Given exactly one doctor matches the search (the search box holds that doctor's code), when the list loads, then the text above the table reads exactly \"1 doctor\", not \"1 doctors\"."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L22"]
  - id: AC-4
    reqs: [REQ-3]
    text: "Given no doctor matches the search, when the list loads, then the text above the table reads \"0 doctors\"."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L22-L23"]
  - id: AC-5
    reqs: [REQ-4]
    text: "Given the list shows \"25 doctors\" with no filters, when staff choose a department that exactly one doctor belongs to, then the text changes to \"1 doctor\" without a page reload."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L24"]
  - id: AC-6
    reqs: [REQ-4]
    text: "Given a search that no doctor matches shows \"0 doctors\", when staff clear the search box, then the text changes back to \"25 doctors\"."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L24"]
  - id: AC-7
    reqs: [REQ-5]
    text: "Given the doctor list and the patient list are both loaded, when a tester inspects the count element on each, then on both it is a paragraph with the class `muted` placed directly before the table."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: AC-8
    reqs: [REQ-6]
    text: "Given the doctor list is loaded, when a tester inspects the count element, then it carries `aria-live=\"polite\"` like the patient list count, so a screen reader announces a changed total."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: AC-9
    reqs: [REQ-7]
    text: "Given 25 doctors match, when the list loads on page 1, then the search box, filters, table columns, the 20 rows sorted by name and the pagination (\"Page 1 of 2\", as 25 at 20 doctors per page fills two pages) are the same as before the change."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L16", "artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26"]
  - id: AC-10
    reqs: [REQ-7]
    text: "Given no doctor matches, when the list loads, then the existing empty-list message and the pagination still appear below the table as before the change, alongside the new \"0 doctors\" text."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26"]
  - id: AC-11
    reqs: [REQ-8]
    text: "Given the change is applied, when the doctor list loads, then the browser sends the same `GET /api/doctors` request as before (one per search or filter change, no new request for the count) and the diff contains no file under `api/`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26", "context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: AC-12
    reqs: [REQ-9]
    text: "Given the change is applied, when a reviewer inspects the diff, then it contains no file under `db/` and no new migration."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ticket.md#L26"]
components:
  - id: CO-1
    name: Doctor list count (DoctorsPage)
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10]
    trade_off: "Add the count paragraph inline in `DoctorsPage`, copying the patient list markup, rather than extracting a shared count component: smallest diff and identical to neighbouring code, at the cost of one duplicated ternary."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "sample-system:web/src/pages/PatientsPage.tsx#L54", "runs/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ide-answers.md#a-01"]
  - id: CO-2
    name: Doctor list API (GET /api/doctors)
    module: module:sample-system:api
    change: existing
    serves: [REQ-1, REQ-8, AC-11]
    trade_off: "Reuse the `total` the list response already returns instead of a count endpoint: no API change and no extra request."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/conventions.md#lists"]
  - id: CO-3
    name: Database schema
    module: module:sample-system:db
    change: existing
    serves: [REQ-9, AC-12]
    trade_off: "Nothing to change: the total is already computed for pagination."
    cites: ["context/generated/module-map.json#module:sample-system:db"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: existing
    component: CO-2
    serves: [REQ-1, REQ-8, AC-1, AC-2, AC-11]
    trade_off: "Existing contract used as is; the page reads `total` from it."
    fields:
      - {name: total, type: integer, nullable: false, format: "count of doctors matching the search and filters over all pages", example: 25, status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/conventions.md#lists"]
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Plan on main as written (proposed default)"
    decides: [CO-1, C10]
---
# Change plan: HMS-46

## Summary
Front-desk staff want the doctor list to show how many doctors match the current search and filters, counted over all pages, like the patient list already does ("12 patients"). The text is "1 doctor" for a total of 1 and "<total> doctors" otherwise, it updates when a search or filter changes, and it has the same style and screen-reader announcement as the patient list count. The change is web-only: the doctor list response already carries `total`, and the ticket forbids API and database changes. The main risk is overlap: the product checkout's HMS-45 branch already adds the same count. Per A-01 this plan targets the pinned main commit, so whichever pull request merges second will conflict on `DoctorsPage`.

## Requirements
- REQ-1 Total of matching doctors above the table (known): above the doctor table, the page shows the total number of doctors that match the current search and filters, counted over all pages.
- REQ-2 Singular label for one doctor (known): when the total is 1, the text is exactly "1 doctor".
- REQ-3 Plural label for any other total (known): otherwise the text is "<total> doctors", for example "25 doctors" or "0 doctors".
- REQ-4 Count follows search and filter changes (known): when a search or filter changes the results, the count shows the new total.
- REQ-5 Same style as the patient list count (known): a muted paragraph above the table.
- REQ-6 Same screen-reader announcement as the patient list count (known): a polite live region, so a changed total is read out.
- REQ-7 Rest of the doctor list unchanged (known): search, filters, columns, rows, empty-list message and pagination stay as they are.
- REQ-8 No API change (known): the count uses the existing total of the doctor list response.
- REQ-9 No database change (known).

## Known
- REQ-1: ticket acceptance criterion 1 (ticket.md#L20-L21).
- REQ-2, REQ-3: ticket acceptance criterion 2 (ticket.md#L22-L23).
- REQ-4: ticket acceptance criterion 3 (ticket.md#L24).
- REQ-5, REQ-6: ticket acceptance criterion 4 (ticket.md#L25); the patient list count is a `muted` paragraph with `aria-live="polite"` (C2, C3).
- REQ-7, REQ-8, REQ-9: ticket acceptance criterion 5 (ticket.md#L26); list responses already include `total` (C6).

## Assumed
None.

## Unknown
None.

## Open questions
No open questions.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): the checkout's HMS-45 branch already adds the same doctor count and has an open pull request. How should HMS-46 go ahead? Answer: "Plan on main as written (proposed default)". Decides CO-1 and C10. No mismatch with the ticket, baseline or inputs.

Glossary follow-ups:
- Doctor list: the Doctors page (`/doctors`) that lists doctors sorted by name, 20 per page, with a search on name or doctor code and filters for department, specialization and status (PRD DOC-2). Proposed for the context owner.

## Out of scope
- Reconciling with the HMS-45 branch, which already adds the same count. Per A-01 this plan is built on the pinned main commit. Merging or closing the overlapping pull request is for the reviewers.
- Changes to the patient list count or the dashboard doctor tile: the ticket only asks for the doctor list.
- Number grouping of large totals (for example thousands separators): the patient list prints the raw total (C4), and REQ-5 asks for the same style.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given 25 doctors match an empty search and no filters (at 20 doctors per page, page 1 shows the 1st to 20th doctor and page 2 the 21st to 25th), when staff open the doctor list on page 1, then the text above the table reads "25 doctors", not the number of rows on page 1.
- AC-2 (REQ-1): Given 25 doctors match an empty search and no filters, when staff go to page 2 (which shows only the 21st to 25th doctor), then the text above the table still reads "25 doctors", not the number of rows on page 2.
- AC-3 (REQ-2): Given exactly one doctor matches the search (the search box holds that doctor's code), when the list loads, then the text above the table reads exactly "1 doctor", not "1 doctors".
- AC-4 (REQ-3): Given no doctor matches the search, when the list loads, then the text above the table reads "0 doctors".
- AC-5 (REQ-4): Given the list shows "25 doctors" with no filters, when staff choose a department that exactly one doctor belongs to, then the text changes to "1 doctor" without a page reload.
- AC-6 (REQ-4): Given a search that no doctor matches shows "0 doctors", when staff clear the search box, then the text changes back to "25 doctors".
- AC-7 (REQ-5): Given the doctor list and the patient list are both loaded, when a tester inspects the count element on each, then on both it is a paragraph with the class `muted` placed directly before the table.
- AC-8 (REQ-6): Given the doctor list is loaded, when a tester inspects the count element, then it carries `aria-live="polite"` like the patient list count, so a screen reader announces a changed total.
- AC-9 (REQ-7): Given 25 doctors match, when the list loads on page 1, then the search box, filters, table columns, the 20 rows sorted by name and the pagination ("Page 1 of 2", as 25 at 20 doctors per page fills two pages) are the same as before the change.
- AC-10 (REQ-7): Given no doctor matches, when the list loads, then the existing empty-list message and the pagination still appear below the table as before the change, alongside the new "0 doctors" text.
- AC-11 (REQ-8): Given the change is applied, when the doctor list loads, then the browser sends the same `GET /api/doctors` request as before (one per search or filter change, no new request for the count) and the diff contains no file under `api/`.
- AC-12 (REQ-9): Given the change is applied, when a reviewer inspects the diff, then it contains no file under `db/` and no new migration.

## Overview
The doctor list page (`DoctorsPage`, C1) already loads its rows with `doctorsWithToday` (C5), and the response carries `total`, the count of all matching rows (C6). The change adds one paragraph above the doctor table that renders "1 doctor" or "<total> doctors" from that total. It is a copy of the patient list markup: a `muted` paragraph with `aria-live="polite"` (C2, C3, C4). Because the page reloads the list whenever the search or a filter changes, the count follows the results without new code. Trade-off: inline markup instead of a shared count component. That keeps the diff smallest and matches neighbouring code, at the cost of one duplicated ternary. No API or database change is needed (C8, C9). Per A-01 the change is planned against the pinned main commit (C10).

## Components
- CO-1 Doctor list count (DoctorsPage), module web, changed: serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10.
- CO-2 Doctor list API (GET /api/doctors), module api, existing: serves REQ-1, REQ-8, AC-11.
- CO-3 Database schema, module db, existing: serves REQ-9, AC-12.

Endpoints:
- GET /api/doctors — existing (EP-1, component CO-2; serves REQ-1, REQ-8, AC-1, AC-2, AC-11). Fields: `total` (integer, not nullable, count of doctors matching the search and filters over all pages, example 25, known).
