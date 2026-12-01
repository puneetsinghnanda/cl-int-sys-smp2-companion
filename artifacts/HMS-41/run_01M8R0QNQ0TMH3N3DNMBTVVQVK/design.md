---
schema: design.v1
run_id: run_01M8R0QNQ0TMH3N3DNMBTVVQVK
step: design
attempt: 1
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/split.md
    sha256: 2921962ec485c095dcaf9637c74b097efac78076513435e86ef69a7363b5ada5
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/req.md
    sha256: fc8ba707a0793c58cb2d9456f921b68a7e7c266b77b2c9bc338a15169ea2ea64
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
    text: "The doctor list page is declared in `web/src/pages/DoctorsPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C2
    text: "The patient list page is declared in `web/src/pages/PatientsPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
  - id: C3
    text: "The patient count is a paragraph with `className=\"muted\" aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C4
    text: "The patient count text is chosen by `list.data.total === 1`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C5
    text: "The doctor table and page controls render only when `list.data` is set."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L63"]
  - id: C6
    text: "Before any data, the doctor list shows the loading message: `list.loading && !list.data`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L62"]
  - id: C7
    text: "A new load keeps the previous data: the state is spread with `loading: true`."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L15"]
  - id: C8
    text: "A failed load clears the data with `data: undefined`."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L19"]
  - id: C9
    text: "Lists answer with a `total` beside the items of one page."
    cites: ["context/conventions.md#lists"]
  - id: C10
    text: "The doctor list route exists in `api/src/routes/doctors.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C11
    text: "The page controls of the doctor list already use `list.data.total`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]
  - id: C12
    text: "The load hook is declared in `web/src/hooks/useAsync.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/hooks/useAsync.ts:useAsync"]
  - id: C13
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C14
    text: "The doctor list reloads whenever the URL parameters change: `params.toString()` is its key."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [S-1, S-2, S-3, S-4, CO-1, CO-2, CO-3, EP-1]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: DoctorsPage
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: CO-2
    name: PatientsPage
    module: module:sample-system:web
    change: existing
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
  - id: CO-3
    name: useAsync
    module: module:sample-system:web
    change: existing
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/hooks/useAsync.ts:useAsync"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: existing
    fields: []
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
answers: []
---
# Design: HMS-41

## Overview
The doctor list page gets one count line directly above its table. The line reads the `total` the
list response already carries, so it counts every matching doctor on all pages and needs no API or
database change. It is the first element inside the block that renders when `list.data` is set:

- Text: "1 doctor" when `list.data.total` is 1, otherwise the total followed by " doctors".
- Markup: a paragraph with the same class `muted` and the same `aria-live="polite"` as the patient
  list count.

How the states follow from the existing code, with no new state in the page:

- First load: `list.data` is not set, so the loading message shows and no count shows (S-3 AC5).
- Search or filter change: the URL parameters change, so the list reloads; the previous data, and so
  the previous count, stays until the new total arrives (S-3 AC1, AC2; S-2).
- Failure, first or later: the failed load clears the data, so the error shows and no count shows
  (S-3 AC3, AC4).
- No match: the count reads "0 doctors" and the empty-list message below the table stays (S-1 AC4,
  S-4 AC4).

Trade-offs:

- The line is written in the doctor page and not extracted into a shared component: one line is
  repeated, but the patient list page stays untouched.
- The line sits inside the data block, as on the patient list, and not in an always-present live
  region: the announcement matches the patient list (REQ-6), at the cost that the region itself is
  added together with the first total.

Story coverage: S-1 by CO-1 and EP-1; S-2 by CO-1, CO-3 and EP-1; S-3 by CO-1 and CO-3; S-4 by CO-1,
with CO-2 as the reference that does not change.

## Components
- CO-1 DoctorsPage (module:sample-system:web), changed: add the count line above the table in
  `web/src/pages/DoctorsPage.tsx`; search, filters, columns, rows, empty-list message and page
  controls stay as they are.
- CO-2 PatientsPage (module:sample-system:web), existing: the reference for the text rule, style and
  announcement; not edited.
- CO-3 useAsync (module:sample-system:web), existing: keeps the previous data while loading and clears
  it on failure; not edited.
- EP-1 GET /api/doctors, existing: no new or changed fields; the page reads `total`, which lists
  already return.

## Known
- S-1: the total and its text come from the list response `total`.
- S-2: the list reloads on every search or filter change, so the count follows.
- S-3: loading and failure follow from how `useAsync` keeps and clears data.
- S-4: the style and announcement copy the patient list count; no other file of the page, API or
  database changes.
- CO-1: the only component changed; its declaration is in the module map.
- CO-2: existing; its count line is the reference.
- CO-3: existing; its behaviour gives the loading and failure states.
- EP-1: existing in the api inventory.

## Assumed
None

## Unknown
None

## Open questions
None. No question was put to the user in this step: every choice is fixed by the stories or the
existing code.
