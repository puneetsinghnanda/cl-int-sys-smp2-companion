---
schema: design.v1
run_id: run_01M8RGZEH0YN59RJT00G8BZC9Z
step: design
attempt: 1
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/split.md
    sha256: 1f38d402c4412bf033b45a421061313542e5bf7db7d2e48c4bb9a003f1fa41c7
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/req.md
    sha256: 0944e480c7827c4d0c6884639b130073d830e5b74c792ee623fd338563d295f2
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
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
    text: "The doctor list page is the component `DoctorsPage` in web/src/pages/DoctorsPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C2
    text: "The doctor list page belongs to the `web` module."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
  - id: C3
    text: "The doctor list already exists as `GET` /api/doctors, served by api/src/routes/doctors.ts."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C4
    text: "List responses answer `{ items, page, page_size, total }`, so the matching total is already returned."
    cites: ["context/conventions.md#lists"]
  - id: C5
    text: "The web client loads the doctor list with `doctorsWithToday`, typed as a page of DoctorListRow."
    cites: ["sample-system:web/src/api/client.ts#L60"]
  - id: C6
    text: "The doctor list page already reads `list.data.total` for its pagination."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]
  - id: C7
    text: "The doctor table starts at `<table>` directly inside the loaded-data fragment, which is where the count goes."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L65"]
  - id: C8
    text: "The loaded-data fragment of the doctor list opens with `{list.data && (`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L63"]
  - id: C9
    text: "The patient list count element is `<p className=\"muted\" aria-live=\"polite\">`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C10
    text: "The patient list count text is `list.data.total === 1 ? '1 patient'` and otherwise the total followed by patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C11
    text: "`useAsync` reruns the load when the key changes and ignores results that arrive after a newer request."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L9"]
  - id: C12
    text: "On a failed load the hook sets `data: undefined`, so nothing inside the loaded-data fragment renders."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L19"]
  - id: C13
    text: "The doctor list reloads with `params.toString()` as its key, so every search, filter or page change refetches."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]
  - id: C14
    text: "Changing any filter other than the page drops `next.delete('page')`, returning to the first page."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]
  - id: C15
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C16
    text: "The patient list page is the component `PatientsPage`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [CO-1, CO-2, CO-3, CO-4, EP-1, S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: DoctorsPage (web/src/pages/DoctorsPage.tsx)
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "sample-system:web/src/pages/DoctorsPage.tsx#L65"]
  - id: CO-2
    name: api.doctorsWithToday (web/src/api/client.ts)
    module: module:sample-system:web
    change: existing
    cites: ["sample-system:web/src/api/client.ts#L60"]
  - id: CO-3
    name: useAsync (web/src/hooks/useAsync.ts)
    module: module:sample-system:web
    change: existing
    cites: ["sample-system:web/src/hooks/useAsync.ts#L9"]
  - id: CO-4
    name: PatientsPage count (web/src/pages/PatientsPage.tsx), reference pattern only
    module: module:sample-system:web
    change: existing
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: existing
    fields:
      - {name: total, type: integer, nullable: false, format: "count of all doctors matching q, departmentId, specializationId and status, over all pages", example: 25, status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "context/conventions.md#lists"]
answers: []
---
# Design: HMS-41

## Overview
The only change is in the web app: `DoctorsPage` (CO-1) renders a count paragraph above the doctor table, using the `total` that `GET /api/doctors` (EP-1) already returns and that the page already passes to its pagination (C4, C6). No API, repository or database change is made (REQ-8, REQ-9), and the web app keeps talking to the API only through `web/src/api/client.ts` (C15).

Placement and markup: inside the existing `{list.data && (` fragment (C8), immediately before `<table>` (C7), add
`<p className="muted" aria-live="polite">{list.data.total === 1 ? '1 doctor' : `${list.data.total} doctors`}</p>`,
mirroring the patient list element and wording (C9, C10). This gives S-1 (total over all pages, 1 doctor, 0 doctors), and because the paragraph sits inside the loaded-data fragment it is absent during the first load and after a failed load, as the user confirmed (A-01 in runs/run_01M8RGZEH0YN59RJT00G8BZC9Z/ide-answers.md#a-01; C12).

S-2 needs no new logic: every search, filter or page change changes the `useAsync` key and refetches (C13, C11); stale responses are ignored (C11), and a non-page change resets to the first page (C14). The paragraph then shows the new `total`. S-3 is met by reusing the exact class and `aria-live` value of the patient count (C9). S-4 is met because the table, filters, Today link, empty message and pagination are untouched and the endpoint is existing.

Trade-offs:
- Inline the paragraph in `DoctorsPage` rather than extract a shared count component: smallest diff and leaves `PatientsPage` untouched (REQ-7 scope), at the cost of two copies of a one-line pattern.
- Keep the count inside the `list.data` fragment rather than show it while refetching with old data: matches the patient list and A-01; `useAsync` keeps the old data during a refetch, so the old count stays visible until the new response lands, the same as the patient list today.
- Use the raw integer `total` with no locale grouping: matches the patient list text (C10); a total of 1000 or more would print without separators on both lists.

## Components
- CO-1 `DoctorsPage` (web/src/pages/DoctorsPage.tsx), module web: **changed**. Adds the count paragraph before the table. Serves S-1, S-2, S-3, S-4.
- CO-2 `api.doctorsWithToday` (web/src/api/client.ts), module web: **existing**. Already returns the page with `total` (C5).
- CO-3 `useAsync` (web/src/hooks/useAsync.ts), module web: **existing**. Refetch on key change, stale-response guard, data cleared on error (C11, C12).
- CO-4 `PatientsPage` count (web/src/pages/PatientsPage.tsx), module web: **existing**, reference pattern only; not edited (C9, C10, C16).
- EP-1 `GET /api/doctors`: **existing**. Field used: `total` (integer, not nullable, count of all doctors matching q, departmentId, specializationId and status over all pages, example 25, known from C4). No field is added or changed.

Story mapping:
- S-1 (count above the table, wording, load and error): CO-1, CO-3, EP-1.
- S-2 (count follows search and filters): CO-1, CO-2, CO-3, EP-1.
- S-3 (same style and announcement as the patient count): CO-1, CO-4.
- S-4 (rest of the list, API and database unchanged): CO-1 (only the paragraph added), EP-1 existing.

## Known
- CO-1: file and component proven by the module-map symbol (C1) in module web (C2); insertion point proven by C7 and C8.
- CO-2: `doctorsWithToday` declaration at client.ts line 60 (C5).
- CO-3: `useAsync` declaration and behaviour (C11, C12).
- CO-4: `PatientsPage` symbol and count element (C9, C10, C16).
- EP-1: route in the api inventory (C3) and list response shape with `total` (C4).
- S-1, S-2, S-3, S-4: each served by the components listed in the story mapping.

## Assumed
None.

## Unknown
None.

## Open questions
None. Every file and type location is proven by the module map or the product code, and no contract changes, so nothing was put to the user in this step.

Answered in the IDE: none in this step. The earlier answer A-01 (count only once the list has loaded) is reused for S-1 and cited above.
