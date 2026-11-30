---
schema: secure-review.v1
run_id: run_01M8NTJB48ZB6XSST70VDG5CC4
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/impl.md
    sha256: a9b394705424140c64d3bf8fdeed7aa7e3b00c352880be87325b67ef63bd3cec
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The new doctor-details query is parameterised, filtering with `WHERE d.id = $1`."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L121"]
  - id: C2
    text: "The query's bound value is the stored `row.doctor_id`, not request input."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L122"]
  - id: C3
    text: "The query selects names, statuses, ids and `d.fee_paise` only; no phone or email column."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L117"]
  - id: C4
    text: "The unchanged detail route still declares `requirePermission('appointments:read')`."
    cites: ["sample-system:api/src/routes/appointments.ts#L28"]
  - id: C5
    text: "Every route calls `requirePermission`; sign-in later replaces only identify and that function."
    cites: ["context/architecture.md#identity"]
  - id: C6
    text: "The page renders the fee as plain JSX text with `rupees(a.doctor.feePaise)`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L65"]
  - id: C7
    text: "The specialization name is rendered as JSX text, `a.doctor.specialization.name`, so React escapes it."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L61"]
  - id: C8
    text: "An unexpected error answers a generic 500 with `Something went wrong` and leaks no detail."
    cites: ["sample-system:api/src/middleware/errorHandler.ts#L21"]
  - id: C9
    text: "Server logs carry route and message only, never request bodies or `patient data`."
    cites: ["sample-system:api/src/middleware/errorHandler.ts#L19"]
  - id: C10
    text: "The query result is taken with a non-null assertion, `.rows[0]!`."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L124"]
  - id: C11
    text: "Logs must never carry `contact details` or medical history."
    cites: ["context/conventions.md#logging-and-data"]
trace: [REQ-8, REQ-9]
known: [REQ-8, REQ-9]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: 87b5638cac37cd59c76dc7b71d9857db6c88e9ab26ceb5821fe172378b0d4539
  - kind: secrets
    report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings:
  - id: SF-1
    severity: minor
    text: "The doctor-details result uses a non-null assertion; if the doctor row were ever missing, detail would throw a TypeError (generic 500) instead of a clear 404. Fix direction: check the row and raise notFound."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L124"]
---
# Secure code review: HMS-31

## Summary
Overall risk is low. The change adds one read-only query and three display rows. It adds no new
route, no write path and no dependency, and touches no sensitive path.
- **Query safety:** the query is parameterised (C1), and its only bound value is the stored
  `doctor_id` (C2).
- **Data exposure:** it selects no contact columns (C3), so neither the doctor's phone nor email
  reaches the response (REQ-8). No patient field is added (REQ-9).
- **Access:** the detail route keeps its `appointments:read` permission check (C4, C5).
- **Output:** the new values render as JSX text, which React escapes (C6, C7).
- **Errors and logs:** unexpected errors still answer a generic 500, and logs carry only the route
  and message (C8, C9, C11).

The SAST and secrets reports from the verifier are attached by hash and were not rewritten here. The
most important finding is minor: SF-1, a robustness gap. It is not exploitable.

## Findings
- SF-1 (minor): the new query's result is taken with `.rows[0]!` (C10). If the doctor row were
  missing, the request would fail with a generic 500 rather than a 404. Nothing leaks (C8). Fix
  direction: check for a missing row and throw the existing not-found error.
  Cite: sample-system:api/src/repositories/appointmentRepo.ts#L124.

## Known
- REQ-8: the doctor's phone and email are not selected and not returned (C3).
- REQ-9: no patient medical history is added; the patient part of the response is unchanged.

## Assumed
None

## Unknown
None

## Open questions
None
