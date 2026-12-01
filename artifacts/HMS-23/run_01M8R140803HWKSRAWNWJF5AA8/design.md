---
schema: design.v1
run_id: run_01M8R140803HWKSRAWNWJF5AA8
step: design
attempt: 2
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/split.md
    sha256: 6ec1ea3b3af4b1a7120fd3d94f18c61ccb02a09cba5006477821496e8d0f2e0d
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md
    sha256: 8f285998d614b1c0f9fb0feebbba801f60fe87cc0781b1abffcd9beb6206c92c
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
    text: "GET /api/dashboard already exists, served by `api/src/routes/dashboard.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/dashboard"]
  - id: C2
    text: "The dashboard response type `Dashboard` is declared in the dashboard service."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/dashboardService.ts:Dashboard"]
  - id: C3
    text: "`DashboardService` builds the dashboard response."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/dashboardService.ts:DashboardService"]
  - id: C4
    text: "The web app's copy of the dashboard type, `Dashboard`, is declared in `web/src/api/types.ts`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:Dashboard"]
  - id: C5
    text: "`DashboardPage` renders the dashboard."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage"]
  - id: C6
    text: "The slot-state rule `slotStates` is today a private method of the doctor service, shared by the day schedule and Next 7 days."
    cites: ["sample-system:api/src/services/doctorService.ts#L157"]
  - id: C7
    text: "A slot with no appointment whose start is at or before now is `PAST`; otherwise FREE, or BOOKED when an appointment overlaps it."
    cites: ["sample-system:api/src/services/doctorService.ts#L161"]
  - id: C8
    text: "The slot helpers module holds `daySlots`, which cuts one hospital-local day into slots."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/lib/slots.ts:daySlots"]
  - id: C9
    text: "A slot label is the start time as HH:MM built with `padStart`."
    cites: ["sample-system:api/src/lib/slots.ts#L42"]
  - id: C10
    text: "The appointments a slot can be booked by come from `occupyingBetween`, which excludes Cancelled appointments."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L114"]
  - id: C11
    text: "`AppointmentRepo` holds the appointment SQL."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo"]
  - id: C12
    text: "`DoctorRepo` holds the doctor SQL."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorRepo"]
  - id: C13
    text: "The doctor query already joins the department's name and status as `department_status`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L24"]
  - id: C14
    text: "The doctor summary carries `phone` and email, so the on-duty rows must not reuse it as is."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L36"]
  - id: C15
    text: "Doctor lists order by `lower(d.full_name)`, then id."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L94"]
  - id: C16
    text: "The dashboard response already carries `today`, the hospital-local date."
    cites: ["sample-system:api/src/services/dashboardService.ts#L14"]
  - id: C17
    text: "The doctor page reads the day schedule's date from `?date=`."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L115"]
  - id: C18
    text: "The doctor page appends `(Inactive)` to an Inactive department."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L74"]
  - id: C19
    text: "The web client fetches `/api/dashboard` with the period as a query parameter."
    cites: ["sample-system:web/src/api/client.ts#L49"]
  - id: C20
    text: "Availability, slots and today use `HOSPITAL_TZ`, default Asia/Kolkata."
    cites: ["context/architecture.md#time-and-slots"]
  - id: C21
    text: "Routes parse input, `services` hold the rules, repositories hold the SQL."
    cites: ["context/architecture.md#components"]
  - id: C22
    text: "The on-duty rows are added as `onDuty` on the existing dashboard endpoint."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-05"]
  - id: C23
    text: "The next free slot is returned as `HH:MM` hospital-local, null when Fully booked."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-06"]
  - id: C24
    text: "A slot must end inside its block (`m + slotMinutes <= to`), so a block shorter than the slot length yields no slots."
    cites: ["sample-system:api/src/lib/slots.ts#L15"]
  - id: C25
    text: "On duty means an Active doctor with at least one `slot today` in hospital time."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md#item:REQ-2", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-04"]
resolves:
  - id: F-1
    how: "DashboardService keeps only doctors whose daySlots for today is not empty, so a block shorter than the slot length lists no row."
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, EP-1]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: "slotStates helper in lib/slots.ts"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/lib/slots.ts:daySlots", "sample-system:api/src/services/doctorService.ts#L157"]
  - id: CO-2
    name: "DoctorService uses shared slotStates"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/doctorService.ts:DoctorService"]
  - id: CO-3
    name: "DoctorRepo.onDuty(weekday)"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorRepo", "sample-system:api/src/repositories/doctorRepo.ts#L24"]
  - id: CO-4
    name: "AppointmentRepo.occupyingBetweenForDoctors"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/appointmentRepo.ts:AppointmentRepo", "sample-system:api/src/repositories/appointmentRepo.ts#L114"]
  - id: CO-5
    name: "DashboardService.get builds onDuty"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/dashboardService.ts:DashboardService", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-05", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-06"]
  - id: CO-6
    name: "Dashboard response type (api) gains onDuty: OnDutyRow[]"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/dashboardService.ts:Dashboard", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-05"]
  - id: CO-7
    name: "Dashboard type (web) gains onDuty: OnDutyRow[]"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:Dashboard", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-05"]
  - id: CO-8
    name: "DashboardPage On duty today section"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage", "sample-system:web/src/pages/DoctorDetailPage.tsx#L115", "sample-system:web/src/pages/DoctorDetailPage.tsx#L74"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/dashboard
    change: changed
    fields:
      - {name: onDuty, type: "array of OnDutyRow", nullable: false, format: "sorted by free desc, then lower(doctorName), then doctorId; empty array when no doctor is on duty; not filtered by period", example: "[]", status: known}
      - {name: "onDuty[].doctorId", type: integer, nullable: false, format: "doctor id", example: 3, status: known}
      - {name: "onDuty[].doctorName", type: string, nullable: false, format: "doctor full name", example: "Doctor A", status: known}
      - {name: "onDuty[].department", type: "object {name: string, status: 'ACTIVE' | 'INACTIVE'}", nullable: false, format: "same shape as the doctor summary's department, without id", example: "{\"name\": \"Cardiology\", \"status\": \"INACTIVE\"}", status: known}
      - {name: "onDuty[].booked", type: integer, nullable: false, format: "count of today's slots in state BOOKED", example: 2, status: known}
      - {name: "onDuty[].free", type: integer, nullable: false, format: "count of today's slots in state FREE", example: 2, status: known}
      - {name: "onDuty[].nextFree", type: string, nullable: true, format: "HH:MM hospital-local start of the earliest FREE slot; null when free is 0", example: "10:30", status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/dashboard", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-05", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-06"]
answers:
  - id: A-05
    kind: question
    about: Q-01
    answer: "Add onDuty to GET /api/dashboard (proposed default)"
    decides: [EP-1, CO-5, CO-6, CO-7, C22]
  - id: A-06
    kind: question
    about: Q-02
    answer: 'nextFree "HH:MM" local (proposed default)'
    decides: [EP-1, CO-5, C23]
---
# Design: HMS-23

## Overview
The existing `GET /api/dashboard` (C1) gains an `onDuty` array (A-05, C22), and `DashboardPage`
renders it as an "On duty today" section below the tiles. No new endpoint, table, migration or
infrastructure is needed.

The counts must match the doctor's day schedule (REQ-8). So the private slot-state rule in
`DoctorService` (C6, C7) moves to an exported `slotStates` helper in `api/src/lib/slots.ts` (CO-1).
The day schedule, Next 7 days and the dashboard then all call that one helper (CO-2, CO-5).
Trade-off: a small refactor of tested code, in exchange for one rule that cannot drift.

CO-3 fetches the Active doctors with an availability block on today's hospital-local weekday
(C20). That is only a candidate list: on duty means at least one slot today (C25), and a block
shorter than the slot length yields no slots (C24). For each candidate, `DashboardService` does
three things:
1. It cuts today into slots with `daySlots` (C8).
2. It marks each slot with `slotStates`, using the doctor's non-cancelled appointments today (C10).
3. It counts BOOKED and FREE, and takes the label of the first FREE slot as `nextFree` (C9, A-06).

Resolves F-1: DashboardService keeps only doctors whose daySlots for today is not empty, so a block shorter than the slot length lists no row.
Trade-off: the filter runs in the service rather than in SQL, because the slot grid is computed in TypeScript.

A slot whose start is at or before now is PAST, so it is never free. The next free slot therefore
starts strictly after now (C7, REQ-9, REQ-10). A doctor with slots today is listed even when they
have all passed; that doctor gets free 0 and `nextFree` null, which the page shows as "Fully booked"
(REQ-2, REQ-13).

The data comes from two queries, not one per doctor. CO-3 fetches the on-duty doctors and their
blocks. CO-4 fetches all their appointments for today. Trade-off: two new repository methods,
instead of N+1 queries on every dashboard load.

Rows are sorted on the server: free, most first, then `lower(doctorName)` as in the doctor lists
(C15), then id. Trade-off: the order is tested in the API and the page only renders it.

The rows carry no phone or email. They are built from their own query, not from the doctor summary,
which holds contact fields (C14, REQ-18). The rows do not depend on the period (REQ-17). Because they
ride on the dashboard response (C19), they are recomputed when the Period changes, but their values
stay the same; this is the trade-off accepted in A-05. Nothing in the existing tiles, `next` or
`period` changes (REQ-19). There is no row cap (REQ-20).

## Components
- CO-1 (changed) `api/src/lib/slots.ts`: export `slotStates(blocks, slotMinutes, date, appointments, now, tz)`. It returns each slot with state FREE, BOOKED or PAST, moved unchanged from `DoctorService` (C6, C7, C8).
- CO-2 (changed) `DoctorService`: `schedule` and `nextSevenDays` call CO-1; their behaviour is unchanged.
- CO-3 (changed) `DoctorRepo.onDuty(weekday)`: returns the candidates, meaning Active doctors with at least one block on that weekday; CO-5 then drops any candidate with no slots today (F-1). Each candidate comes with id, full name, department name and status (C13), slot length and blocks. It does not select phone or email (C14).
- CO-4 (changed) `AppointmentRepo.occupyingBetweenForDoctors(ids, from, to)`: the filter of `occupyingBetween` (status not CANCELLED, overlapping the window) for a list of doctor ids (C10, C11).
- CO-5 (changed) `DashboardService.get`: builds `onDuty` with today's bounds in `HOSPITAL_TZ`, `daySlots`, `slotStates`, the counts, `nextFree` and the sort (C3). It keeps only candidates whose `daySlots` for today is not empty (C24, C25).
- CO-6 (changed) api `Dashboard` type: adds `onDuty` and an `OnDutyRow` interface in the same file (C2).
- CO-7 (changed) web `Dashboard` type: adds the same `onDuty` and `OnDutyRow` (C4).
- CO-8 (changed) `DashboardPage`, `<h2>On duty today</h2>` below the tiles and above "Next appointments" (C5):
  - Columns: Doctor, Department, Booked, Free, Next free.
  - The name links to `/doctors/{doctorId}?date={today}`, using the response's `today` (C16, C17).
  - An Inactive department reads "<name> (Inactive)" (C18, A-02).
  - `nextFree` null shows "Fully booked".
  - An empty `onDuty` shows "No doctors on duty today".
- EP-1 (changed) `GET /api/dashboard` adds `onDuty` (C1, A-05). Each row has these fields:
  - `doctorId` (integer)
  - `doctorName` (string)
  - `department` ({name, status ACTIVE|INACTIVE})
  - `booked` (integer, slots in state BOOKED)
  - `free` (integer, slots in state FREE)
  - `nextFree` (string `HH:MM` hospital-local, nullable; null when free is 0) (A-06)

  The array is never null, and empty when no doctor is on duty. The query parameters are unchanged.

Stories served:
- S-1: CO-3, CO-5 and CO-8 (who is listed, empty message, no cap, hospital-zone weekday).
- S-2: CO-1, CO-4, CO-5 and CO-8 (row fields and counts equal to the day schedule).
- S-3: CO-1 and CO-5 (PAST rule, Fully booked).
- S-4: CO-5 (sort).
- S-5: CO-8 (link with today's date).
- S-6: CO-5, CO-6, CO-7 and CO-8 (period ignored, the rest unchanged).

## Known
- CO-1: the file exists (C8); the rule being moved is cited (C6, C7).
- CO-2: `DoctorService` is in the module map (C6).
- CO-3: `DoctorRepo` is in the module map (C12); the department columns are already joined (C13).
- CO-4: `AppointmentRepo` is in the module map (C11); the filter is copied from `occupyingBetween` (C10).
- CO-5: `DashboardService` is in the module map (C3); its shape was decided by A-05 and A-06.
- CO-6: the api `Dashboard` type is in the module map (C2).
- CO-7: the web `Dashboard` type is in the module map (C4).
- CO-8: `DashboardPage` is in the module map (C5); the link and marker follow the doctor page (C17, C18).
- EP-1: the route exists in the api inventory (C1); its fields were fixed by A-05 and A-06.

Defaults (not questions):
- Names `slotStates`, `onDuty`, `occupyingBetweenForDoctors` and `OnDutyRow` follow the existing names; the trade-off is none beyond naming.
- Row field names follow the doctor summary (`department: {name, status}`) so the page can reuse the same marker logic.

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-05 (Q-01, where the rows come from): "Add onDuty to GET /api/dashboard (proposed default)". Decides EP-1, CO-5, CO-6, CO-7 and C22. No mismatch.
- A-06 (Q-02, next free slot format): "nextFree "HH:MM" local (proposed default)". Decides EP-1, CO-5 and C23. No mismatch.
