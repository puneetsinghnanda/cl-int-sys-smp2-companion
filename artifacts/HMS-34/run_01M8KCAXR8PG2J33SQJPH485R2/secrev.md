---
schema: secure-review.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: secrev
attempt: 2
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/impl.md
    sha256: 2b0ee882b49c5eca1c3b41f8e95a36c45eb4aa42d65f5b1de983717278bf534f
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The Stale UPDATE in `markStale` is parameterised; the cutoff, time and actor are bind values."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L165"]
  - id: C2
    text: "Logs carry method, route and `error message` only, never request bodies, contact details or medical history."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C3
    text: "The job's failure log prints only `err.message`."
    cites: ["sample-system:api/src/server.ts#L19"]
  - id: C4
    text: "Routes call `requirePermission`; the change adds no route, so authorisation is unchanged."
    cites: ["context/architecture.md#identity"]
  - id: C5
    text: "The job's actor is the constant `SYSTEM_ACTOR`, not taken from any request."
    cites: ["sample-system:api/src/services/appointmentService.ts#L16"]
  - id: C6
    text: "The database's `exclusion constraints` still guard a rescheduled Stale appointment, because move sets it back to SCHEDULED."
    cites: ["context/architecture.md#double-booking"]
trace: [REQ-2, REQ-6, REQ-7, REQ-8, REQ-11, REQ-12]
known: [SF-1, SF-2, SF-3]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "SF-1 now covers both re-added CHECKs, on appointment and on the larger appointment_event table."
scans:
  - {kind: sast, report_sha256: 87b5638cac37cd59c76dc7b71d9857db6c88e9ab26ceb5821fe172378b0d4539}
  - {kind: secrets, report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131}
findings:
  - id: SF-1
    severity: minor
    text: "The migration re-adds both CHECKs, scanning appointment and the larger appointment_event table (several events per appointment) under exclusive locks; use NOT VALID then VALIDATE CONSTRAINT."
    cites: ["sample-system:db/migrations/20261129T104000__appointment_stale_status.sql#L4", "sample-system:db/migrations/20261129T104000__appointment_stale_status.sql#L8"]
  - id: SF-2
    severity: minor
    text: "The actor value system is not reserved; once sign-in lands, a user named system would be indistinguishable in history. Reserve or prefix it in identity."
    cites: ["sample-system:api/src/services/appointmentService.ts#L16"]
  - id: SF-3
    severity: minor
    text: "markStale updates and locks every eligible row in one transaction with no batch limit; after downtime one run could hold many row locks. Consider batching."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L165"]
---
# Secure code review: HMS-34

## Summary
Overall risk is low. The change adds no route, input or dependency. Authorisation on the existing appointment routes is unchanged (C4). The new SQL is parameterised (C1). The job uses a constant actor (C5) and logs only the error message, which follows the logging rule (C2, C3). A Stale appointment rescheduled back to Scheduled is still guarded by the database's exclusion constraints (C6).

The SAST and secrets scans are attached by hash, unchanged. No finding is above minor. The most relevant one is SF-2: the actor value `system` is not reserved, which matters for audit attribution once sign-in exists.

## Findings
- SF-1 (minor): the migration re-adds both CHECKs, each under an exclusive lock while it validates every row. One is the status CHECK on appointment (sample-system:db/migrations/20261129T104000__appointment_stale_status.sql#L4). The other is the event CHECK on appointment_event (sample-system:db/migrations/20261129T104000__appointment_stale_status.sql#L8), which is likely the larger table, with several events per appointment. Prefer NOT VALID plus VALIDATE CONSTRAINT for both.

Resolves F-1: SF-1 now covers both re-added CHECKs, on appointment and on the larger appointment_event table.
- SF-2 (minor): the actor value system is not reserved, so a future signed-in user with that name would be indistinguishable in history. Reserve or prefix it when identity is added. See sample-system:api/src/services/appointmentService.ts#L16.
- SF-3 (minor): `markStale` updates and locks all eligible rows in one transaction with no batch limit. Consider batching for the first run after downtime. See sample-system:api/src/repositories/appointmentRepo.ts#L165.

## Known
- SF-1: read from lines 4 and 8 of the new migration at head.
- SF-2: read from the `SYSTEM_ACTOR` constant at head.
- SF-3: read from `AppointmentRepo.markStale` at head.

## Assumed
None.

## Unknown
None.

## Open questions
None.
