---
schema: design.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: design
attempt: 2
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/split.md
    sha256: 887c542df0a1bd3b9a134adcf43488a606d20d6ad25c00b5c25b9e7de35a5422
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/req.md
    sha256: ba3529714b24ebba642d3caed302bebc567a6ed5bd0c819ac0164c0209ba8c4c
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
    text: "The API status type `AppointmentStatus` is declared in api/src/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentStatus"]
  - id: C2
    text: "The web status type `AppointmentStatus` is declared in web/src/api/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:AppointmentStatus"]
  - id: C3
    text: "Appointment rules live in `AppointmentService` in api/src/services/appointmentService.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService"]
  - id: C4
    text: "The job logic is a `markStale` function in api/src/services/appointmentService.ts; api/src/server.ts starts it hourly and stops it on shutdown; no new file."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-13", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-10", "context/generated/module-map.json#sym:sample-system:api/src/server.ts:shutdown"]
  - id: C5
    text: "The status CHECK is at line 10 of the appointments migration, and a new migration must also widen the `appointment_event.event` CHECK (line 35) to allow STALE."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-14", "context/generated/db-schema.json#table:appointment_event"]
  - id: C6
    text: "The SQL for the Stale update goes in `AppointmentRepo` in api/src/repositories/appointmentRepo.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-15"]
  - id: C7
    text: "Statuses are shown by `StatusBadge` in web/src/components/StatusBadge.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]
  - id: C8
    text: "The appointment page with its actions is `AppointmentDetailPage` in web/src/pages/AppointmentDetailPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentDetailPage.tsx:AppointmentDetailPage"]
  - id: C9
    text: "Completing exists as `/api/appointments/:id/complete`."
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/complete"]
  - id: C10
    text: "No-show exists as `/api/appointments/:id/no-show`."
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/no-show"]
  - id: C11
    text: "Cancelling exists as `/api/appointments/:id/cancel`."
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/cancel"]
  - id: C12
    text: "Rescheduling exists as `/api/appointments/:id/reschedule`."
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule"]
  - id: C13
    text: "The appointment list exists as `/api/appointments`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments"]
  - id: C14
    text: "The appointment detail exists as `/api/appointments/:id`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id"]
  - id: C15
    text: "Every appointment_event row has a text `actor` column."
    cites: ["context/generated/db-schema.json#column:appointment_event.actor"]
  - id: C16
    text: "SQL lives in `api/src/repositories` and rules in api/src/services."
    cites: ["context/conventions.md#code-layout"]
  - id: C17
    text: "Database changes are `New SQL files only`, named with a UTC timestamp."
    cites: ["context/conventions.md#database-changes"]
  - id: C18
    text: "`exclusion constraints` forbid overlapping Scheduled appointments per doctor and per patient, and the service turns them into 409 responses."
    cites: ["context/architecture.md#double-booking"]
  - id: C19
    text: "Instants are stored in `UTC`; local days use the hospital time zone."
    cites: ["context/architecture.md#time-and-slots"]
  - id: C20
    text: "Render runs migrate, `seed-if-empty` and the API in one service."
    cites: ["context/architecture.md#deployment-shape"]
  - id: C21
    text: "The Stale marking is recorded with actor `system`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-04"]
  - id: C22
    text: "The appointment_event.event value for the marking is `STALE`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-11"]
  - id: C23
    text: "The Stale glossary entry goes in `context/glossary.md`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-12"]
  - id: C24
    text: "Event rows are typed as `AppointmentEvent` in api/src/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentEvent"]
  - id: C25
    text: "When the job marks an appointment Stale it sets updated_by to `system` and updated_at to the job's now."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-16"]
  - id: C26
    text: "The Stale glossary entry is added by the context `Owner` as a context update outside this change."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-17"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, EP-1, EP-3, EP-4, EP-5, EP-6]
assumed: [EP-2]
unknown: []
questions: []
resolves:
  - id: F-1
    how: "CO-3 sets appointment.updated_by to system and updated_at to the job's now, per A-16."
  - id: F-2
    how: "Per A-17, S-6 is delivered as a context update of context/glossary.md by its owner, outside the product change."
components:
  - id: CO-1
    name: "Migration __appointment_stale_status.sql (widen status and event CHECKs)"
    module: module:sample-system:db
    change: new
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-14", "context/conventions.md#database-changes"]
  - id: CO-2
    name: "AppointmentStatus (api/src/types.ts): add STALE"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentStatus"]
  - id: CO-3
    name: "AppointmentRepo.markStale(now) in api/src/repositories/appointmentRepo.ts"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-15", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-11", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-04", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-16"]
  - id: CO-4
    name: "AppointmentService: markStale(now) and STALE transitions"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/appointmentService.ts:AppointmentService", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-13", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-03", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-09"]
  - id: CO-5
    name: "api/src/server.ts: start an in-process hourly timer that calls AppointmentService.markStale, and clear it in shutdown"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/server.ts:shutdown", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-10", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-13"]
  - id: CO-6
    name: "AppointmentStatus (web/src/api/types.ts): add STALE"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:AppointmentStatus"]
  - id: CO-7
    name: "StatusBadge (web/src/components/StatusBadge.tsx): show STALE with the label Stale"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]
  - id: CO-8
    name: "AppointmentDetailPage: actions for STALE"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentDetailPage.tsx:AppointmentDetailPage", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-03"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/appointments
    change: changed
    fields:
      - {name: "items[].status", type: string, nullable: false, format: "one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE", example: "STALE", status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-14"]
  - id: EP-2
    method: GET
    path: /api/appointments/:id
    change: changed
    fields:
      - {name: "status", type: string, nullable: false, format: "one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE", example: "STALE", status: known}
      - {name: "events[].event", type: string, nullable: false, format: "STALE for the marking", example: "STALE", status: assumed}
      - {name: "events[].actor", type: string, nullable: false, format: "system for the marking", example: "system", status: assumed}
      - {name: "events[].at", type: string, nullable: false, format: "ISO 8601 instant in UTC", example: "2026-11-11T20:31:00Z", status: assumed}
    cites: ["context/generated/api-inventory.json#http:GET:/api/appointments/:id", "context/generated/module-map.json#sym:sample-system:api/src/types.ts:AppointmentEvent", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-11", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-04"]
  - id: EP-3
    method: POST
    path: /api/appointments/:id/complete
    change: changed
    fields:
      - {name: "status (response)", type: string, nullable: false, format: "COMPLETED, now also from STALE", example: "COMPLETED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/complete", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-03"]
  - id: EP-4
    method: POST
    path: /api/appointments/:id/no-show
    change: changed
    fields:
      - {name: "status (response)", type: string, nullable: false, format: "NO_SHOW, now also from STALE", example: "NO_SHOW", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/no-show", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-03"]
  - id: EP-5
    method: POST
    path: /api/appointments/:id/cancel
    change: changed
    fields:
      - {name: "status (response)", type: string, nullable: false, format: "CANCELLED, now also from STALE; reason still required", example: "CANCELLED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/cancel", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-03"]
  - id: EP-6
    method: POST
    path: /api/appointments/:id/reschedule
    change: changed
    fields:
      - {name: "status (response)", type: string, nullable: false, format: "SCHEDULED after a reschedule from STALE", example: "SCHEDULED", status: known}
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-09"]
answers:
  - id: A-10
    kind: question
    about: Q-01
    answer: "In-process, hourly"
    decides: [CO-5, C4]
  - id: A-11
    kind: question
    about: Q-02
    answer: "STALE (proposed default)"
    decides: [CO-3, C22]
  - id: A-12
    kind: question
    about: Q-03
    answer: "context/glossary.md (proposed default)"
    decides: [C23]
  - id: A-13
    kind: assumption
    about: C4
    answer: "Put the job logic in api/src/services/appointmentService.ts (a markStale function); server.ts starts it hourly and stops it on shutdown; no new file"
    decides: [C4, CO-4, CO-5]
  - id: A-14
    kind: assumption
    about: C5
    answer: "Yes: the status CHECK is at line 10 (line 17 is the cancellation rule). The new migration must also widen the appointment_event.event CHECK (line 35) to allow STALE."
    decides: [C5, CO-1]
    mismatch:
      text: "The data model cites line 17 of the appointments migration for the status values; the user said the status CHECK is at line 10 (line 17 is the cancellation rule) and the event CHECK at line 35 must be widened too."
      cites: ["context/data-model.md#appointments"]
  - id: A-15
    kind: assumption
    about: C6
    answer: "Yes, confirm"
    decides: [C6, CO-3]
  - id: A-16
    kind: question
    about: Q-04
    answer: "system and now (proposed default)"
    decides: [C25, CO-3]
  - id: A-17
    kind: question
    about: Q-05
    answer: "Owner edits it (proposed default)"
    decides: [C26]
---
# Design: HMS-34

## Overview
Stale becomes a fifth stored status. A new migration (CO-1) widens the `appointment.status` and `appointment_event.event` CHECKs to allow STALE (C5, C17). `AppointmentService.markStale(now)` (CO-4) runs `AppointmentRepo.markStale(now)` (CO-3) in one transaction. That sets STALE on every SCHEDULED row whose `starts_at` is at or before now minus 24h, and writes one `appointment_event` per row with event `STALE` and actor `system` (C21, C22). `api/src/server.ts` (CO-5) calls it from an in-process hourly timer and clears the timer on shutdown (C4).

The service's complete, no-show, cancel and reschedule paths accept STALE as well as SCHEDULED (CO-4). A reschedule from STALE writes status SCHEDULED, so the existing exclusion constraints and booking checks guard the new time (C18). The web app adds STALE to its status type (CO-6), shows a Stale badge (CO-7), and offers the same actions on a Stale appointment as on a Scheduled one (CO-8). The glossary entry goes in `context/glossary.md` in the companion repo (C23), and its owner adds it as a context update outside the product change (C26).

Resolves F-1: CO-3 sets appointment.updated_by to system and updated_at to the job's now, per A-16.

Resolves F-2: Per A-17, S-6 is delivered as a context update of context/glossary.md by its owner, outside the product change.

Trade-offs:
- **An in-process hourly timer** (A-10) adds no infrastructure: one Render service runs the API (C20). The cost is that an appointment can turn Stale up to an hour after the 24h mark, and the job runs in every API instance. The UPDATE only touches rows still SCHEDULED, so a second run finds nothing to change.
- **The cut-off is compared on UTC instants** (`starts_at` at or before now minus 24h; C19), not on local days. This matches REQ-2 and S-1 AC2, at the cost that "24h" ignores the local day boundary.
- **The status is stored rather than computed on read** (A-02). Lists, filters and the dashboard see one value, but data goes stale between job runs.
- **Tests call `markStale(now)` with a fixed now** rather than waiting for the timer. This keeps the time-boundary ACs exact.

## Components
- CO-1 (new, db): migration `<UTC timestamp>__appointment_stale_status.sql`. It widens the appointment.status CHECK (line 10) and the appointment_event.event CHECK (line 35) to allow STALE. Implement must confirm the constraint names.
- CO-2 (changed, api): `AppointmentStatus` in api/src/types.ts gains STALE (C1).
- CO-3 (changed, api): new `AppointmentRepo.markStale(now)` (C6). It runs the UPDATE … RETURNING on SCHEDULED rows with `starts_at` at or before now minus 24h, plus one event insert per row (event STALE, actor system). The UPDATE also sets updated_by to system and updated_at to the job's now (C25).
- CO-4 (changed, api): `AppointmentService` (C3).
  - New `markStale(now)` runs CO-3 in one transaction.
  - The status guard for complete, no-show, cancel and reschedule allows SCHEDULED or STALE.
  - Reschedule sets SCHEDULED.
  - Cancel still requires a reason.
- CO-5 (changed, api): api/src/server.ts starts an hourly timer calling `markStale` and clears it in `shutdown`.
- CO-6 (changed, web): `AppointmentStatus` in web/src/api/types.ts gains STALE (C2).
- CO-7 (changed, web): `StatusBadge` shows STALE as "Stale" (C7).
- CO-8 (changed, web): `AppointmentDetailPage` offers Complete, No-show, Reschedule and Cancel for STALE (C8).
- EP-1 (changed) GET /api/appointments (C13):
  - `items[].status`: string, not null, one of SCHEDULED, COMPLETED, CANCELLED, NO_SHOW, STALE; example "STALE".
- EP-2 (changed) GET /api/appointments/:id (C14):
  - `status`: string, same enum; example "STALE".
  - `events[].event`: string; example "STALE" (assumed name).
  - `events[].actor`: string; example "system" (assumed name).
  - `events[].at`: ISO 8601 UTC instant; example "2026-11-11T20:31:00Z" (assumed name).
- EP-3 (changed) POST /api/appointments/:id/complete (C9): it now also accepts a STALE appointment. Response `status` is "COMPLETED".
- EP-4 (changed) POST /api/appointments/:id/no-show (C10): it now also accepts STALE. Response `status` is "NO_SHOW".
- EP-5 (changed) POST /api/appointments/:id/cancel (C11): it now also accepts STALE, and the reason is still required. Response `status` is "CANCELLED".
- EP-6 (changed) POST /api/appointments/:id/reschedule (C12): it now also accepts STALE, and a conflict stays a 409 (C18).
  - Response `status`: "SCHEDULED" after a reschedule from STALE.

Stories served:
- S-1: CO-1, CO-2, CO-3, CO-4, CO-5, CO-7, EP-1, EP-2.
- S-2: CO-3. Only SCHEDULED rows are touched.
- S-3: CO-3. Reschedule moves `starts_at`, so the cut-off uses the new start.
- S-4: CO-4, CO-8, EP-3, EP-4, EP-5.
- S-5: CO-4, CO-8, EP-6.
- S-6: no product component. The owner of context/glossary.md adds the entry as a context update (A-17, C26).

## Known
- CO-1: A-14 confirmed the CHECKs and their lines. Conventions require a new SQL file (C17).
- CO-2: the `AppointmentStatus` sym fact (C1).
- CO-3: the `AppointmentRepo` sym fact, confirmed in A-15 (C6). The event value comes from A-11 and the actor from A-04.
- CO-4: the `AppointmentService` sym fact (C3). A-13 places markStale here. A-03 and A-09 decide the transitions.
- CO-5: the `shutdown` sym fact in api/src/server.ts. A-10 sets the hourly schedule, and A-13 has server.ts start and stop it.
- CO-6: the web `AppointmentStatus` sym fact (C2).
- CO-7: the `StatusBadge` sym fact (C7).
- CO-8: the `AppointmentDetailPage` sym fact (C8), with A-03.
- EP-1: an existing route (C13). The STALE value comes from A-14.
- EP-3, EP-4, EP-5: existing routes (C9, C10, C11), with A-03.
- EP-6: an existing route (C12), with A-09.

## Assumed
- EP-2: the detail response carries its history as `events[]` with `event`, `actor` and `at`. Basis: `AppointmentEvent` is declared in api/src/types.ts (C24), and appointment_event has event, actor and at columns (C15). Implement must confirm the exact field names in `AppointmentEvent` and `AppointmentDetail`.

## Unknown
None. A-17 answered how S-6 is delivered.

## Open questions
None open.

Answered in the IDE:
- A-10 (Q-01, how and how often the job runs): "In-process, hourly". Decides CO-5 and C4.
- A-11 (Q-02, appointment_event.event value): "STALE (proposed default)". Decides CO-3 and C22.
- A-12 (Q-03, where the glossary entry goes): "context/glossary.md (proposed default)". Decides C23.
- A-13 (C4, where the job lives): "Put the job logic in api/src/services/appointmentService.ts (a markStale function); server.ts starts it hourly and stops it on shutdown; no new file". Decides C4, CO-4 and CO-5. This corrected my assumption of a new api/src/jobs/staleJob.ts.
- A-14 (C5, status CHECK): "Yes: the status CHECK is at line 10 (line 17 is the cancellation rule). The new migration must also widen the appointment_event.event CHECK (line 35) to allow STALE." Decides C5 and CO-1. Mismatch: the data model cites line 17 for the status values.
- A-15 (C6, SQL in AppointmentRepo): "Yes, confirm". Decides C6 and CO-3.
- A-16 (Q-04, updated_by and updated_at for the job): "system and now (proposed default)". Decides C25 and CO-3.
- A-17 (Q-05, how the glossary entry is delivered): "Owner edits it (proposed default)". Decides C26.
