---
schema: change.v1
run_id: run_01M8JTTN1G0HQ0CPNFSBX6JW7Q
step: impl
attempt: 2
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
resolves:
  - id: H3
    how: "STALE is now in the web AppointmentStatus type and STATUS_LABEL, and the whole design is built."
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
    text: "The appointment_event event CHECK lists only `BOOKED`, RESCHEDULED, CANCELLED, COMPLETED and NO_SHOW at the base."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: C5
    text: "`AppointmentStatus` allowed only SCHEDULED, COMPLETED, CANCELLED and NO_SHOW at the base."
    cites: ["sample-system:api/src/types.ts#L4"]
  - id: C6
    text: "The status check is an unnamed column check on `status`, so Postgres names it appointment_status_check."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L10"]
  - id: C7
    text: "At the base, move only set `starts_at`, ends_at, updated_at and updated_by."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L157"]
  - id: C8
    text: "The web status labels live in `STATUS_LABEL` in web/src/lib/format.ts."
    cites: ["sample-system:web/src/lib/format.ts#L36"]
  - id: C9
    text: "The automatic change uses the actor `system`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-04"]
  - id: C10
    text: "The job runs `Every hour`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-05"]
  - id: C11
    text: "An appointment is Stale at `24h or later` after its start."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-07"]
  - id: C12
    text: "The job logic lives in `api/src/services`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-09"]
  - id: C13
    text: "The history event value is `STALE`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-11"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: "The change adds db/migrations/20261129T052500__add_stale_status.sql, a sensitive path under the change limits, as the approved design CO-1 requires. Please confirm the migration in review."
    why: "The change limits ask for a question before touching migrations; the database rejects STALE without it."
    evidence: ["tsl.yaml#L37", "artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/design.md#item:CO-1", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-08"]
    options: ["Approve the migration as written", "Ask for changes to the migration"]
    default: "Approve the migration as written"
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 391dd2c224f3f059b8679e5ea4afe6a2120bda43
    diff_sha256: 88cd2faae8074837e6ce35e827c171a93dd213be6763b9bbdf9d8480c6ba8999
    files: ["api/src/repositories/appointmentRepo.ts", "api/src/server.ts", "api/src/services/appointmentService.ts", "api/src/types.ts", "api/test/appointments-stale.test.ts", "db/migrations/20261129T052500__add_stale_status.sql", "web/src/__tests__/AppointmentDetailPage.test.tsx", "web/src/__tests__/AppointmentsPage.test.tsx", "web/src/__tests__/format.test.ts", "web/src/api/types.ts", "web/src/lib/format.ts", "web/src/pages/AppointmentDetailPage.tsx"]
summary: "Adds status STALE: migration widening the status and event checks, an hourly in-process job (AppointmentService.markStale) that marks Scheduled appointments 24h past start Stale with a STALE event by system, closing and rescheduling accepted for Stale, reschedule returning to SCHEDULED, and the web label and actions."
---
# Change: HMS-34

## Summary
Resolves H3: STALE is now in the web AppointmentStatus type and STATUS_LABEL, and the whole design is built.

- CO-1: new migration drops and re-adds `appointment_status_check` and `appointment_event_event_check` with STALE (C2, C3, C4, C6, C13).
- CO-2: API `AppointmentStatus` and `APPOINTMENT_STATUSES` gain STALE (C5); the list's status filter accepts STALE through the same list.
- CO-3: `AppointmentRepo.markStale(cutoff, actor)` is one statement: an UPDATE of SCHEDULED rows with starts_at <= cutoff to STALE and an INSERT of one STALE event per updated row, by `system` (C9, C11, C13).
- CO-4: `AppointmentService.markStale()` computes cutoff = now - 24h from the service clock and returns the count; the open-status guard now accepts SCHEDULED and STALE, so complete, no-show, cancel and reschedule work on Stale appointments (C12).
- CO-5: `api/src/server.ts` runs the job at start and then every hour, logs only the error message on failure, and clears the timer in shutdown (C10).
- CO-6, CO-7: web `AppointmentStatus` and `STATUS_LABEL` gain STALE / "Stale"; `StatusBadge` and the list's status filter pick it up from STATUS_LABEL (C8).
- CO-8: `AppointmentDetailPage` keeps its actions for STALE and labels the STALE history event "Marked stale".
- CO-9: `AppointmentRepo.move` also sets status = 'SCHEDULED' (C7), so a rescheduled Stale appointment is Scheduled again and the overlap constraints apply.

Trade-off: the job's first run at start-up means a restart catches up at once instead of waiting an hour.

## Changes
- db/migrations/20261129T052500__add_stale_status.sql (new): CO-1.
- api/src/types.ts: CO-2.
- api/src/repositories/appointmentRepo.ts: CO-3, CO-9.
- api/src/services/appointmentService.ts: CO-4.
- api/src/server.ts: CO-5.
- web/src/api/types.ts: CO-6.
- web/src/lib/format.ts: CO-7.
- web/src/pages/AppointmentDetailPage.tsx: CO-8.
- Not written by this step, already on the run branch: api/test/appointments-stale.test.ts, web/src/__tests__/AppointmentDetailPage.test.tsx, web/src/__tests__/AppointmentsPage.test.tsx, web/src/__tests__/format.test.ts (HMS-34 tests named by requirement id).

## Known
- REQ-1 to REQ-9: built as the approved design says; local type-check and lint pass.

## Assumed
None.

## Unknown
- U-1 (non-blocking): the migration touches the sensitive path db/migrations/ (C1). Raises Q-01.

## Open questions
- U-1 / Q-01 (non-blocking, tech lead): confirm db/migrations/20261129T052500__add_stale_status.sql in review; default: approve as written.
