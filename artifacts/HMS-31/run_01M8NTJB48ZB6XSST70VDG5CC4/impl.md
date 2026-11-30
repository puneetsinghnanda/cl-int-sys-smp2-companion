---
schema: change.v1
run_id: run_01M8NTJB48ZB6XSST70VDG5CC4
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/design.md
    sha256: 0ad8a01e84dc6b7aa6da5df36b11cad6a18d0d862fe307436985412dc68e1456
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/split.md
    sha256: 79c499e05464b0f088dd90641e0fd6e4ba1381e0d32474578af672936a8a9c7d
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: bdfe0768cae84e4a1fa1a1e5f568395d237894e1
    diff_sha256: 0e35926f260b9ce31ab3eb5775a42d5981927aa9f21ed7ed4fd6517ed9394ec8
    files:
      - api/src/repositories/appointmentRepo.ts
      - api/src/types.ts
      - web/src/api/types.ts
      - web/src/pages/AppointmentDetailPage.tsx
claims:
  - id: C1
    text: "The repository's detail still starts from `toSummary(row)` and widens only its doctor."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L125"]
  - id: C2
    text: "The API type `AppointmentDetail` is declared in api/src/types.ts."
    cites: ["sample-system:api/src/types.ts#L128"]
  - id: C3
    text: "The web mirror type `AppointmentDetail` is declared in web/src/api/types.ts."
    cites: ["sample-system:web/src/api/types.ts#L114"]
  - id: C4
    text: "The appointment page rendered the Doctor row from `a.doctor.fullName`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L59"]
  - id: C5
    text: "The web fee helper is `rupees`, reused unchanged."
    cites: ["sample-system:web/src/lib/format.ts#L10"]
  - id: C6
    text: "The new doctor query copies the doctor repository's join `specialization s ON s.id = d.specialization_id`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L27"]
  - id: C7
    text: "The department join copies `department dp ON dp.id = d.department_id` from the doctor repository."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L28"]
  - id: C8
    text: "The added fields reuse the shape of `feePaise: number` from the doctor summary type."
    cites: ["sample-system:api/src/types.ts#L40"]
  - id: C9
    text: "The contract choice was `Widen detail's doctor`."
    cites: ["runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-03"]
  - id: C10
    text: "The Inactive suffix follows the doctor page's `' (Inactive)'` rendering."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C11
    text: "Logs never carry `contact details`; the new query selects no phone or email."
    cites: ["context/conventions.md#logging-and-data"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [CO-1, CO-2, CO-3, CO-4, EP-1]
assumed: []
unknown: []
questions: []
summary: "GET /api/appointments/:id now returns the doctor's current specialization, department and feePaise inside doctor, and the appointment page shows them below Doctor with the rupees format and an (Inactive) suffix."
---
# Change: HMS-31

## Summary
Implements the approved design in four files, 4 of the 15-file limit and well under the line limit,
touching no sensitive path.
- CO-1: `AppointmentRepo.detail` now runs one extra query by `doctor_id`, joining `doctor`,
  `specialization` and `department` the way the doctor repository does (C6, C7). It selects only
  ids, names, statuses and `fee_paise`, never phone or email (C11, REQ-8). The values are merged into
  the summary's `doctor`. They are read live, so they are current for every appointment status and
  for an Inactive doctor (REQ-5, REQ-6). `SUMMARY_SELECT` and `toSummary` are unchanged, so lists and
  the doctor repository are unaffected.
- CO-2 and CO-3: `AppointmentDetail` (C2, C3) overrides `doctor` with
  `AppointmentSummary['doctor'] & Pick<DoctorSummary, 'specialization' | 'department' | 'feePaise'>`,
  so names and shapes match the doctor summary (C8), as decided by A-03 (C9). Trade-off: `Pick`
  keeps the two in step automatically, but a reader must look up `DoctorSummary` to see the fields.
- CO-4: `AppointmentDetailPage` adds "Specialization", "Department" and "Consultation fee" rows
  right after the Doctor row (C4). An Inactive specialization or department gets " (Inactive)"
  (C10, REQ-11). The fee goes through the existing `rupees` (C5, REQ-4). The Doctor row, actions,
  closed notice and history are untouched (REQ-7, REQ-10, REQ-12).
- EP-1: `GET /api/appointments/:id` carries the new fields through CO-1 and CO-2. The route and
  service are unchanged.

Local type-check and lint passed.

## Changes
- `api/src/repositories/appointmentRepo.ts`: CO-1, the doctor-details query in `detail`, plus the `RecordStatus` import.
- `api/src/types.ts`: CO-2, the widened `doctor` on `AppointmentDetail`.
- `web/src/api/types.ts`: CO-3, the same widened `doctor` on the web mirror.
- `web/src/pages/AppointmentDetailPage.tsx`: CO-4, three new rows and the `rupees` import.
- Tests: none added; the design names no regression test, and no existing test pins the changed shape (local type-check passed).

## Known
- CO-1: built as the design states; the query joins follow C6 and C7.
- CO-2: the type override follows A-03 (C9) and the doctor summary shape (C8).
- CO-3: mirrors CO-2 in the web types (C3).
- CO-4: rows, suffix and fee format follow C4, C5 and C10.
- EP-1: served by CO-1 and CO-2 without route changes.

## Assumed
None

## Unknown
None

## Open questions
None
