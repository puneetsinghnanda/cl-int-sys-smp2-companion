---
schema: secure-review.v1
run_id: run_01M8P1T168Q555GDCGKXS5E1NJ
step: secrev
attempt: 2
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/impl.md
    sha256: 37231fcd3443df1100b7e9687700e5a2e582052bb545ade3ba706ade26cbbd53
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
resolves:
  - id: F-1
    how: "SF-1 now cites the appointment table's foreign key to doctor, which keeps a doctor with appointments from being deleted."
claims:
  - id: C1
    text: "The change adds no route; the appointment detail still requires `appointments:read`."
    cites: ["sample-system:api/src/routes/appointments.ts#L28"]
  - id: C2
    text: "The appointment id is parsed with `parseId` before it reaches the service."
    cites: ["sample-system:api/src/routes/appointments.ts#L30"]
  - id: C3
    text: "The doctor lookup is a parameterised query, `WHERE d.id = $1`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L100"]
  - id: C4
    text: "The service copies only `specialization`, department and fee onto the appointment's doctor."
    cites: ["sample-system:api/src/services/appointmentService.ts#L63"]
  - id: C5
    text: "The doctor summary also holds `phone`, which the change does not copy."
    cites: ["sample-system:api/src/types.ts#L38"]
  - id: C6
    text: "Unexpected errors answer a generic `Something went wrong` and log only the route and message."
    cites: ["sample-system:api/src/middleware/errorHandler.ts#L21"]
  - id: C7
    text: "Logs never carry `request bodies`, contact details or medical history."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C8
    text: "The service asserts the loaded doctor exists with a non-null `!` instead of a 404."
    cites: ["sample-system:api/src/services/appointmentService.ts#L58"]
  - id: C9
    text: "Every request passes `identify` and routes call `requirePermission`."
    cites: ["context/architecture.md#identity"]
  - id: C10
    text: "The page renders the names as React text, `{a.doctor.specialization.name}`, so they are escaped."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L61"]
  - id: C11
    text: "Every appointment row points at its doctor with `REFERENCES doctor (id)` and no ON DELETE CASCADE, so a doctor with appointments cannot be deleted."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L4"]
trace: [REQ-9, REQ-10]
known: [SF-1]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: f4d529a446a7c72a95f1bdd3c07df93a444ce815fa0fb74fa020483f3ace6bca
  - kind: secrets
    report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings:
  - id: SF-1
    severity: minor
    text: "AppointmentService.get asserts the doctor exists with a non-null assertion; a missing doctor row would surface as a 500 TypeError instead of a clear 404. Fix direction: throw notFound when DoctorRepo.get returns null."
    cites: ["sample-system:api/src/services/appointmentService.ts#L58", "sample-system:db/migrations/20261016T090300__create_appointments.sql#L4"]
---
# Secure code review: HMS-31

## Summary
Overall risk is low.
- **Routes:** the change adds no route or permission, and the existing
  `GET /api/appointments/:id` still requires `appointments:read` (C1, C9).
- **Queries:** the id is parsed before use (C2), and the new doctor lookup uses the existing
  parameterised query (C3).
- **Data:** only the specialization, department and fee are copied into the response (C4). The
  doctor's `phone` and email stay out (C5), and the change reads no patient medical history.
- **Errors and logs:** errors fall through the existing handler, which returns a generic message
  and logs only the route and the error message (C6, C7).
- **Output:** the web page renders the values as React text, so they are escaped (C10).
- **Dependencies:** none change.

The SAST and secrets reports from the verifier are attached by hash. This review adds one minor
robustness finding.

## Findings
- SF-1 (minor): `AppointmentService.get` asserts the loaded doctor exists with `!` (C8). A missing
  doctor row would become a 500 TypeError instead of a clear 404. The handler still hides the
  details (C6). This is unlikely in practice: the appointment table's `doctor_id` references
  `doctor (id)` with no ON DELETE CASCADE, so the database refuses to delete a doctor who has
  appointments (C11).
  Fix direction: throw `notFound` when `DoctorRepo.get` returns null.
  Cites: sample-system:api/src/services/appointmentService.ts#L58,
  sample-system:db/migrations/20261016T090300__create_appointments.sql#L4.

Resolved from review:
- F-1: SF-1 now cites the appointment table's foreign key to doctor, which keeps a doctor with appointments from being deleted.

## Known
- SF-1: read from the changed line at head (C8); the impact is limited by the error handler (C6) and the foreign key (C11).

## Assumed
None.

## Unknown
None.

## Open questions
None.
