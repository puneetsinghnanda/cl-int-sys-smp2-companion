---
schema: design.v1
run_id: run_01M8P1T168Q555GDCGKXS5E1NJ
step: design
attempt: 2
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/split.md
    sha256: a5897a01e734f02f941f436bca27b64d0dbb8606486a21238ee639324f02b8dd
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/req.md
    sha256: 0eb87e1f3972cd94f0e7e684f1240a2653d461dd084c2da09747e183539ec606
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
resolves:
  - id: F-1
    how: "EP-2 to EP-6 now list the book, reschedule, cancel, complete and no-show responses as changed, since they return the same appointment detail."
claims:
  - id: C1
    text: "The appointment detail is served by `api/src/routes/appointments.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id"]
  - id: C2
    text: "The route returns `services.appointments.get` for the id."
    cites: ["sample-system:api/src/routes/appointments.ts#L30"]
  - id: C3
    text: "The service's get returns `new AppointmentRepo(this.db).detail(id)` or a 404."
    cites: ["sample-system:api/src/services/appointmentService.ts#L55"]
  - id: C4
    text: "The appointment's `doctor` object today holds only `fullName` besides id and code."
    cites: ["sample-system:api/src/types.ts#L53"]
  - id: C5
    text: "`AppointmentDetail` is declared in the API types."
    cites: ["sample-system:api/src/types.ts#L128"]
  - id: C6
    text: "The doctor summary already carries `specialization` as id, name and status."
    cites: ["sample-system:api/src/types.ts#L36"]
  - id: C7
    text: "The doctor summary carries the fee as `feePaise`."
    cites: ["sample-system:api/src/types.ts#L40"]
  - id: C8
    text: "The service already loads a doctor with `new DoctorRepo(tx).get(doctorId!)`."
    cites: ["sample-system:api/src/services/appointmentService.ts#L70"]
  - id: C9
    text: "The doctor query joins `JOIN specialization s ON s.id = d.specialization_id` at read time, so it returns current values."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L27"]
  - id: C10
    text: "The web mirror of the response type is `AppointmentDetail` in the web types."
    cites: ["sample-system:web/src/api/types.ts#L114"]
  - id: C11
    text: "The appointment page renders the doctor link at `<dt>Doctor</dt>`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L58"]
  - id: C12
    text: "The doctors list prints the fee with `rupees(d.feePaise)`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L84"]
  - id: C13
    text: "The doctor page marks an Inactive specialization with `' (Inactive)'`."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C14
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C15
    text: "The appointment row summary `toSummary` is shared by the appointment lists."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L83"]
  - id: C16
    text: "The response shape extends `doctor` in the appointment detail only, as decided in `a-03`."
    cites: ["runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: C17
    text: "The doctor summary also carries `phone`, which must not reach the appointment response."
    cites: ["sample-system:api/src/types.ts#L38"]
  - id: C18
    text: "An Inactive specialization or department is marked, as decided in `a-01`."
    cites: ["runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-01"]
  - id: C19
    text: "Book, reschedule, cancel, complete and no-show end with `return this.get(id);`, so they return the same appointment detail."
    cites: ["sample-system:api/src/services/appointmentService.ts#L83", "sample-system:api/src/services/appointmentService.ts#L101", "sample-system:api/src/services/appointmentService.ts#L115", "sample-system:api/src/services/appointmentService.ts#L129"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, EP-1, EP-2, EP-3, EP-4, EP-5, EP-6]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: AppointmentService.get adds the doctor's current specialization, department and fee
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/services/appointmentService.ts#L54", "sample-system:api/src/services/appointmentService.ts#L70", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: CO-2
    name: API type AppointmentDetail gets a wider doctor object (new type AppointmentDoctor)
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/types.ts#L128", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: CO-3
    name: Web type AppointmentDetail mirrors the wider doctor object
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/api/types.ts#L114", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: CO-4
    name: AppointmentDetailPage shows Specialization, Department and Consultation fee below Doctor
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L58", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-01"]
  - id: CO-5
    name: rupees fee formatter
    module: module:sample-system:web
    change: existing
    cites: ["sample-system:web/src/lib/format.ts#L10"]
  - id: CO-6
    name: DoctorRepo.get (current doctor with specialization and department joined)
    module: module:sample-system:api
    change: existing
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L22"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/appointments/:id
    change: changed
    fields:
      - {name: doctor.specialization, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "the doctor's current specialization, same shape as DoctorSummary.specialization", example: "{\"id\": 1, \"name\": \"<specialization name>\", \"status\": \"INACTIVE\"}", status: known}
      - {name: doctor.department, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "the doctor's current department, same shape as DoctorSummary.department", example: "{\"id\": 2, \"name\": \"<department name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise (1/100 rupee), the doctor's current fee", example: "150000", status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: EP-2
    method: POST
    path: /api/appointments
    change: changed
    fields:
      - {name: doctor.specialization, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 1, \"name\": \"<specialization name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.department, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 2, \"name\": \"<department name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise, same as EP-1", example: "150000", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments", "sample-system:api/src/services/appointmentService.ts#L83", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: EP-3
    method: POST
    path: /api/appointments/:id/reschedule
    change: changed
    fields:
      - {name: doctor.specialization, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 1, \"name\": \"<specialization name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.department, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 2, \"name\": \"<department name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise, same as EP-1", example: "150000", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule", "sample-system:api/src/services/appointmentService.ts#L101", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: EP-4
    method: POST
    path: /api/appointments/:id/cancel
    change: changed
    fields:
      - {name: doctor.specialization, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 1, \"name\": \"<specialization name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.department, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 2, \"name\": \"<department name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise, same as EP-1", example: "150000", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/cancel", "sample-system:api/src/services/appointmentService.ts#L115", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: EP-5
    method: POST
    path: /api/appointments/:id/complete
    change: changed
    fields:
      - {name: doctor.specialization, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 1, \"name\": \"<specialization name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.department, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 2, \"name\": \"<department name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise, same as EP-1", example: "150000", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/complete", "sample-system:api/src/services/appointmentService.ts#L129", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: EP-6
    method: POST
    path: /api/appointments/:id/no-show
    change: changed
    fields:
      - {name: doctor.specialization, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 1, \"name\": \"<specialization name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.department, type: "object {id: integer, name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same as EP-1", example: "{\"id\": 2, \"name\": \"<department name>\", \"status\": \"ACTIVE\"}", status: known}
      - {name: doctor.feePaise, type: integer, nullable: false, format: "integer paise, same as EP-1", example: "150000", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/no-show", "sample-system:api/src/services/appointmentService.ts#L129", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
answers:
  - id: A-03
    kind: question
    about: Q-01
    answer: "Extend doctor (proposed default)"
    decides: [CO-1, CO-2, CO-3, EP-1, EP-2, EP-3, EP-4, EP-5, EP-6, C16]
---
# Design: HMS-31

## Overview
The appointment page needs the doctor's specialization, department and fee. Today
`GET /api/appointments/:id` returns a `doctor` object with only id, code and full name (C4), so the
response grows. As decided in A-03, the appointment detail's `doctor` object gains `specialization`,
`department` and `feePaise`, named and shaped as in the doctor summary (C6, C7). Only the
appointment detail shape changes. Book, reschedule, cancel, complete and no-show also return that
detail through the same `get` (C19), so their responses gain the same three fields (EP-2 to EP-6).
Their route code stays as it is. The shared row mapper `toSummary` (C15) and every appointment list
stay as they are.
- Trade-off: the write responses grow by three fields. This keeps one `AppointmentDetail` type for
  every response that returns it, instead of a second, narrower detail type for the write responses.

`AppointmentService.get` (C3) loads the appointment as today. It then reads the doctor with the
existing `DoctorRepo.get` (C8), which joins specialization and department when it reads (C9). The
values are therefore always the doctor's current ones, for every appointment status and for an
Inactive doctor. The service copies only the three fields onto `doctor`, never the doctor's `phone`
or email (C17).
- Trade-off: one extra query per appointment page, in return for reusing the tested doctor SQL
  instead of a second join in `AppointmentRepo`.
- Trade-off: the fields are added only to the detail, not to `toSummary`, so lists keep their
  payload size. The cost is a separate type, `AppointmentDoctor`.

On the web, `AppointmentDetailPage` (C11) adds three `dt`/`dd` pairs right after Doctor:
- "Specialization": the name, followed by " (Inactive)" when its status is INACTIVE (A-01, C13).
- "Department": the same rule.
- "Consultation fee": `rupees(feePaise)`, the helper the doctors list uses (C12).

The doctor link, patient, reason, cancellation reason, actions and history stay as they are. The page
reads the data through the existing `api.appointment` client call (C14), and no new client call is
needed. Nothing changes in the database, the route code or the infrastructure. Only the responses of EP-1 to EP-6 change.

## Components
- CO-1 AppointmentService.get (api, changed): after `detail(id)`, load `DoctorRepo.get(doctor.id)`
  and set `doctor = { ...doctor, specialization, department, feePaise }`. Serves S-1, S-2, S-4.
- CO-2 API type AppointmentDetail (api, changed): new `AppointmentDoctor` = the summary's doctor plus
  `specialization`, `department` and `feePaise`. `AppointmentDetail.doctor` uses it. Serves S-1, S-2.
- CO-3 Web type AppointmentDetail (web, changed): mirrors CO-2. Serves S-1, S-2, S-3.
- CO-4 AppointmentDetailPage (web, changed): the three new rows below Doctor, with the Inactive
  marker. Serves S-1, S-2, S-3, S-4.
- CO-5 rupees (web, existing): formats the fee as ₹ with en-IN grouping and two decimals. Serves S-1.
- CO-6 DoctorRepo.get (api, existing): the current doctor row. Serves S-2.
- EP-1 GET /api/appointments/:id (changed). New fields:
  - `doctor.specialization`: object {id, name, status}, not null. Example
    `{"id": 1, "name": "<specialization name>", "status": "INACTIVE"}`.
  - `doctor.department`: object {id, name, status}, not null. Example
    `{"id": 2, "name": "<department name>", "status": "ACTIVE"}`.
  - `doctor.feePaise`: integer paise, not null. Example `150000`, which shows as ₹1,500.00 (S-1 AC3).

  No other field changes, and no doctor contact field or patient medical history is added (S-4).
- EP-2 POST /api/appointments, EP-3 POST /api/appointments/:id/reschedule, EP-4 POST
  /api/appointments/:id/cancel, EP-5 POST /api/appointments/:id/complete and EP-6 POST
  /api/appointments/:id/no-show (changed): each returns the appointment detail, so each gains the
  same three fields as EP-1, with the same types and formats. Status codes, request bodies and
  route code are unchanged.

Resolved from review:
- F-1: EP-2 to EP-6 now list the book, reschedule, cancel, complete and no-show responses as changed, since they return the same appointment detail.

## Known
- CO-1: the service method and the existing doctor lookup are in the code (C3, C8); the shape is from A-03.
- CO-2: `AppointmentDetail` is declared in api/src/types.ts (C5); the fields copy the doctor summary (C6, C7).
- CO-3: the web mirror is declared in web/src/api/types.ts (C10).
- CO-4: the page and its Doctor row are in the code (C11); the marker rule is from A-01 (C18), matching C13.
- CO-5, CO-6: existing code (C12, C9).
- EP-1: the route exists in the API inventory (C1, C2); its fields are fixed by A-03 (C16).
- EP-2 to EP-6: the routes exist in the API inventory and return the same detail through `get` (C19); their fields follow EP-1.

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-03 (Q-01): how the appointment detail should carry the doctor's details. Answer: "Extend doctor (proposed default)". Decides CO-1, CO-2, CO-3, EP-1 to EP-6 and C16. No mismatch with the inputs.
