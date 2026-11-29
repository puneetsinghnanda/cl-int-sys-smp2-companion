---
schema: change.v1
run_id: run_01M8JTTN1G0HQ0CPNFSBX6JW7Q
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/design.md
    sha256: 526c713c41ecd150c8d547a332db24667ec08432e662e66d0f897d9448772520
  - path: artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/split.md
    sha256: 347fa6f694ccaca3ba680897bbc0c4206d5c4e8096627f95d576198a17695ff2
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The change limits mark `**/migrations/**` as a sensitive path."
    cites: ["tsl.yaml#L37"]
  - id: C2
    text: "The approved design needs a new migration `__add_stale_status.sql` widening the status and event checks."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/design.md#item:CO-1"]
  - id: C3
    text: "Database changes are new SQL files named `YYYYMMDDTHHMMSS__what.sql`."
    cites: ["context/conventions.md#database-changes"]
  - id: C4
    text: "The appointment_event event CHECK lists only `BOOKED`, RESCHEDULED, CANCELLED, COMPLETED and NO_SHOW today."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: C5
    text: "`AppointmentStatus` today allows only SCHEDULED, COMPLETED, CANCELLED and NO_SHOW."
    cites: ["sample-system:api/src/types.ts#L4"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: [{id: U-1, blocking: true}]
questions:
  - id: Q-01
    blocking: true
    ask: tech lead
    text: "Design CO-1 requires a new migration under db/migrations/, which the change limits list as a sensitive path. May implement add db/migrations/<UTC timestamp>__add_stale_status.sql that widens the appointment status check and the appointment_event event check with STALE?"
    why: "Without the migration the database rejects status STALE and event STALE, so every story fails; the change limits forbid touching migrations without a question."
    evidence: ["tsl.yaml#L37", "artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/design.md#item:CO-1", "sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
    options: ["Approve the new migration as designed", "Refuse; return to design for an approach without a migration"]
    default: null
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 341c9bddd317615ba0a3573baa3b9a5e7a3763cb
    diff_sha256: aa3b95157cf61234f13eb7ac9b8ffb4773a4b86b3707f2512e63c31164e43d01
    files: ["api/test/appointments-stale.test.ts", "web/src/__tests__/AppointmentDetailPage.test.tsx", "web/src/__tests__/AppointmentsPage.test.tsx", "web/src/__tests__/format.test.ts"]
summary: "Stopped before editing: design CO-1 needs a new migration, a sensitive path under the change limits; blocking question Q-01 to the tech lead."
---
# Change: HMS-34

## Summary
No product code was changed in this attempt. The approved design's CO-1 is a new migration
`<UTC timestamp>__add_stale_status.sql` (C2, C3) that widens both the appointment status check and
the appointment_event event check (C4, C5). The change limits list `**/migrations/**` as a
sensitive path (C1), so implement stops and asks Q-01 before touching it. The other components
(CO-2 to CO-9) depend on the migration: without it the database rejects STALE, so building them
first would leave the branch failing.

## Changes
None in this attempt. The run branch already carries four test files that this step did not write
(listed in code[]): api/test/appointments-stale.test.ts, web/src/__tests__/AppointmentDetailPage.test.tsx,
web/src/__tests__/AppointmentsPage.test.tsx and web/src/__tests__/format.test.ts.

## Known
- REQ-1 to REQ-9: what to build is fixed by the approved design; none is built yet because all depend on the migration CO-1 (C1 to C5).

## Assumed
None.

## Unknown
- U-1 (blocking): may the change add the migration CO-1 under the sensitive path db/migrations/? Raises Q-01.

## Open questions
- U-1 / Q-01 (blocking, tech lead): approve adding db/migrations/<UTC timestamp>__add_stale_status.sql that widens the status and event checks with STALE, or return to design for an approach without a migration.
