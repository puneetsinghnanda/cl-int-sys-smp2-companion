---
schema: change.v1
run_id: run_01M8P1T168Q555GDCGKXS5E1NJ
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/design.md
    sha256: bcd624c3e9f8185fdceecaab635ecefc93016f32d24f52075007dee123003c6a
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/split.md
    sha256: a5897a01e734f02f941f436bca27b64d0dbb8606486a21238ee639324f02b8dd
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 8f64d0c0c9fd32cc1272445b729eccac29855846
    diff_sha256: 8eaad17f9667c12ab745e00cb68c5e7ed3fbeaad5bf24d868d5804ffe804c175
    files:
      - api/src/repositories/appointmentRepo.ts
      - api/src/services/appointmentService.ts
      - api/src/types.ts
      - web/src/api/types.ts
      - web/src/pages/AppointmentDetailPage.tsx
claims:
  - id: C1
    text: "The doctor repository's get returns `Promise<DoctorSummary | null>`: the summary with specialization, department and fee, read with joins at query time."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L99"]
  - id: C2
    text: "The doctor summary declares `feePaise`."
    cites: ["sample-system:api/src/types.ts#L40"]
  - id: C3
    text: "Before this change the appointment detail returned the repository `detail` unchanged."
    cites: ["sample-system:api/src/services/appointmentService.ts#L55"]
  - id: C4
    text: "The service already loads a doctor with `get(current.doctor_id)` and asserts it exists."
    cites: ["sample-system:api/src/services/appointmentService.ts#L95", "sample-system:api/src/services/appointmentService.ts#L105"]
  - id: C5
    text: "The repository built the detail from `toSummary(row)`, whose doctor has only id, code and name."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L110"]
  - id: C6
    text: "The web fee helper is `rupees`."
    cites: ["sample-system:web/src/lib/format.ts#L10"]
  - id: C7
    text: "The doctor page marks an Inactive specialization with `' (Inactive)'`."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C8
    text: "The design extends `doctor` in the appointment detail only, per `a-03`."
    cites: ["runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-03"]
  - id: C9
    text: "CO-1 changes `AppointmentService.get` to add the doctor's current details."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/design.md#item:CO-1"]
  - id: C10
    text: "CO-4 changes the `AppointmentDetailPage` to show the three rows below Doctor."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/design.md#item:CO-4"]
  - id: C11
    text: "The doctor summary also carries `phone`, which this change does not copy."
    cites: ["sample-system:api/src/types.ts#L38"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, EP-1, EP-2, EP-3, EP-4, EP-5, EP-6]
assumed: []
unknown: []
questions: []
summary: "The appointment detail's doctor now carries the doctor's current specialization, department and fee (read with DoctorRepo.get), and the appointment page shows them below Doctor, marking an Inactive specialization or department and formatting the fee with rupees."
---
# Change: HMS-31

## Summary
CO-1: `AppointmentService.get` used to return the repository's detail unchanged (C3). It now also
loads the appointment's doctor with the existing `DoctorRepo.get` (C1) and adds only
`specialization`, `department` and `feePaise` to `doctor`. It never adds `phone` or email (C11). The
doctor query joins when it reads, so the values are the doctor's current ones for every status and
for an Inactive doctor. The non-null assertion on the loaded doctor follows the service's existing
pattern (C4). Book, reschedule, cancel, complete and no-show return `get`, so EP-1 to EP-6 all carry
the new fields, as the design states.

CO-2 and CO-3: a new `AppointmentDoctor` type (id, code, fullName, specialization, department,
feePaise) is used by `AppointmentDetail.doctor`, in the API and in the web mirror (C8). The
repository's `detail` now declares that its doctor is still the summary doctor (C5). This is a
type-only consequence of CO-2: the SQL and the mapping are unchanged, and lists still use
`toSummary`.

CO-4: `AppointmentDetailPage` adds three rows after Doctor (C10):
- "Specialization": the name, plus " (Inactive)" when its status is INACTIVE, as on the doctor page (C7).
- "Department": the same rule.
- "Consultation fee": `rupees(feePaise)` (C6).

The doctor link, the patient, the reason for visit, the cancellation reason, the actions and the
history are untouched. CO-5 (`rupees`) and CO-6 (`DoctorRepo.get`) are reused as they are.

Local type-check and lint pass. The design names no regression test, so this step adds none; the
unit-test step writes them.

## Changes
- api/src/services/appointmentService.ts: `get` adds the doctor's current specialization, department and fee (CO-1; EP-1 to EP-6).
- api/src/types.ts: new `AppointmentDoctor`; `AppointmentDetail.doctor` uses it (CO-2).
- api/src/repositories/appointmentRepo.ts: the return type of `detail` keeps the summary doctor; no SQL change (CO-2, type only).
- web/src/api/types.ts: mirrors `AppointmentDoctor` and `AppointmentDetail.doctor` (CO-3).
- web/src/pages/AppointmentDetailPage.tsx: Specialization, Department and Consultation fee rows with the Inactive marker and `rupees` (CO-4).

## Known
- CO-1: built as designed on `DoctorRepo.get` (C1, C9).
- CO-2, CO-3: the type follows the doctor summary's field names (C2), as A-03 decided (C8).
- CO-4: built as designed (C10), with the marker and the fee helper taken from existing code (C6, C7).
- CO-5, CO-6: reused unchanged.
- EP-1 to EP-6: every response that returns the appointment detail gains the three fields through `get`.

## Assumed
None.

## Unknown
None.

## Open questions
None.
