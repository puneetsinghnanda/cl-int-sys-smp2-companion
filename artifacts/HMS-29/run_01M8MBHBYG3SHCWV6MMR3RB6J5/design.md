---
schema: design.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
step: design
attempt: 1
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/split.md
    sha256: cda3392ba2a60145c3d6c7105b3ffe2e73723a6b61e2ad8f2291b7b47984502a
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md
    sha256: 52801b82aad00427f5adc5cb1d2598f3a429c868a102360db811abac8616ec14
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
    text: "Each list on the Settings page is rendered by the component `RefList`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:RefList"]
  - id: C2
    text: "Today the Doctors cell renders the count as plain text `{e.doctorCount}`."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L61"]
  - id: C3
    text: "The Settings list component knows which list it renders through the type `Kind`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:Kind"]
  - id: C4
    text: "The doctor list reads its department filter from the URL parameter `departmentId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L21"]
  - id: C5
    text: "The doctor list reads its specialization filter from the URL parameter `specializationId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L22"]
  - id: C6
    text: "With no status parameter the doctor list's status filter shows `Any status`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L56"]
  - id: C7
    text: "The web app builds query strings with the helper `query`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:query"]
  - id: C8
    text: "The `query` helper leaves out empty and undefined values: `v !== ''`."
    cites: ["sample-system:web/src/api/client.ts#L42"]
  - id: C9
    text: "Each Settings entry is a `RefEntry`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:RefEntry"]
  - id: C10
    text: "Each Settings entry carries its id and `doctorCount`."
    cites: ["sample-system:web/src/api/types.ts#L22"]
  - id: C11
    text: "The Settings count counts every doctor of the entry, whatever the doctor's status: `count(*) FROM doctor d`."
    cites: ["sample-system:api/src/repositories/referenceRepo.ts#L24"]
  - id: C12
    text: "The doctor list query filters on status only when one is given: `if (f.status !== undefined)`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L90"]
  - id: C13
    text: "The reference list query has no status condition (`this.select('')`), so Inactive entries are offered in the doctor list's filters."
    cites: ["sample-system:api/src/repositories/referenceRepo.ts#L29"]
  - id: C14
    text: "In-app links use `Link` from react-router-dom."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L1"]
  - id: C15
    text: "The doctor list is the route `/doctors`."
    cites: ["sample-system:web/src/App.tsx#L26"]
  - id: C16
    text: "The doctor list page is the component `DoctorsPage`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C17
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C18
    text: "Departments are listed by `api/src/routes/departments.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/departments"]
  - id: C19
    text: "Specializations are listed by `api/src/routes/specializations.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/specializations"]
  - id: C20
    text: "Doctors are listed by `api/src/routes/doctors.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C21
    text: "For a count of 1 the accessible name is singular: `1 doctor in Cardiology`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-8", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-01"]
  - id: C22
    text: "The link opens the doctor list in the `same tab`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-11", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-02"]
  - id: C23
    text: "The web app is the module `web`."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, EP-1, EP-2, EP-3]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: "RefList Doctors cell (web/src/pages/SettingsPage.tsx)"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:RefList", "sample-system:web/src/pages/SettingsPage.tsx#L61"]
  - id: CO-2
    name: "DoctorsPage (web/src/pages/DoctorsPage.tsx)"
    module: module:sample-system:web
    change: existing
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "sample-system:web/src/pages/DoctorsPage.tsx#L21"]
  - id: CO-3
    name: "query helper (web/src/api/client.ts)"
    module: module:sample-system:web
    change: existing
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:query"]
  - id: CO-4
    name: "RefEntry type (web/src/api/types.ts)"
    module: module:sample-system:web
    change: existing
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:RefEntry"]
  - id: CO-5
    name: "ReferenceRepo doctor count (api/src/repositories/referenceRepo.ts)"
    module: module:sample-system:api
    change: existing
    cites: ["sample-system:api/src/repositories/referenceRepo.ts#L24"]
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
This is a web-only change to one component. In `RefList` (C1), the Doctors cell that today prints
`{e.doctorCount}` as plain text (C2) becomes a react-router `Link` (C14) to the doctor list route
`/doctors` (C15) whenever the count is above 0. The link target is built with the existing `query`
helper (C7): `/doctors` + `query({ departmentId: e.id })` for the departments list and
`query({ specializationId: e.id })` for the specializations list, chosen from `RefList`'s `Kind`
(C3). These are the parameter names `DoctorsPage` already reads (C4, C5). No status parameter is
sent, so the doctor list opens at `Any status` (C6) and the API applies no status filter (C12). The
Settings count already counts doctors of every status (C11), so the totals match (REQ-3, REQ-4).

No API, type, database or doctor list change is needed: the existing endpoints EP-1 to EP-3 and the
`RefEntry` fields `id` and `doctorCount` (C9, C10) carry everything. The link has no status
condition on the entry, so Active and Inactive entries behave the same (REQ-6); the doctor list
already offers Inactive entries in its filters (C13), so the filter shows the entry's name.

Trade-offs:
- Link in the existing cell, not a new column or button: keeps the table unchanged (REQ-9) at the cost of the number being a small click target.
- Accessible name via `aria-label` on the link, worded "<n> doctors in <name>" and "1 doctor in <name>" for one (C21): the name starts with the visible number, so the visible text stays part of the accessible name.
- The singular/plural wording is a small inline expression in `SettingsPage.tsx`, not a new shared helper in `web/src/lib`: one use does not justify a shared helper; move it if a second page needs it.
- Plain navigation with `Link` (same tab, C22), so Back returns to Settings; no `target` attribute.

## Components
- CO-1 RefList Doctors cell, `web/src/pages/SettingsPage.tsx`, module `web` (C23): **changed**. If `e.doctorCount > 0`, render `<Link to={"/doctors" + query({ [kind === 'departments' ? 'departmentId' : 'specializationId']: e.id })} aria-label={…}>{e.doctorCount}</Link>`; if it is 0, render `e.doctorCount` as plain text, as today. Every other cell, the actions and the Add form stay as they are.
- CO-2 DoctorsPage, `web/src/pages/DoctorsPage.tsx`: **existing**. It already reads `departmentId`, `specializationId` and `status` from the URL (C4, C5, C6). Not changed (REQ-10).
- CO-3 `query` helper, `web/src/api/client.ts`: **existing**. Drops empty values (C8), so the URL never carries an empty status.
- CO-4 `RefEntry` type, `web/src/api/types.ts`: **existing**. Supplies `id` and `doctorCount` (C10).
- CO-5 ReferenceRepo count, `api/src/repositories/referenceRepo.ts`: **existing**. Counts doctors of every status (C11).
- EP-1 `GET /api/departments`: **existing**, no field changes (C18).
- EP-2 `GET /api/specializations`: **existing**, no field changes (C19).
- EP-3 `GET /api/doctors`: **existing**, no field changes; already filters by `departmentId`, `specializationId` and, only when given, status (C12, C20).

Stories served:
- S-1 (department link, any status, Inactive entries, same tab): CO-1 with CO-2, CO-3, CO-5, EP-1, EP-3.
- S-2 (specialization link): CO-1 with CO-2, CO-3, CO-5, EP-2, EP-3.
- S-3 (0 stays plain text): CO-1.
- S-4 (accessible name): CO-1.
- S-5 (rest of Settings unchanged): CO-1 changes only the Doctors cell content.
- S-6 (doctor list unchanged): CO-2 and EP-3 are not changed.

## Known
- CO-1: changed; the component and cell are located by the `RefList` fact and the Settings page line (C1, C2).
- CO-2: existing; the URL parameters are read in `DoctorsPage` (C4, C5, C16).
- CO-3: existing; the `query` helper fact (C7, C8).
- CO-4: existing; the `RefEntry` fact and its `doctorCount` field (C9, C10).
- CO-5: existing; the count query counts all doctors (C11).
- EP-1, EP-2, EP-3: existing routes in the api inventory (C18, C19, C20); no new endpoint, so no clash.

## Assumed
None. Every file and type location is proven by a module-map fact or a product code line.

## Unknown
None.

## Open questions
None open. No contract choice or unproven location needed an IDE question; the wording and same-tab
choices were already decided in this run (C21, C22).

Answered in the IDE: none in this step.
