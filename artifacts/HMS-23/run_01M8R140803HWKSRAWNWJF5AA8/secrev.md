---
schema: secure-review.v1
run_id: run_01M8R140803HWKSRAWNWJF5AA8
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/impl.md
    sha256: 3a69d4c5633764dba3c9c0df5dee939e010df2b63b293dd4a8b7b21c7ab36877
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "No new route: the changed endpoint keeps its permission check `requirePermission('dashboard:read')`."
    cites: ["sample-system:api/src/routes/dashboard.ts#L10"]
  - id: C2
    text: "Every request passes `identify` and routes call requirePermission; in the MVP every permission is granted."
    cites: ["context/architecture.md#identity"]
  - id: C3
    text: "The new appointment query binds the doctor ids as a parameter, `ANY($1::int[])`, not by string building."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L129"]
  - id: C4
    text: "The new doctor query binds the weekday as a parameter, `b.weekday = $1`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L161"]
  - id: C5
    text: "The new doctor query selects no phone or email: `SELECT d.id, d.full_name, dp.name` plus department status, slot length and blocks."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L156"]
  - id: C6
    text: "The query reuses `SUMMARY_SELECT`, which loads patient names for today's appointments."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L129"]
  - id: C7
    text: "Logs never carry request bodies or `contact details`; the change adds no logging."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C8
    text: "A SAST hit is in `api/src/lib/codes.ts`, a file this change does not touch."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/verifier/impl/a1/sast.sarif#L78"]
  - id: C9
    text: "A SAST hit is in `api/src/middleware/errorHandler.ts`, a file this change does not touch."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/verifier/impl/a1/sast.sarif#L107"]
  - id: C10
    text: "Two SAST hits are in `.github/workflows/ci.yml`, outside this change."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/verifier/impl/a1/sast.sarif#L20"]
  - id: C11
    text: "The secrets scan has no results: `\"results\": []`."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/verifier/impl/a1/secrets.sarif#L14"]
trace: [REQ-18]
known: [SF-1]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: fee6a7ece67bf11f38b41abd90de4c53032fecf07245e2064afb0ff8aee75a6e
  - kind: secrets
    report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings:
  - id: SF-1
    severity: minor
    text: "occupyingBetweenForDoctors reuses SUMMARY_SELECT and loads patient names of today's appointments that onDuty never uses; select only doctor_id, starts_at and ends_at (data minimisation, not an exposure)."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L129"]
---
# Secure code review: HMS-23

## Summary
This change carries low security risk. It adds no route and keeps the existing permission check on `GET /api/dashboard` (C1, C2). Both new queries bind their values as parameters (C3, C4). The new response carries no contact details: the doctor query does not select phone or email (C5, REQ-18). The change adds no logging (C7) and no new dependency.

On the web side, the page renders names and departments as React text, not raw HTML. The link uses the numeric doctor id and the server's date.

The most important finding is minor: SF-1, an unneeded read of patient names inside the server.

Scans:
- The secrets scan found nothing (C11).
- The SAST scan reports four hits, all in files this change does not touch: `api/src/lib/codes.ts` (C8), `api/src/middleware/errorHandler.ts` (C9) and the CI workflow (C10). They are not findings of this change.

## Findings
- SF-1 (minor): `occupyingBetweenForDoctors` reuses `SUMMARY_SELECT` (C6). That query joins the patient table and loads the patient names of today's appointments, but `onDuty` uses only the doctor and times. The names never reach the response, so nothing is exposed; the query simply reads more personal data than it needs. Fix direction: a narrower SELECT of `doctor_id`, `starts_at` and `ends_at`. Cite: sample-system:api/src/repositories/appointmentRepo.ts#L129.

## Known
- SF-1: read directly from the changed line (C6).

## Assumed
None.

## Unknown
None.

## Open questions
None.
