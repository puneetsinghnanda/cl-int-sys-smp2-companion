---
schema: design.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
step: design
attempt: 1
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/split.md
    sha256: 490a4a4869b22b24cf30048778ff26f321b7805bf549411ebec627234bc4ebe2
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md
    sha256: 4ee87faf04c058dab019f4cd16988907b94fab9231c5fa12de8545fc93349dba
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
    text: "The Settings page is the web route `/settings`."
    cites: ["context/generated/api-inventory.json#ui:/settings"]
  - id: C2
    text: "The doctor list is the web route `/doctors`."
    cites: ["context/generated/api-inventory.json#ui:/doctors"]
  - id: C3
    text: "The Settings page's department and specialization tables are rendered by `RefList`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:RefList"]
  - id: C4
    text: "`SettingsPage` is declared in web/src/pages/SettingsPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:SettingsPage"]
  - id: C5
    text: "The doctor list page is `DoctorsPage` in web/src/pages/DoctorsPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C6
    text: "The web client has a `query` helper that builds a URL query string."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:query"]
  - id: C7
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C8
    text: "GET /api/departments exists in `api/src/routes/departments.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/departments"]
  - id: C9
    text: "GET /api/specializations exists in `api/src/routes/specializations.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/specializations"]
  - id: C10
    text: "GET /api/doctors exists in `api/src/routes/doctors.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C11
    text: "The web type for a department or specialization row is `RefEntry`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:RefEntry"]
  - id: C12
    text: "The doctor list reads its department filter from the URL parameter `departmentId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L19-L25"]
  - id: C13
    text: "The doctor list reads its specialization filter from the URL parameter `specializationId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L19-L25"]
  - id: C14
    text: "With no status parameter the doctor list's status filter shows `Any status`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L55-L59"]
  - id: C15
    text: "`RefEntry` carries the Settings count as `doctorCount`."
    cites: ["sample-system:web/src/api/types.ts#L17-L23"]
  - id: C16
    text: "Lists answer `20 per page`."
    cites: ["context/conventions.md#lists"]
  - id: C17
    text: "The doctor list already renders in-app links with `Link` from react-router-dom."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L1"]
  - id: C18
    text: "Departments and specializations are loaded with `references` in the API client."
    cites: ["sample-system:web/src/api/client.ts#L51"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, EP-1, EP-2, EP-3]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: "RefList Doctors cell (Settings page)"
    module: module:sample-system:web
    change: changed
    cites:
      - "context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:RefList"
  - id: CO-2
    name: "doctorsLinkLabel helper in web/src/pages/SettingsPage.tsx"
    module: module:sample-system:web
    change: new
    cites:
      - "context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:SettingsPage"
  - id: CO-3
    name: "DOCTOR_FILTER map (list kind to doctor list URL parameter) in web/src/pages/SettingsPage.tsx"
    module: module:sample-system:web
    change: new
    cites:
      - "context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:SettingsPage"
      - "sample-system:web/src/pages/DoctorsPage.tsx#L19-L25"
  - id: CO-4
    name: "DoctorsPage (doctor list)"
    module: module:sample-system:web
    change: existing
    cites:
      - "context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"
  - id: CO-5
    name: "query helper in web/src/api/client.ts"
    module: module:sample-system:web
    change: existing
    cites:
      - "context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:query"
  - id: CO-6
    name: "RefEntry web type"
    module: module:sample-system:web
    change: existing
    cites:
      - "context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:RefEntry"
endpoints:
  - id: EP-1
    method: GET
    path: /api/departments
    change: existing
    fields: []
    cites: ["context/generated/api-inventory.json#http:GET:/api/departments"]
  - id: EP-2
    method: GET
    path: /api/specializations
    change: existing
    fields: []
    cites: ["context/generated/api-inventory.json#http:GET:/api/specializations"]
  - id: EP-3
    method: GET
    path: /api/doctors
    change: existing
    fields: []
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
answers: []
---
# Design: HMS-29

## Overview
HMS-29 changes only the web app, and only the Settings page. In `RefList` (C3), the Doctors cell of each row becomes a react-router `Link` (C17) to the doctor list (`/doctors`, C2) when the row's `doctorCount` (C15) is above 0. For a department the link is `/doctors?departmentId=<entry id>`. For a specialization it is `/doctors?specializationId=<entry id>`. These are the URL parameters the doctor list already reads (C12, C13). The query string is built with the existing `query` helper (C6). The link sets no `status` parameter, so the doctor list's status filter stays at "Any status" (C14) and the list's total matches the Settings count. A count of 0 stays plain text. The link's `aria-label` comes from a small helper: "<count> doctors in <name>", or "1 doctor in <name>" when the count is 1.

No API, type or database change is needed. The counts come from the existing `GET /api/departments` and `GET /api/specializations` (C8, C9) through `references` (C18). The filtered list comes from the existing `GET /api/doctors` (C10). The doctor list keeps its existing paging (C16) and filters.

Trade-offs:
- The link carries the entry id, not its name. Ids survive a rename, but the URL is less readable.
- The link is client-side only and reuses the doctor list's filters. Nothing to deploy on the API, but the Settings count and the list total are computed by two different queries. S-1 AC1-AC3 and S-2 AC1-AC3 check that they match.
- The label helper and the parameter map stay local to `web/src/pages/SettingsPage.tsx`. The change is confined to one file, but the helper cannot be reused elsewhere without moving it.
- The link navigates in the same tab, as other in-app links do (C17). Staff use Back to return to Settings, and no new-tab behaviour is added.

Base: this design is written against the pinned SHA 7681f87. The run's open question runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01 (which base implement starts from) is unchanged by it.

## Components
- CO-1 RefList Doctors cell, changed (web/src/pages/SettingsPage.tsx, C3). If `doctorCount > 0`, render a `Link` to `/doctors` + `query({ [DOCTOR_FILTER[kind]]: entry.id })` with `aria-label={doctorsLinkLabel(doctorCount, entry.name)}`. Otherwise render the number as plain text. The Name, Status and actions cells are not touched (S-5).
- CO-2 doctorsLinkLabel, new (same file, C4). `(count: number, name: string) => string`, returning `${count} doctors in ${name}`, with `doctor` when count is 1. Examples: "3 doctors in Cardiology", "1 doctor in Cardiology" (S-4).
- CO-3 DOCTOR_FILTER, new (same file). `{ departments: 'departmentId', specializations: 'specializationId' }`, the doctor list's own URL parameter names (C12, C13).
- CO-4 DoctorsPage, existing (C5). Reads `departmentId`, `specializationId` and `status` from the URL and is not changed (S-6).
- CO-5 query helper, existing (C6). Omits empty values, so no `status` parameter is added.
- CO-6 RefEntry, existing (C11). Already carries `doctorCount` (C15).
- EP-1 `GET /api/departments`, existing. No field changes; fields: none.
- EP-2 `GET /api/specializations`, existing. No field changes; fields: none.
- EP-3 `GET /api/doctors`, existing. No field changes; fields: none.

Story map:
- S-1 → CO-1, CO-3, CO-4, CO-5, EP-1, EP-3
- S-2 → CO-1, CO-3, CO-4, CO-5, EP-2, EP-3
- S-3 → CO-1
- S-4 → CO-2
- S-5 → CO-1 (only the Doctors cell changes)
- S-6 → CO-4, EP-3 (unchanged)

## Known
- CO-1: `RefList` renders the Settings tables (C3); `doctorCount` is on `RefEntry` (C15).
- CO-2: a new function in a file proven by C4; the wording is fixed by REQ-7.
- CO-3: a new constant in the same file; its values are the doctor list's parameters (C12, C13).
- CO-4: the existing `DoctorsPage` (C5), unchanged.
- CO-5: the existing `query` helper (C6).
- CO-6: the existing `RefEntry` type (C11).
- EP-1, EP-2, EP-3: existing routes (C8, C9, C10), unchanged.

## Assumed
None.

## Unknown
None.

## Open questions
None new. The run's runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01 stays open for the tech lead.

Answered in the IDE: none in this step. No contract choice or file location was left open.
