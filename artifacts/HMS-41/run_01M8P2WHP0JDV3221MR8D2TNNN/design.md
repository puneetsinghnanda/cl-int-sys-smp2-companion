---
schema: design.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
step: design
attempt: 1
skill: design@1.10.0
inputs:
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/split.md
  sha256: be06086fbee785ad065e91dfd1640b36eeaeb92e89d6f9535ccc1924cedd9147
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/req.md
  sha256: 727a542b9c8cc438e947524f9e951be2bb553c5544f095544a1c399e032c5042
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
  text: "The patient page is rendered by `PatientDetailPage`."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientDetailPage.tsx:PatientDetailPage"]
- id: C2
  text: "`PatientDetailPage` is declared in web/src/pages/PatientDetailPage.tsx."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L14"]
- id: C3
  text: "The patient page details list has a `Date of birth` row today."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L49"]
- id: C4
  text: "The patient page already imports helpers from `../lib/format`."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L9"]
- id: C5
  text: "The app formats an instant as date and time with `dateTime`, which takes the time zone."
  cites: ["sample-system:web/src/lib/format.ts#L21"]
- id: C6
  text: "`dateTime` formats with the `en-IN` locale, 2-digit day, short month, year and 24-hour time."
  cites: ["sample-system:web/src/lib/format.ts#L22-L23"]
- id: C7
  text: "`useSettings` returns the hospital settings, including the time zone for every date shown."
  cites: ["sample-system:web/src/hooks/useSettings.tsx#L12"]
- id: C8
  text: "The settings default to time zone `Asia/Kolkata` until the API answers."
  cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]
- id: C9
  text: "The settings endpoint returns the hospital `timeZone`."
  cites: ["sample-system:api/src/routes/health.ts#L21"]
- id: C10
  text: "The patient API builds `registeredAt` from the record's created_at as an ISO instant."
  cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
- id: C11
  text: "The web patient type already has `registeredAt: string`."
  cites: ["sample-system:web/src/api/types.ts#L86"]
- id: C12
  text: "The patient detail endpoint is served from `api/src/routes/patients.ts`."
  cites: ["context/generated/api-inventory.json#http:GET:/api/patients/:id"]
- id: C13
  text: "The web app talks to the API only through `web/src/api/client.ts`."
  cites: ["context/architecture.md#components"]
- id: C14
  text: "Instants are stored in UTC and shown in the hospital time zone `HOSPITAL_TZ`."
  cites: ["context/architecture.md#time-and-slots"]
- id: C15
  text: "The appointment table takes its `timeZone` from useSettings to format times."
  cites: ["sample-system:web/src/components/AppointmentTable.tsx#L14"]
- id: C16
  text: "Registered on shows the record creation time, as decided in `A-01`."
  cites: ["runs/run_01M8P2WHP0JDV3221MR8D2TNNN/ide-answers.md#a-01"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, EP-1, EP-2]
assumed: []
unknown: []
questions: []
components:
- id: CO-1
  name: PatientDetailPage (patient page, PAT-3)
  module: module:sample-system:web
  change: changed
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientDetailPage.tsx:PatientDetailPage", "sample-system:web/src/pages/PatientDetailPage.tsx#L49"]
- id: CO-2
  name: dateTime format helper (web/src/lib/format.ts)
  module: module:sample-system:web
  change: existing
  cites: ["sample-system:web/src/lib/format.ts#L21"]
- id: CO-3
  name: useSettings hook (web/src/hooks/useSettings.tsx)
  module: module:sample-system:web
  change: existing
  cites: ["sample-system:web/src/hooks/useSettings.tsx#L12"]
- id: CO-4
  name: Patient repository mapping of registeredAt (api/src/repositories/patientRepo.ts)
  module: module:sample-system:api
  change: existing
  cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
- id: CO-5
  name: Web patient type PatientSummary.registeredAt (web/src/api/types.ts)
  module: module:sample-system:web
  change: existing
  cites: ["sample-system:web/src/api/types.ts#L86"]
endpoints:
- id: EP-1
  method: GET
  path: /api/patients/:id
  change: existing
  fields: []
  cites: ["context/generated/api-inventory.json#http:GET:/api/patients/:id"]
- id: EP-2
  method: GET
  path: /api/settings
  change: existing
  fields: []
  cites: ["sample-system:api/src/routes/health.ts#L21"]
answers: []
---
# Design: HMS-41

## Overview
HMS-41 is a web-only change to one component. CO-1 `PatientDetailPage` gets a new
`<dt>Registered on</dt><dd>…</dd>` pair placed directly after the Date of birth pair (S-1 AC1).
The value is `dateTime(p.registeredAt, timeZone)`, where `p.registeredAt` is the existing field
(CO-4, CO-5; record creation time per A-01) and `timeZone` comes from CO-3 `useSettings()`. CO-2
`dateTime` already prints the app's appointment-time format (`01 Oct 2026, 10:00` for
`2026-10-01T04:30:00Z` in Asia/Kolkata), and because it formats in the given time zone, an instant
just after hospital midnight shows the hospital's day whatever the browser zone (S-1 AC2, AC3). The
row is shown for every patient, Active or Inactive (S-1 AC4).

Nothing else changes: EP-1 and EP-2 are used as they are, no API, repository, type, list, form or
other page is touched (S-2, S-3), so no medical history or contact details reach any other page.

Trade-offs:
- Format on the client with `dateTime`, not a new pre-formatted API field: keeps the API unchanged
  (REQ-8) and reuses the exact appointment-time format; costs nothing since the field is already sent.
- Take the zone from `useSettings` rather than hard-coding Asia/Kolkata: follows how the appointment
  table formats times (C15) and keeps `HOSPITAL_TZ` configurable; until settings load, the hook's
  default is Asia/Kolkata (C8).
- No null handling: `registeredAt` is a non-null string in the web type (C11), built from
  created_at for every patient (C10).

Story mapping:
- S-1 (Registered on row) → CO-1 changed, using CO-2, CO-3, CO-4, CO-5, EP-1, EP-2.
- S-2 (API, list, form, rest of page unchanged) → served by CO-1 adding only the new row; EP-1,
  CO-4 and CO-5 stay as they are.
- S-3 (no medical history or contact details elsewhere) → no component outside CO-1 changes.

## Components
- CO-1 PatientDetailPage, web: changed. Adds the "Registered on" row after Date of birth, value
  `dateTime(p.registeredAt, timeZone)` with `timeZone` from `useSettings()`; imports `dateTime`
  alongside the existing format import and `useSettings` from `../hooks/useSettings`.
- CO-2 dateTime helper, web: existing. Used unchanged.
- CO-3 useSettings hook, web: existing. Used unchanged.
- CO-4 patient repository registeredAt mapping, api: existing. Unchanged.
- CO-5 web PatientSummary.registeredAt type, web: existing. Unchanged.
- EP-1 GET /api/patients/:id: existing. No new or changed fields; already returns `registeredAt`.
- EP-2 GET /api/settings: existing. No new or changed fields; supplies `timeZone`.

## Known
- CO-1: the component and its Date of birth row are found in the module map and the code (C1, C2, C3).
- CO-2: the helper and its format are read from the code (C5, C6).
- CO-3: the hook and its time-zone default are read from the code (C7, C8).
- CO-4: the API's `registeredAt` mapping is read from the code (C10).
- CO-5: the web type field is read from the code (C11).
- EP-1: listed in the api inventory (C12).
- EP-2: read from the settings route (C9).

## Assumed
None.

## Unknown
None.

## Open questions
None open. No new contract choice or unproven location; the only decision (what "registered"
means) was answered in the req step as A-01.
