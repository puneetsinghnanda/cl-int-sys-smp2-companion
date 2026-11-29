---
schema: change.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: impl
attempt: 2
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/design.md
    sha256: b8ca8ef40d0db824b1e3de1915b234e474b870a0e148732d722cefd8a39de13b
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/split.md
    sha256: 887c542df0a1bd3b9a134adcf43488a606d20d6ad25c00b5c25b9e7de35a5422
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 99b3047852ffc303c6fe70e45596d2efaf9d141e
    diff_sha256: 33f10f514df7b3c9c549e0f7f17f09f799405ce61372dadf482c1e4d13b9a11d
    files:
      - api/src/repositories/appointmentRepo.ts
      - api/src/server.ts
      - api/src/services/appointmentService.ts
      - api/src/types.ts
      - db/migrations/20261129T104000__appointment_stale_status.sql
      - web/src/api/types.ts
      - web/src/lib/format.ts
      - web/src/pages/AppointmentDetailPage.tsx
claims:
  - id: C1
    text: "The status CHECK is declared inline on the `status` column, so Postgres names it appointment_status_check."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L10"]
  - id: C2
    text: "The event CHECK is declared inline on the `event` column, so Postgres names it appointment_event_event_check."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: C3
    text: "The tech lead approved one new migration file under db/migrations: `Approve one new migration file`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/open-questions.md#q-01"]
  - id: C4
    text: "The U-1 decision keeps the system actor in `api/src/services/appointmentService.ts` and does not change api/src/auth/identity.ts."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/open-questions.md#q-02"]
  - id: C5
    text: "Open-appointment changes go through a private guard in `AppointmentService`, which until now accepted only SCHEDULED."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService"]
  - id: C6
    text: "A reschedule calls `move`, which did not set the status."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L155"]
  - id: C7
    text: "`StatusBadge` takes its appointment labels from STATUS_LABEL in web/src/lib/format.ts."
    cites: ["sample-system:web/src/components/StatusBadge.tsx#L5"]
  - id: C8
    text: "`DAY_MS` is the existing 24h constant in api/src/lib/time.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/lib/time.ts:DAY_MS"]
  - id: C9
    text: "The job runs `In-process, hourly`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-10"]
  - id: C10
    text: "The job sets updated_by and updated_at to `system and now`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-16"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-10, REQ-11, REQ-12]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8]
assumed: []
unknown: []
questions: []
summary: "Adds the STALE status: one approved migration widens the status and event CHECKs. AppointmentRepo/AppointmentService mark Scheduled appointments Stale 24h after their start (actor system, one STALE event each), run hourly from server.ts. Stale appointments can be completed, marked no-show, cancelled or rescheduled (back to Scheduled), and the web app labels and offers actions for Stale."
---
# Change: HMS-34

## Summary
The tech lead's answers are applied:
- Q-01 (approve): the one migration was added.
- Q-02: U-1 is decided the same way as Q-01. The system actor stays in appointmentService.ts, and auth is untouched.

What changed, by design component:
- **CO-1:** a new migration drops and re-adds `appointment_status_check` (C1) and `appointment_event_event_check` (C2), adding STALE. The tech lead approved it in Q-01 (C3).
- **CO-2:** the API status type and its list gain STALE, so `GET /api/appointments?status=STALE` also validates (EP-1).
- **CO-3:** new `AppointmentRepo.markStale(cutoff, now, actor)`.
  - One UPDATE sets STALE on SCHEDULED rows with `starts_at <= cutoff`, with updated_at = the job's now and updated_by = system (C10), and returns their ids.
  - `move` now sets status SCHEDULED (C6). A rescheduled Stale appointment becomes Scheduled again, and the exclusion constraints guard its new time.
- **CO-4:** new `AppointmentService.markStale(now = clock())`.
  - In one transaction it marks rows whose start is at or before now minus `DAY_MS` (C8). It writes one STALE event per row with actor `system` (C4) and returns the count.
  - The open-appointment guard (C5) now accepts STALE as well as SCHEDULED, so complete, no-show, cancel (reason still required) and reschedule work on Stale appointments.
- **CO-5:** `api/src/server.ts` builds an `AppointmentService` on the pool and calls `markStale` every hour (C9). It logs only the error message on failure and clears the timer in `shutdown`.
- **CO-6:** the web status type gains STALE.
- **CO-7:** `StatusBadge` reads its label from STATUS_LABEL (C7), so the label "Stale" is added in web/src/lib/format.ts. StatusBadge.tsx itself needed no edit.
- **CO-8:** `AppointmentDetailPage` treats STALE like SCHEDULED for its actions, and labels the STALE history event "Marked stale".

REQ-9 (the glossary entry) is not part of this product change. Per the design (A-17), the context owner adds it.

## Changes
- `db/migrations/20261129T104000__appointment_stale_status.sql` (new): CO-1.
- `api/src/types.ts`: CO-2.
- `api/src/repositories/appointmentRepo.ts`: CO-3 (`markStale`, and `move` sets SCHEDULED).
- `api/src/services/appointmentService.ts`: CO-4 (`markStale`, `SYSTEM_ACTOR`, guard accepts STALE).
- `api/src/server.ts`: CO-5 (hourly timer, cleared on shutdown).
- `web/src/api/types.ts`: CO-6.
- `web/src/lib/format.ts`: CO-7 (STATUS_LABEL STALE → "Stale").
- `web/src/pages/AppointmentDetailPage.tsx`: CO-8 (actions for STALE, and the "Marked stale" event label).
- Tests: none added. The design names no regression test, and the unit-test step covers the stories.

## Known
- CO-1: the inline CHECKs at lines 10 and 35 get Postgres's default names (C1, C2). Approved in Q-01 (C3).
- CO-2: the status type in api/src/types.ts.
- CO-3: `AppointmentRepo` holds the SQL. updated_by and updated_at come from A-16 (C10).
- CO-4: the guard at C5 and `DAY_MS` at C8. The actor stays in the service per Q-02 (C4).
- CO-5: hourly and in-process per A-10 (C9).
- CO-6: the web status type in web/src/api/types.ts.
- CO-7: the label comes from STATUS_LABEL (C7).
- CO-8: the actions block keys on the open status.

## Assumed
None.

## Unknown
None. Local type-check and lint passed.

## Open questions
None. Q-01 and Q-02 were answered by eng-dffd (approve).
