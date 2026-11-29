---
schema: design.v1
run_id: run_01M8JTTN1G0HQ0CPNFSBX6JW7Q
step: design
attempt: 2
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/split.md
    sha256: 347fa6f694ccaca3ba680897bbc0c4206d5c4e8096627f95d576198a17695ff2
  - path: artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md
    sha256: 2c238bfe7ff64d1de9d354a862232759a85d2fbd47fd1fc399fee63535ae6f47
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
  - path: context/generated/api-inventory.json
    sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
resolves:
  - id: F-1
    how: "CO-1 now also widens the appointment_event event check with STALE."
  - id: F-2
    how: "New component CO-9 makes AppointmentRepo.move set status SCHEDULED."
  - id: F-3
    how: "EP-2 now names the detail history array history[] as declared in AppointmentDetail."
claims:
  - id: C1
    text: "Appointment status today is one of `SCHEDULED`, COMPLETED, CANCELLED or NO_SHOW."
    cites: ["context/data-model.md#appointments"]
  - id: C2
    text: "Every appointment change is recorded in `appointment_event` with time and actor."
    cites: ["context/data-model.md#appointments"]
  - id: C3
    text: "No `background jobs` exist yet; clean-ups would be the first."
    cites: ["context/architecture.md#open-points"]
  - id: C4
    text: "Stale is applied by a `Background job`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-01"]
  - id: C5
    text: "The stale window ends `24h after start time`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-02"]
  - id: C6
    text: "`Staff can still close it`: Stale appointments stay completable, cancellable, markable No-show and reschedulable."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: C7
    text: "The automatic change is recorded with the actor `system`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-04"]
  - id: C8
    text: "The API status type `AppointmentStatus` is declared in api/src/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentStatus"]
  - id: C9
    text: "The web status type `AppointmentStatus` is declared in web/src/api/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:AppointmentStatus"]
  - id: C10
    text: "Appointment SQL lives in `AppointmentRepo` in api/src/repositories/appointmentRepo.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo"]
  - id: C11
    text: "Appointment rules live in `AppointmentService` in api/src/services/appointmentService.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService"]
  - id: C12
    text: "Status labels are rendered by `StatusBadge` in web/src/components/StatusBadge.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]
  - id: C13
    text: "The appointment page with its actions is `AppointmentDetailPage`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentDetailPage.tsx:AppointmentDetailPage"]
  - id: C14
    text: "The process entry point api/src/server.ts declares `shutdown`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/server.ts:shutdown"]
  - id: C15
    text: "The history entry type `AppointmentEvent` is declared in api/src/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentEvent"]
  - id: C16
    text: "Database changes are new SQL files named `YYYYMMDDTHHMMSS__what.sql`, never edits to merged ones."
    cites: ["context/conventions.md#database-changes"]
  - id: C17
    text: "`One process` serves both the API and the built web app in the shared environment."
    cites: ["context/system-baseline.md#modules"]
  - id: C18
    text: "Exclusion constraints forbid `overlapping Scheduled` appointments per doctor and per patient."
    cites: ["context/architecture.md#double-booking"]
  - id: C19
    text: "appointment_event has a non-null `actor` column."
    cites: ["context/generated/db-schema.json#column:appointment_event.actor"]
  - id: C20
    text: "The status CHECK constraint is defined in `db/migrations/20261016T090300__create_appointments.sql`; a new migration widens it to add STALE."
    cites: ["context/generated/db-schema.json#column:appointment.status", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-08"]
  - id: C21
    text: "The Stale job logic lives in `api/src/services` (an AppointmentService method); api/src/server.ts starts it."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-09"]
  - id: C22
    text: "The `Actor` interface can carry a fixed system actor id for the job without changing identify or requirePermission."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/auth/identity.ts:Actor", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-10"]
  - id: C23
    text: "The job runs `Every hour`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-05"]
  - id: C24
    text: "The history event value for the change is `STALE`, upper case like the existing event names (replacing the lower-case stale first chosen)."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-11", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-06"]
  - id: C25
    text: "An appointment is Stale at `24h or later` after its start time (starts_at <= now - 24h)."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-07"]
  - id: C26
    text: "Transactions use the `inTransaction` helper in api/src/db.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/db.ts:inTransaction"]
  - id: C27
    text: "appointment_event.event has a CHECK limited to `BOOKED`, RESCHEDULED, CANCELLED, COMPLETED and NO_SHOW."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: C28
    text: "AppointmentRepo's move statement only sets `starts_at`, ends_at, updated_at and updated_by, not status."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L157"]
  - id: C29
    text: "AppointmentDetail exposes the appointment's events as `history`."
    cites: ["sample-system:api/src/types.ts#L131"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, CO-9, EP-1, EP-3, EP-4, EP-5, EP-6]
assumed: [EP-2]
unknown: []
questions: []
components:
  - id: CO-1
    name: "Migration <UTC timestamp>__add_stale_status.sql widening the status and event checks"
    module: module:sample-system:db
    change: new
    cites: ["context/conventions.md#database-changes", "context/generated/db-schema.json#column:appointment.status", "sample-system:db/migrations/20261016T090300__create_appointments.sql#L35", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-08", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-11"]
  - id: CO-2
    name: "AppointmentStatus (api/src/types.ts) gains 'STALE'"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentStatus"]
  - id: CO-3
    name: "AppointmentRepo.markStale(now, actor) with STALE history events"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-04", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-06", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-07", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-10", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-11"]
  - id: CO-4
    name: "AppointmentService.markStale(now); closing actions accept STALE"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-09"]
  - id: CO-5
    name: "api/src/server.ts starts an hourly timer calling AppointmentService.markStale and clears it in shutdown"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/server.ts:shutdown", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-01", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-05", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-09"]
  - id: CO-6
    name: "AppointmentStatus (web/src/api/types.ts) gains 'STALE'"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:AppointmentStatus"]
  - id: CO-7
    name: "StatusBadge shows the label Stale for STALE"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]
  - id: CO-8
    name: "AppointmentDetailPage offers Complete, No-show, Cancel and Reschedule for STALE as for SCHEDULED"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentDetailPage.tsx:AppointmentDetailPage", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: CO-9
    name: "AppointmentRepo.move also sets status = 'SCHEDULED'"
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L157", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/appointments
    change: changed
    fields:
      - {name: "items[].status", type: string, nullable: false, format: "one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE", example: "STALE", status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments", "context/data-model.md#appointments"]
  - id: EP-2
    method: GET
    path: /api/appointments/:id
    change: changed
    fields:
      - {name: status, type: string, nullable: false, format: "one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE", example: "STALE", status: known}
      - {name: "history[].event", type: string, nullable: false, format: "one of BOOKED, RESCHEDULED, CANCELLED, COMPLETED, NO_SHOW, STALE", example: "STALE", status: assumed}
      - {name: "history[].actor", type: string, nullable: false, format: "actor id; 'system' for the automatic change", example: "system", status: assumed}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id", "sample-system:api/src/types.ts#L131", "context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentEvent", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-04", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-06", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-11"]
  - id: EP-3
    method: POST
    path: /api/appointments/:id/complete
    change: changed
    fields:
      - {name: status, type: string, nullable: false, format: "COMPLETED after success; request now also accepted when the appointment is STALE", example: "COMPLETED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/complete", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: EP-4
    method: POST
    path: /api/appointments/:id/no-show
    change: changed
    fields:
      - {name: status, type: string, nullable: false, format: "NO_SHOW after success; request now also accepted when the appointment is STALE", example: "NO_SHOW", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/no-show", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: EP-5
    method: POST
    path: /api/appointments/:id/cancel
    change: changed
    fields:
      - {name: status, type: string, nullable: false, format: "CANCELLED after success, with cancellation_reason set; request now also accepted when the appointment is STALE", example: "CANCELLED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/cancel", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: EP-6
    method: POST
    path: /api/appointments/:id/reschedule
    change: changed
    fields:
      - {name: status, type: string, nullable: false, format: "SCHEDULED after success at the new starts_at; request now also accepted when the appointment is STALE", example: "SCHEDULED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule", "sample-system:api/src/repositories/appointmentRepo.ts#L157", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
answers:
  - id: A-05
    kind: question
    about: Q-01
    answer: "Every hour"
    decides: [CO-5, C23]
  - id: A-06
    kind: question
    about: Q-02
    answer: "stale (proposed default)"
    decides: [C24]
  - id: A-07
    kind: question
    about: Q-03
    answer: "Yes, at 24h or later (proposed default)"
    decides: [CO-3, C25]
  - id: A-08
    kind: assumption
    about: C20
    answer: "Yes, confirm"
    decides: [C20, CO-1]
  - id: A-09
    kind: assumption
    about: C21
    answer: "Put it in api/src/services"
    decides: [C21, CO-4, CO-5]
  - id: A-10
    kind: assumption
    about: C22
    answer: "Yes, confirm"
    decides: [C22, CO-3]
  - id: A-11
    kind: question
    about: Q-04
    answer: "STALE (proposed default)"
    decides: [C24, CO-1, CO-3, EP-2]
---
# Design: HMS-34

## Overview
A new status STALE is added end to end: a migration widens both the appointment status check and
the appointment_event event check (CO-1, C20, C27), both status types gain the value (CO-2, CO-6),
and the web shows it (CO-7). Marking is the system's first background job (C3, C4):
AppointmentService.markStale (CO-4) calls AppointmentRepo.markStale (CO-3), which in one transaction
moves every SCHEDULED appointment with starts_at <= now - 24h to STALE and writes an appointment_event
`STALE` with actor `system` (C5, C7, C24, C25). api/src/server.ts runs it every hour and stops it on
shutdown (CO-5, C23). Staff can still complete, mark No-show, cancel or reschedule a Stale appointment
(CO-4, CO-8, C6); AppointmentRepo.move today changes only the times (C28), so CO-9 makes it set status
SCHEDULED too, and the existing exclusion constraints then apply again (C18).

Trade-offs:
- An in-process timer needs no new infrastructure and fits the single process (C17); a second instance would run the job twice, which the idempotent UPDATE makes harmless.
- Hourly runs (A-05) are cheap but an appointment can stay Scheduled for up to an hour past its window; tests call markStale with a fixed `now` instead of waiting.
- Doing the UPDATE and the event INSERT in one transaction (C26) keeps status and history consistent at the cost of a slightly longer lock on the touched rows.
- Setting status in move (CO-9) is a no-op for an already Scheduled row, so normal reschedules are unchanged.

Resolved from review:
- F-1: CO-1 now also widens the appointment_event event check with STALE.
- F-2: New component CO-9 makes AppointmentRepo.move set status SCHEDULED.
- F-3: EP-2 now names the detail history array history[] as declared in AppointmentDetail.

Story mapping:
- S-1 (marked Stale automatically): CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, EP-1, EP-2.
- S-2 (completed or rescheduled in time stay as they are): CO-3 (only SCHEDULED rows past the window change), EP-3, EP-6.
- S-3 (staff close or reschedule a Stale appointment): CO-4, CO-8, CO-9, EP-3, EP-4, EP-5, EP-6.

## Components
- CO-1 (new, db): migration `<UTC timestamp>__add_stale_status.sql` drops and re-adds the appointment status check and the appointment_event event check, each with STALE added (C16, C20, C27, A-11).
- CO-2 (changed, api): `AppointmentStatus` in api/src/types.ts gains 'STALE' (C8).
- CO-3 (changed, api): `AppointmentRepo.markStale(now, actor)`: one transaction; SCHEDULED rows with starts_at <= now - 24h become STALE with updated_by system; one appointment_event `STALE` per row with actor system (C10, C19, C22, C24, C25).
- CO-4 (changed, api): `AppointmentService.markStale(now)` for the job; complete, no-show, cancel and reschedule accept STALE as well as SCHEDULED (C11, C21, C6).
- CO-5 (changed, api): api/src/server.ts starts an hourly timer calling markStale and clears it in shutdown (C14, C21, C23).
- CO-6 (changed, web): `AppointmentStatus` in web/src/api/types.ts gains 'STALE' (C9).
- CO-7 (changed, web): `StatusBadge` shows "Stale" for STALE (C12).
- CO-8 (changed, web): `AppointmentDetailPage` offers Complete, No-show, Cancel and Reschedule for STALE (C13).
- CO-9 (changed, api): the AppointmentRepo move UPDATE also sets status = 'SCHEDULED', so a rescheduled Stale appointment is Scheduled again (C28).
- EP-1 (changed) GET /api/appointments: `items[].status` string, not null, one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE; example "STALE".
- EP-2 (changed) GET /api/appointments/:id: `status` as EP-1; `history[].event` string, not null, one of BOOKED, RESCHEDULED, CANCELLED, COMPLETED, NO_SHOW, STALE, example "STALE"; `history[].actor` string, not null, example "system" (C29).
- EP-3 (changed) POST /api/appointments/:id/complete: also accepted for STALE; `status` becomes "COMPLETED".
- EP-4 (changed) POST /api/appointments/:id/no-show: also accepted for STALE; `status` becomes "NO_SHOW".
- EP-5 (changed) POST /api/appointments/:id/cancel: also accepted for STALE; `status` becomes "CANCELLED" with the reason stored.
- EP-6 (changed) POST /api/appointments/:id/reschedule: also accepted for STALE; `status` becomes "SCHEDULED" at the new start (CO-9).

## Known
- CO-1: migration convention (C16), confirmed status check (C20, A-08) and the event check (C27); value from A-11.
- CO-2, CO-6: status types located by sym facts (C8, C9).
- CO-3: repository located (C10); event value, boundary and actor from A-11, A-07, A-04, A-10.
- CO-4: service located (C11); placement from A-09; reopened actions from A-03.
- CO-5: server.ts located (C14); hourly from A-05; started from server.ts per A-09.
- CO-7, CO-8: web components located (C12, C13).
- CO-9: move statement read at the pinned SHA (C28).
- EP-1, EP-3, EP-4, EP-5, EP-6: existing routes in the api inventory; status values from C1 plus STALE.

## Assumed
- EP-2: the history array is `history` (C29); the entry fields `event` and `actor` follow the appointment_event columns (C15, C19) and keep those single-word names in the camelCase `AppointmentEvent`; implement must confirm.

## Unknown
None. The glossary entry for Stale stays open as runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/open-questions.md#q-05 (non-blocking, tech lead); the design does not depend on it.

## Open questions
None new.

Answered in the IDE:
- A-05: Q-01 how often the job runs → "Every hour". Decides CO-5, C23.
- A-06: Q-02 event name for the change → "stale (proposed default)". Decides C24; superseded in case by A-11.
- A-07: Q-03 is it Stale at exactly 24h → "Yes, at 24h or later (proposed default)". Decides CO-3, C25.
- A-08: C20 status check constraint in the create_appointments migration → "Yes, confirm". Decides C20, CO-1.
- A-09: C21 job location → "Put it in api/src/services". Decides C21, CO-4, CO-5.
- A-10: C22 Actor can carry a system actor id → "Yes, confirm". Decides C22, CO-3.
- A-11: Q-04 event value given the upper-case event check → "STALE (proposed default)". Decides C24, CO-1, CO-3, EP-2.
