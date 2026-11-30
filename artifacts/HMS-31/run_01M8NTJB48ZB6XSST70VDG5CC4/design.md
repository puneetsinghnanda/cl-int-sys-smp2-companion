---
schema: design.v1
run_id: run_01M8NTJB48ZB6XSST70VDG5CC4
step: design
attempt: 1
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/split.md
    sha256: 79c499e05464b0f088dd90641e0fd6e4ba1381e0d32474578af672936a8a9c7d
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/req.md
    sha256: 172ec3c879a1cc207c36c19e0e63b706b45a5a73930508d1302c76f09a10584a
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
    text: "The appointment page's data comes from GET /api/appointments/:id, declared in `api/src/routes/appointments.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id"]
  - id: C2
    text: "The route answers with `services.appointments.get`, which returns the repository's detail."
    cites: ["sample-system:api/src/routes/appointments.ts#L30"]
  - id: C3
    text: "The service's get returns the repository's `detail(id)` or a 404."
    cites: ["sample-system:api/src/services/appointmentService.ts#L55"]
  - id: C4
    text: "The repository's detail builds the response from `toSummary(row)` plus reason, cancellation reason and history."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L110"]
  - id: C5
    text: "`SUMMARY_SELECT` joins only doctor and patient names and is shared by list, detail and the doctor repository."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L21"]
  - id: C6
    text: "The doctor repository imports `SUMMARY_SELECT` from the appointment repository."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L3"]
  - id: C7
    text: "The appointment's `doctor` object holds only id, code and fullName."
    cites: ["sample-system:api/src/types.ts#L53"]
  - id: C8
    text: "The API type `AppointmentDetail` is declared in api/src/types.ts."
    cites: ["sample-system:api/src/types.ts#L128"]
  - id: C9
    text: "The web mirror type `AppointmentDetail` is declared in web/src/api/types.ts."
    cites: ["sample-system:web/src/api/types.ts#L114"]
  - id: C10
    text: "The doctor summary type names the field `specialization: { id: number; name: string; status: RecordStatus }`."
    cites: ["sample-system:api/src/types.ts#L36"]
  - id: C11
    text: "The doctor summary type names the field `department: { id: number; name: string; status: RecordStatus }`."
    cites: ["sample-system:api/src/types.ts#L37"]
  - id: C12
    text: "The doctor summary type carries the fee as `feePaise: number`."
    cites: ["sample-system:api/src/types.ts#L40"]
  - id: C13
    text: "The doctor repository reads specialization and department by joining `specialization s ON s.id = d.specialization_id`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L27"]
  - id: C14
    text: "The doctor repository reads the department by joining `department dp ON dp.id = d.department_id`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L28"]
  - id: C15
    text: "The doctor's fee column is `fee_paise`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L25"]
  - id: C16
    text: "`RecordStatus` is `'ACTIVE' | 'INACTIVE'`."
    cites: ["sample-system:api/src/types.ts#L1"]
  - id: C17
    text: "The appointment page renders the Doctor row from `a.doctor.fullName`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L59"]
  - id: C18
    text: "The web fee helper `rupees` prints ₹ with en-IN grouping and two decimals."
    cites: ["sample-system:web/src/lib/format.ts#L11"]
  - id: C19
    text: "The doctor page appends `' (Inactive)'` when the specialization status is INACTIVE."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C20
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C21
    text: "Fees are stored and sent as integer `paise`."
    cites: ["context/glossary.md#paise"]
  - id: C22
    text: "The appointment detail's `doctor` is widened with specialization, department and feePaise, decided in the IDE."
    cites: ["runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-03"]
  - id: C23
    text: "Logs never carry `contact details` or medical history."
    cites: ["context/conventions.md#logging-and-data"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [CO-1, CO-2, CO-3, CO-4, EP-1, S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: "AppointmentRepo.detail (api/src/repositories/appointmentRepo.ts)"
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L91", "sample-system:api/src/repositories/appointmentRepo.ts#L110", "runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-03"]
  - id: CO-2
    name: "AppointmentDetail type (api/src/types.ts)"
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/types.ts#L128", "runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-03"]
  - id: CO-3
    name: "AppointmentDetail mirror type (web/src/api/types.ts)"
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/api/types.ts#L114", "runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-03"]
  - id: CO-4
    name: "AppointmentDetailPage (web/src/pages/AppointmentDetailPage.tsx)"
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L22", "sample-system:web/src/pages/AppointmentDetailPage.tsx#L59"]
  - id: CO-5
    name: "rupees helper (web/src/lib/format.ts)"
    module: module:sample-system:web
    change: existing
    cites: ["sample-system:web/src/lib/format.ts#L10"]
  - id: CO-6
    name: "API client appointment call (web/src/api/client.ts)"
    module: module:sample-system:web
    change: existing
    cites: ["context/architecture.md#components"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/appointments/:id
    change: changed
    fields:
      - {name: doctor.specialization.id, type: integer, nullable: false, format: "row id", example: 3, status: known}
      - {name: doctor.specialization.name, type: string, nullable: false, format: "display name", example: "Cardiology", status: known}
      - {name: doctor.specialization.status, type: string, nullable: false, format: "enum ACTIVE | INACTIVE", example: "INACTIVE", status: known}
      - {name: doctor.department.id, type: integer, nullable: false, format: "row id", example: 2, status: known}
      - {name: doctor.department.name, type: string, nullable: false, format: "display name", example: "Outpatients", status: known}
      - {name: doctor.department.status, type: string, nullable: false, format: "enum ACTIVE | INACTIVE", example: "ACTIVE", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise (INR); 15000050 = ₹1,50,000.50", example: 15000050, status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id", "runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-03"]
answers:
  - id: A-03
    kind: question
    about: Q-01
    answer: "Widen detail's doctor (proposed default)"
    decides: [CO-1, CO-2, CO-3, EP-1, C22]
---
# Design: HMS-31

## Overview
The appointment page gets its data from `GET /api/appointments/:id` (C1), through
`AppointmentService.get` (C3) and `AppointmentRepo.detail` (C4). Today the response's `doctor` holds
only id, code and fullName (C7). The change widens `doctor` in the detail response only with
`specialization`, `department` and `feePaise`, using the same names and shapes as `DoctorSummary`
(C10, C11, C12), as decided in the IDE (A-03). The page then renders three rows below "Doctor".

Main choices and trade-offs:
- Detail only, not lists: `AppointmentSummary.doctor` and `SUMMARY_SELECT` stay unchanged, because
  `SUMMARY_SELECT` is shared by the list, the detail and the doctor repository (C5, C6). Trade-off: the
  detail reads the doctor's details in one extra small query instead of a wider shared join.
- `AppointmentRepo.detail` runs its own query that joins `doctor`, `specialization` and `department`
  the way the doctor repository does (C13, C14, C15), and selects only names, statuses, ids and
  `fee_paise`. Trade-off: it duplicates a short join instead of reusing `DoctorRepo`, whose row also
  carries phone and email; selecting only the needed columns keeps contact details out (REQ-8).
- Values are read live from the doctor's row on every request, so they are the doctor's current
  details whatever the appointment's status or the doctor's status (REQ-5, REQ-6). No migration and no
  write path change; closed appointments still never change (they are only read).
- The page formats the fee with the existing `rupees` helper (C18), so it matches the doctors list
  exactly (REQ-4), and appends " (Inactive)" the way the doctor page does (C19, REQ-11, A-01).
- The Doctor row itself, the actions, the closed notice and the history are left as they are
  (REQ-7, REQ-10, REQ-12, A-02).
- The action endpoints (reschedule, cancel, complete, no-show) are unchanged in code; where they
  answer with the appointment detail they now carry the same widened `doctor`. Trade-off: a slightly
  bigger response, no separate contract to maintain.

## Components
- CO-1 `AppointmentRepo.detail` in `api/src/repositories/appointmentRepo.ts` (changed): after loading
  the row, read the doctor's specialization (id, name, status), department (id, name, status) and
  `fee_paise` by `doctor_id` and merge them into the summary's `doctor` (A-03).
- CO-2 `AppointmentDetail` in `api/src/types.ts` (changed): override `doctor` with
  `{ id; code; fullName; specialization: { id; name; status: RecordStatus }; department: { id; name;
  status: RecordStatus }; feePaise: number }` (A-03).
- CO-3 `AppointmentDetail` in `web/src/api/types.ts` (changed): the same override, mirroring CO-2 (A-03).
- CO-4 `AppointmentDetailPage` in `web/src/pages/AppointmentDetailPage.tsx` (changed): below the Doctor
  row add "Specialization", "Department" and "Consultation fee" rows; append " (Inactive)" to an
  Inactive specialization or department name; fee through `rupees`.
- CO-5 `rupees` in `web/src/lib/format.ts` (existing): reused unchanged.
- CO-6 the API client in `web/src/api/client.ts` (existing): the appointment call is unchanged; it
  returns the widened type.
- EP-1 `GET /api/appointments/:id` (changed). New fields, all non-null:
  - `doctor.specialization.id` integer row id, example 3 (known, C10).
  - `doctor.specialization.name` string, example "Cardiology" (known, C10).
  - `doctor.specialization.status` enum ACTIVE | INACTIVE, example "INACTIVE" (known, C16).
  - `doctor.department.id` integer row id, example 2 (known, C11).
  - `doctor.department.name` string, example "Outpatients" (known, C11).
  - `doctor.department.status` enum ACTIVE | INACTIVE, example "ACTIVE" (known, C16).
  - `doctor.feePaise` integer paise in INR, example 15000050, which the page shows as "₹1,50,000.50"
    (known, C12, C21). S-1 AC3 and AC4 assert the printed value exactly.
  No phone, email or patient medical history is added to the response (REQ-8, REQ-9, C23).

Stories served:
- S-1: CO-1, CO-2, CO-3, CO-4, CO-5, EP-1.
- S-2: CO-1 (live read of the doctor's row), CO-4, EP-1.
- S-3: CO-1 (statuses), CO-4.
- S-4: CO-1 (only the listed columns), CO-4 (other rows untouched), EP-1.

## Known
- CO-1: the detail is built in `AppointmentRepo.detail` (C4); file and method proven by its
  declaration line.
- CO-2: `AppointmentDetail` declared at `api/src/types.ts` (C8).
- CO-3: `AppointmentDetail` declared at `web/src/api/types.ts` (C9).
- CO-4: the page and its Doctor row exist (C17).
- EP-1: route exists in the api inventory (C1), so it is changed, not new; contract shape decided
  by A-03.
- S-1, S-2, S-3, S-4: each is served by the components listed above.

## Assumed
None

## Unknown
None

## Open questions
None open.

Answered in the IDE:
- A-03 (Q-01): Where should the specialization, department and fee go in the `GET
  /api/appointments/:id` response? Answer: "Widen detail's doctor (proposed default)". Decides CO-1,
  CO-2, CO-3, EP-1 and C22. No mismatch with the inputs.
- Earlier in this run: A-01 decided the " (Inactive)" suffix (REQ-11) and A-02 decided no marker on
  the doctor's name (REQ-12); this design follows both.
