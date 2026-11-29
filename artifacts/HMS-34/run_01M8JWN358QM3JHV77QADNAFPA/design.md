---
schema: design.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
step: design
attempt: 2
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/split.md
    sha256: 763a29e3381fe52dfa0f12c6433e5e8610ec7e7f3f0398d5ca917395c6d37d5a
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/req.md
    sha256: f2056e9e84138bbbb7e0c17574870a120883a00ea8ad6ece1f43a9c2c6eb0e2b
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
claims:
  - id: C1
    text: "`No background jobs exist yet` in the system; the Stale sweep is the first."
    cites: ["context/architecture.md#open-points"]
  - id: C2
    text: "The API status type AppointmentStatus is declared in `api/src/types.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentStatus"]
  - id: C3
    text: "The web status type AppointmentStatus is declared in `web/src/api/types.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:AppointmentStatus"]
  - id: C4
    text: "AppointmentRepo holds the appointment SQL in `api/src/repositories/appointmentRepo.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo"]
  - id: C5
    text: "AppointmentService holds the appointment rules in `api/src/services/appointmentService.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService"]
  - id: C6
    text: "The API process entry point with its shutdown handler is `api/src/server.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/server.ts:shutdown"]
  - id: C7
    text: "A one-day constant `DAY_MS` already exists in api/src/lib/time.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/lib/time.ts:DAY_MS"]
  - id: C8
    text: "The request actor type Actor is declared in `api/src/auth/identity.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/auth/identity.ts:Actor"]
  - id: C9
    text: "appointment.`status` is a text column whose CHECK constraint lists the four statuses, so a new migration replaces it to allow STALE (confirmed in A-09)."
    cites: ["context/generated/db-schema.json#column:appointment.status", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-09"]
  - id: C10
    text: "appointment_event has columns event, from_starts_at, to_starts_at, note, `actor` and at."
    cites: ["context/generated/db-schema.json#column:appointment_event.actor"]
  - id: C11
    text: "appointment_event.at has a database default (default_kind `function`), so the sweep's insert takes the time it ran."
    cites: ["context/generated/db-schema.json#column:appointment_event.at"]
  - id: C12
    text: "The status label component is `web/src/components/StatusBadge.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]
  - id: C13
    text: "The appointment page with the close and reschedule actions is `web/src/pages/AppointmentDetailPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentDetailPage.tsx:AppointmentDetailPage"]
  - id: C14
    text: "The appointment routes live in `api/src/routes/appointments.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments"]
  - id: C15
    text: "Database `exclusion constraints` forbid overlapping Scheduled appointments only, so a Stale appointment no longer holds its slot."
    cites: ["context/architecture.md#double-booking"]
  - id: C16
    text: "New migrations are new files named `YYYYMMDDTHHMMSS__what.sql`."
    cites: ["context/conventions.md#database-changes"]
  - id: C17
    text: "`Render` runs one web service process that serves the API, so one timer runs per deploy."
    cites: ["context/architecture.md#deployment-shape"]
  - id: C18
    text: "The user chose an `In-process timer` to apply Stale."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-06"]
  - id: C19
    text: "The Stale history event value is `STALE`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-07"]
  - id: C20
    text: "The Stale event records the time `When the sweep ran`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-08"]
  - id: C21
    text: "The sweep runs `Every hour, fixed` as a constant in code, with no setting."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-10"]
  - id: C22
    text: "The Stale change is recorded with the actor `system`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
  - id: C23
    text: "The product owner decided a rescheduled Stale appointment `Becomes Scheduled at the new time`, under the normal booking rules."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05"]
  - id: C24
    text: "Assumed: each history entry carries the AppointmentEvent fields event, actor and at, named like the columns; implement must confirm in `api/src/types.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentEvent"]
  - id: C25
    text: "Staff can still complete, no-show, cancel or reschedule a Stale appointment (`Fully changeable`)."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: C26
    text: "appointment_event.event has its own constraint `CHECK (event IN` listing BOOKED, RESCHEDULED, CANCELLED, COMPLETED and NO_SHOW, so the migration must also allow STALE there."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: C27
    text: "The appointment detail returns its events as `history: AppointmentEvent[];`."
    cites: ["sample-system:api/src/types.ts#L131"]
  - id: C28
    text: "The product owner decided S-1 AC1 may `Allow up to an hour late`: keep the hourly sweep only, with no read-time check."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-01"]
  - id: C29
    text: "AppointmentRepo.move runs `UPDATE appointment SET starts_at` with ends_at and updated_by only, so it must also set status SCHEDULED."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L157"]
  - id: C30
    text: "The list status filter validates against `APPOINTMENT_STATUSES`, which must gain STALE."
    cites: ["sample-system:api/src/types.ts#L5"]
  - id: C31
    text: "The service runs on Render's `plan: free`, where an idle service sleeps, so the timer pauses until a request wakes it."
    cites: ["sample-system:render.yaml#L9"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, CO-9, CO-10, EP-1, EP-3, EP-4, EP-5, EP-6]
assumed: [EP-2]
unknown: []
questions: []
resolves:
  - {id: F-1, how: "CO-1 now also replaces the appointment_event.event CHECK to allow STALE."}
  - {id: F-2, how: "EP-2 fields are now history[].event, history[].actor and history[].at."}
  - {id: F-3, how: "The EP-2 history fields are marked assumed, matching C24."}
  - {id: F-4, how: "The product owner allowed up to an hour of sweep latency for S-1 AC1."}
  - {id: F-5, how: "CO-3 now makes AppointmentRepo.move set status SCHEDULED."}
  - {id: F-6, how: "CO-2 now adds STALE to APPOINTMENT_STATUSES too."}
  - {id: F-7, how: "The overview states the idle-sleep delay of the free Render plan."}
components:
  - id: CO-1
    name: "Migration allowing STALE in both CHECKs"
    module: module:sample-system:db
    change: new
    cites: ["context/conventions.md#database-changes", "context/generated/db-schema.json#column:appointment.status", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-09", "sample-system:db/migrations/20261016T090300__create_appointments.sql#L35"]
  - id: CO-2
    name: "AppointmentStatus and APPOINTMENT_STATUSES gain STALE"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentStatus", "sample-system:api/src/types.ts#L5"]
  - id: CO-3
    name: "AppointmentRepo.markStale(cutoff, actor); move sets SCHEDULED"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo", "sample-system:api/src/repositories/appointmentRepo.ts#L157", "context/generated/db-schema.json#column:appointment_event.actor", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-07", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-08", "runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05"]
  - id: CO-4
    name: "AppointmentService.sweepStale(now)"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService", "context/generated/module-map.json#sym:sample-system:api/src/lib/time.ts:DAY_MS", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: CO-5
    name: "AppointmentService close and reschedule accept STALE"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02", "runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05"]
  - id: CO-6
    name: "Hourly Stale sweep timer in api/src/server.ts"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/server.ts:shutdown", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-06", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-10", "runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-01"]
  - id: CO-7
    name: "System actor value system in api/src/auth/identity.ts"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/auth/identity.ts:Actor", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-04", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
  - id: CO-8
    name: "Web AppointmentStatus gains STALE; StatusBadge shows Stale"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:AppointmentStatus", "context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]
  - id: CO-9
    name: "AppointmentDetailPage actions for Stale"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentDetailPage.tsx:AppointmentDetailPage", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: CO-10
    name: "Exclusion constraints on Scheduled appointments"
    module: module:sample-system:db
    change: existing
    cites: ["context/architecture.md#double-booking"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/appointments
    change: changed
    fields:
      - {name: "items[].status", type: string, nullable: false, format: "one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE; also accepted as the status filter", example: "STALE", status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments", "context/data-model.md#appointments", "sample-system:api/src/types.ts#L5"]
  - id: EP-2
    method: GET
    path: /api/appointments/:id
    change: changed
    fields:
      - {name: "status", type: string, nullable: false, format: "one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE", example: "STALE", status: known}
      - {name: "history[].event", type: string, nullable: false, format: "STALE for the Stale change", example: "STALE", status: assumed}
      - {name: "history[].actor", type: string, nullable: false, format: "system for the Stale change, staff otherwise", example: "system", status: assumed}
      - {name: "history[].at", type: string, nullable: false, format: "ISO 8601 instant in UTC, time the sweep ran", example: "2026-03-10T19:31:00.000Z", status: assumed}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id", "sample-system:api/src/types.ts#L131", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-07", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-08"]
  - id: EP-3
    method: POST
    path: /api/appointments/:id/complete
    change: changed
    fields:
      - {name: "status", type: string, nullable: false, format: "COMPLETED; now also accepted from STALE", example: "COMPLETED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/complete", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: EP-4
    method: POST
    path: /api/appointments/:id/no-show
    change: changed
    fields:
      - {name: "status", type: string, nullable: false, format: "NO_SHOW; now also accepted from STALE", example: "NO_SHOW", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/no-show", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: EP-5
    method: POST
    path: /api/appointments/:id/cancel
    change: changed
    fields:
      - {name: "status", type: string, nullable: false, format: "CANCELLED; now also accepted from STALE", example: "CANCELLED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/cancel", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: EP-6
    method: POST
    path: /api/appointments/:id/reschedule
    change: changed
    fields:
      - {name: "status", type: string, nullable: false, format: "SCHEDULED; a STALE appointment returns to SCHEDULED at the new time", example: "SCHEDULED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02", "runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05"]
answers:
  - id: A-06
    kind: question
    about: Q-01
    answer: "In-process timer"
    decides: [CO-6, C18]
    mismatch:
      text: "The architecture says no background jobs exist yet; the user decided the Stale sweep runs as an in-process timer, the first background job."
      cites: ["context/architecture.md#open-points"]
  - id: A-07
    kind: question
    about: Q-02
    answer: "STALE (proposed default)"
    decides: [CO-3, EP-2, C19]
  - id: A-08
    kind: question
    about: Q-03
    answer: "When the sweep ran"
    decides: [CO-3, EP-2, C20]
  - id: A-09
    kind: assumption
    about: C9
    answer: "Yes, confirm"
    decides: [C9, CO-1]
  - id: A-10
    kind: question
    about: Q-04
    answer: "Every hour, fixed: a constant in code, no setting"
    decides: [CO-6, C21]
    mismatch:
      text: "Story S-1 AC1 expects Stale at 01:01 local, one minute past 24h after start; with an hourly sweep the stored status changes at the next run, up to an hour later. The product owner then allowed that hour of latency (open question Q-01)."
      cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/split.md#item:S-1", "runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-01"]
---
# Design: HMS-34

## Overview
Stale becomes a stored status (CO-1, CO-2, CO-8). A sweep applies it: `AppointmentService.sweepStale(now)` (CO-4) computes the cutoff as now minus `DAY_MS` (C7), and `AppointmentRepo.markStale` (CO-3) changes every Scheduled appointment whose start is at or before that cutoff to STALE in one statement. In the same statement it writes `updated_by = system` and one `appointment_event` row per appointment with event `STALE`, actor `system` and the time the sweep ran (C19, C20, C22).

The migration (CO-1) replaces two CHECK constraints: the appointment status (C9) and the appointment_event event (C26). Without the second one, the Stale event insert would fail.

An in-process timer in `api/src/server.ts` runs the sweep once at start and then every hour, from a constant in code (CO-6, C18, C21). This is the first background job (C1). It needs no new infrastructure because it runs inside the one existing API process (C17).
Trade-off: an appointment shows Stale up to an hour after its deadline. The product owner accepted this for S-1 AC1 (C28). In exchange the system needs no read-time check, no new process and no setting.
Trade-off: on the free Render plan an idle service sleeps, so the timer stops until a request wakes the service (C31). The sweep that runs at start-up catches up on everything due at that point.
Trade-off: the sweep only touches rows still SCHEDULED, so it is idempotent. A second process, or a run that overlaps a staff action, does no harm.

Staff can still close or move a Stale appointment (CO-5, CO-9, C25). Rescheduling one sets it back to Scheduled at the new time, as the product owner decided (C23). For that, `AppointmentRepo.move` also sets status SCHEDULED (CO-3, C29), and the existing exclusion constraints then check it like any other booking (CO-10, C15).
`APPOINTMENT_STATUSES` gains STALE (CO-2, C30), so the list filter accepts status=STALE.
Completed, Cancelled and No-show rows are never touched because the sweep's filter is status SCHEDULED (REQ-5). An appointment marked Completed or rescheduled before the cutoff is no longer due, so it is never marked Stale (REQ-3, REQ-4).

Stories served: S-1 by CO-1 to CO-4 and CO-6; S-2 by CO-3 and CO-4 (filter on status and starts_at); S-3 by CO-3, CO-5, CO-8, CO-9 and EP-3 to EP-6; S-4 by CO-1, CO-3, CO-7 and EP-2.

Resolved review findings:
- F-1: CO-1 now also replaces the appointment_event.event CHECK to allow STALE.
- F-2: EP-2 fields are now history[].event, history[].actor and history[].at.
- F-3: The EP-2 history fields are marked assumed, matching C24.
- F-4: The product owner allowed up to an hour of sweep latency for S-1 AC1.
- F-5: CO-3 now makes AppointmentRepo.move set status SCHEDULED.
- F-6: CO-2 now adds STALE to APPOINTMENT_STATUSES too.
- F-7: The overview states the idle-sleep delay of the free Render plan.

## Components
- CO-1 (new, db): a migration file named per `YYYYMMDDTHHMMSS__what.sql` that replaces the appointment status CHECK and the appointment_event event CHECK so both allow STALE (C9, C16, C26).
- CO-2 (changed, api): `AppointmentStatus` and `APPOINTMENT_STATUSES` in api/src/types.ts gain STALE (C2, C30).
- CO-3 (changed, api): `AppointmentRepo.markStale(cutoff, actor)`, a single UPDATE of SCHEDULED rows with starts_at at or before the cutoff, which sets STALE and updated_by and inserts one appointment_event per changed row (event STALE, actor system, at = database default). `move` also sets status SCHEDULED (C4, C10, C11, C29).
- CO-4 (changed, api): `AppointmentService.sweepStale(now)`, which sets cutoff = now minus DAY_MS and calls markStale with the system actor inside one transaction (C5, C7).
- CO-5 (changed, api): complete, no-show, cancel and reschedule accept STALE as well as SCHEDULED; reschedule leaves the appointment SCHEDULED (C5, C23, C25).
- CO-6 (changed, api): a timer in api/src/server.ts that runs sweepStale at start and then every hour (constant in code), cleared in `shutdown` (C6, C18, C21, C28).
- CO-7 (changed, api): the system actor value `system` next to `Actor` in api/src/auth/identity.ts, used only by the sweep, never by requests (C8, C22).
- CO-8 (changed, web): `AppointmentStatus` in web/src/api/types.ts gains STALE (and any web status list next to it; implement confirms), and StatusBadge shows "Stale" (C3, C12).
- CO-9 (changed, web): AppointmentDetailPage shows the complete, no-show, cancel and reschedule actions for Stale as for Scheduled (C13).
- CO-10 (existing, db): the exclusion constraints on Scheduled appointments (C15).
- EP-1 (changed): GET /api/appointments. Field `items[].status` (string, not null): one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE, also accepted as the status filter; example "STALE" (C14, C30).
- EP-2 (changed): GET /api/appointments/:id. Field `status` as in EP-1. The events come back as `history` (C27). Field `history[].event` (string, not null): "STALE" for the Stale change. Field `history[].actor` (string, not null): "system" for the Stale change, "staff" otherwise. Field `history[].at` (string, not null): ISO 8601 instant in UTC, the time the sweep ran; example "2026-03-10T19:31:00.000Z". The three history fields are assumed (C24).
- EP-3 (changed): POST /api/appointments/:id/complete. Field `status` = COMPLETED, now also accepted from STALE.
- EP-4 (changed): POST /api/appointments/:id/no-show. Field `status` = NO_SHOW, now also accepted from STALE.
- EP-5 (changed): POST /api/appointments/:id/cancel. Field `status` = CANCELLED, now also accepted from STALE.
- EP-6 (changed): POST /api/appointments/:id/reschedule. Field `status` = SCHEDULED; a STALE appointment returns to SCHEDULED at the new time (C23).

## Known
- CO-1: migration convention C16, the status constraint confirmed in A-09 (C9) and the event constraint C26.
- CO-2, CO-3, CO-4, CO-6, CO-7, CO-8, CO-9: each file and type is proven by a module-map symbol fact or a product code line (C2 to C8, C12, C13, C29, C30).
- CO-5 and EP-6: reschedule behaviour decided by the product owner (C23).
- CO-10: architecture, double-booking (C15).
- EP-1, EP-3, EP-4, EP-5: existing routes in the api inventory (C14); values decided in A-02 and A-05.

## Assumed
- EP-2 (claim C24): each history entry carries fields named event, actor and at, like the appointment_event columns. Basis: the AppointmentEvent type in api/src/types.ts, returned as `history` (C27); implement must confirm.

## Unknown
None.

## Open questions
No open questions. Answered in the open-questions file of this run:
- runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-01 (product owner): allow up to an hour of sweep latency, keeping the hourly sweep only (C28).
- runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05 (product owner): a rescheduled Stale appointment becomes Scheduled at the new time (C23).
- runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-04 (tech lead): the tech lead edits the glossary when the PR is merged.

Answered in the IDE:
- A-06: Q-01, how to apply Stale. Answer "In-process timer". Decides CO-6 and C18. Mismatch: the architecture says no background jobs exist yet; this is the first.
- A-07: Q-02, the history event value. Answer "STALE (proposed default)". Decides CO-3, EP-2 and C19.
- A-08: Q-03, the time on the Stale event. Answer "When the sweep ran". Decides CO-3, EP-2 and C20.
- A-09: C9, the status CHECK constraint needs a new migration. Answer "Yes, confirm". Decides C9 and CO-1.
- A-10: Q-04, the sweep interval. Answer "Every hour, fixed: a constant in code, no setting". Decides CO-6 and C21. Mismatch: story S-1 AC1 expects Stale one minute past the deadline, but the stored status changes at the next hourly run. The product owner then allowed that hour of latency.
