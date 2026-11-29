---
schema: change.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
step: impl
attempt: 2
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/design.md
    sha256: 252f89c52096793dc2f0024960ee8e368199d4caf2f6ec08be72bfca9f0f81e6
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/split.md
    sha256: 763a29e3381fe52dfa0f12c6433e5e8610ec7e7f3f0398d5ca917395c6d37d5a
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The tech lead approved `Migration only`: add the migration under db/migrations, keep the system actor value in api/src/services/appointmentService.ts and leave api/src/auth/identity.ts unchanged."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-02"]
  - id: C2
    text: "The appointment status is limited by an inline `CHECK (status IN` constraint listing four statuses."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L10"]
  - id: C3
    text: "appointment_event.event is limited by an inline `CHECK (event IN` constraint that lacks STALE."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: C4
    text: "The list status filter and the status type are `APPOINTMENT_STATUSES` and AppointmentStatus in api/src/types.ts."
    cites: ["sample-system:api/src/types.ts#L5"]
  - id: C5
    text: "AppointmentRepo.move ran `UPDATE appointment SET starts_at` without touching status."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L157"]
  - id: C6
    text: "Every change goes through the guard, which now lets `current.status !== 'SCHEDULED'` rows pass only when they are STALE."
    cites: ["sample-system:api/src/services/appointmentService.ts#L151"]
  - id: C7
    text: "The one-day constant is `DAY_MS` in api/src/lib/time.ts."
    cites: ["sample-system:api/src/lib/time.ts#L9"]
  - id: C8
    text: "The API process stops through `function shutdown` in api/src/server.ts."
    cites: ["sample-system:api/src/server.ts#L31"]
  - id: C9
    text: "The web status labels come from `STATUS_LABEL` in web/src/lib/format.ts, which the StatusBadge and the list filter both read."
    cites: ["sample-system:web/src/lib/format.ts#L36"]
  - id: C10
    text: "The appointment page shows its actions only when `const scheduled` is true."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L44"]
  - id: C11
    text: "New migrations are new files named `YYYYMMDDTHHMMSS__what.sql`."
    cites: ["context/conventions.md#database-changes"]
  - id: C12
    text: "The Stale change is recorded with the actor `system`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
  - id: C13
    text: "The Stale history event value is `STALE`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-07"]
  - id: C14
    text: "The sweep runs `Every hour, fixed` as a constant in code."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-10"]
  - id: C15
    text: "Assumed: the inline CHECKs carry Postgres's default names appointment_status_check and appointment_event_event_check, since the create migration names neither (`CHECK (status IN`); verify H3 must confirm by running the migration."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L10"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, CO-9]
assumed: [CO-1]
unknown: []
questions: []
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 5a8d659bfd5e096935bdd380e4c049cead744e4f
    diff_sha256: a0387110e841ab4c46cfe696b82f651ed702cb70c6af0923a95ef10cfe1a7e0c
    files:
      - api/src/repositories/appointmentRepo.ts
      - api/src/server.ts
      - api/src/services/appointmentService.ts
      - api/src/types.ts
      - db/migrations/20261129T060000__appointment_stale_status.sql
      - web/src/api/types.ts
      - web/src/lib/format.ts
      - web/src/pages/AppointmentDetailPage.tsx
summary: "Adds the Stale status: a migration widens both CHECKs, an hourly in-process sweep marks Scheduled appointments 24h past their start Stale with a STALE event by actor system, staff can still close or reschedule a Stale appointment (reschedule makes it Scheduled again), and the web shows the status and keeps the actions."
---
# Change: HMS-34

## Summary
The tech lead approved the migration only (C1). The code follows the design, with one change from it: the system actor value lives in api/src/services/appointmentService.ts instead of api/src/auth/identity.ts. The tech lead approved the migration only, so the system actor lives in appointmentService.ts and auth is untouched.

- CO-1: a new migration replaces both inline CHECK constraints so they allow STALE: appointment status (C2) and appointment_event event (C3). It follows the migration naming convention (C11).
- CO-2: `AppointmentStatus` and `APPOINTMENT_STATUSES` gain STALE (C4), so the list filter accepts status=STALE.
- CO-3: the new `AppointmentRepo.markStale(cutoff, actor)` changes every SCHEDULED row starting at or before the cutoff to STALE and inserts one STALE event per row (C13), in a single statement. `move` now also sets status SCHEDULED (C5).
- CO-4: `AppointmentService.sweepStale(now)` computes the cutoff as now minus `DAY_MS` (C7) and calls markStale with `SYSTEM_ACTOR = 'system'` (C12) inside a transaction.
- CO-5: the change guard now lets STALE through as well as SCHEDULED (C6), so complete, no-show, cancel and reschedule work on a Stale appointment.
- CO-6: api/src/server.ts runs the sweep once at start, then on a fixed hourly interval (C14), and clears the interval in shutdown (C8). Logs carry only a count or the error message.
- CO-7: `SYSTEM_ACTOR` sits in appointmentService.ts (C1).
- CO-8: the web `AppointmentStatus` gains STALE, and `STATUS_LABEL` gains "Stale". StatusBadge and the status filter read that label (C9), so StatusBadge itself needs no edit.
- CO-9: the appointment page shows the actions for Stale as for Scheduled (C10). Its history list labels the STALE event "Marked stale". Trade-off: a one-word default that matches the existing "Marked no-show" label, instead of showing the raw code.

## Changes
- db/migrations/20261129T060000__appointment_stale_status.sql (new): CO-1.
- api/src/types.ts: CO-2.
- api/src/repositories/appointmentRepo.ts: CO-3 (markStale, move).
- api/src/services/appointmentService.ts: CO-4, CO-5, CO-7.
- api/src/server.ts: CO-6.
- web/src/api/types.ts: CO-8.
- web/src/lib/format.ts: CO-8 (Stale label).
- web/src/pages/AppointmentDetailPage.tsx: CO-9.
- Tests: none. The design asks for no regression test; the unit-test step covers the stories.

The change touches 8 files, within the limit of 15. The only sensitive path is the migration, which the tech lead approved (C1). Local type-check and lint passed.

## Known
- CO-2 to CO-9: each edit sits on a line or symbol the design names, proven by the cited product code (C4 to C10) and the answers A-05, A-07 and A-10 (C12 to C14).

## Assumed
- CO-1 (claim C15): the create migration does not name its inline CHECK constraints, so the new migration assumes Postgres's default names appointment_status_check and appointment_event_event_check. Basis: Postgres names an unnamed column CHECK <table>_<column>_check. The verifier (H3) must confirm this by running the migrations.

## Unknown
None.

## Open questions
None. The blocking question U-1 / runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-02 was answered by the tech lead (C1).
