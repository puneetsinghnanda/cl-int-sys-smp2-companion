---
schema: change.v1
run_id: run_01M8R140803HWKSRAWNWJF5AA8
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md
    sha256: e160c118eb818e81719a7eba421ae3aa14538261e466547657f0895ca91d4473
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/split.md
    sha256: 6ec1ea3b3af4b1a7120fd3d94f18c61ccb02a09cba5006477821496e8d0f2e0d
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 2f2392682f54841fa2542e1c97159b482877b245
    diff_sha256: 3caa3cbc77eda9046a003ea0ba071d06a4d6315fac6d8a6c8e7739a8d14b4e0c
    files:
      - api/src/lib/slots.ts
      - api/src/repositories/appointmentRepo.ts
      - api/src/repositories/doctorRepo.ts
      - api/src/services/dashboardService.ts
      - api/src/services/doctorService.ts
      - web/src/__tests__/DashboardPage.test.tsx
      - web/src/api/types.ts
      - web/src/pages/DashboardPage.tsx
claims:
  - id: C1
    text: "CO-1 moves the slot-state rule into an exported `slotStates` helper in the slot helpers module."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-1"]
  - id: C2
    text: "The rule moved unchanged: a slot with no appointment that starts at or before now is `PAST`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#claim:C7"]
  - id: C3
    text: "CO-2: `DoctorService` now calls the shared helper for the day schedule and Next 7 days."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-2"]
  - id: C4
    text: "CO-3 adds `onDuty` to the doctor repository."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-3"]
  - id: C5
    text: "CO-4 adds `occupyingBetweenForDoctors` to the appointment repository."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-4"]
  - id: C6
    text: "It keeps the filter of `occupyingBetween`: overlapping the window and not Cancelled."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L114"]
  - id: C7
    text: "CO-5: `DashboardService` builds the onDuty rows, dropping candidates with no slots today."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-5"]
  - id: C8
    text: "CO-6 and CO-7 add `OnDutyRow` and onDuty to the api and web Dashboard types."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-6", "artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-7"]
  - id: C9
    text: "CO-8: `DashboardPage` renders the On duty today section."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/design.md#item:CO-8"]
  - id: C10
    text: "The doctor query orders by `lower(d.full_name)`, then id; onDuty uses the same order before the free-slot sort."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L103"]
  - id: C11
    text: "The web page test fixture is typed as `Dashboard`, so it gains an empty onDuty."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:Dashboard"]
  - id: C12
    text: "The doctor page marks an Inactive department with `(Inactive)`; the dashboard row does the same."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L74"]
  - id: C13
    text: "The name links to the doctor page with `?date=` set to the response's today."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L115"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, EP-1]
assumed: []
unknown: []
questions: []
summary: "Adds an On duty today section to the dashboard: GET /api/dashboard returns onDuty rows (booked, free, next free slot as HH:MM) computed with the day schedule's slot-state rule, now a shared slotStates helper; the page renders them below the tiles."
---
# Change: HMS-23

## Summary
The change builds the approved design in eight files of `sample-system`:
- **CO-1, CO-2 (shared rule):** the slot-state rule was a private method of `DoctorService`. It is now an exported `slotStates` helper in `api/src/lib/slots.ts`, moved unchanged (C1, C2). The day schedule and Next 7 days call it, so the dashboard counts cannot drift from them (C3).
- **CO-3, CO-4 (two queries):** one new query fetches the Active doctors with a block on today's weekday, without contact columns (C4). The other fetches all their non-cancelled appointments overlapping today (C5, C6). That makes two queries per dashboard load, whatever the number of doctors.
- **CO-5, EP-1 (`onDuty` rows):** `DashboardService.get` adds `onDuty` (C7). For each candidate it:
  - cuts today into slots and drops the doctor when there are none (design F-1);
  - counts BOOKED and FREE;
  - sets `nextFree` to the first FREE slot's `HH:MM` label, or null;
  - sorts by free slots, most first, then by lowercase name, then by id (C10).

  `onDuty` does not depend on the period.
- **CO-6, CO-7 (types):** the api and web `Dashboard` types gain `onDuty: OnDutyRow[]` (C8).
- **CO-8 (page):** `DashboardPage` shows "On duty today" between the tiles and "Next appointments" (C9). Each row has:
  - the name, linking to `/doctors/{id}?date={today}` (C13);
  - the department, with " (Inactive)" when the department is Inactive (C12);
  - Booked and Free;
  - the next free time, or "Fully booked".

  When the list is empty, the section says "No doctors on duty today".

## Changes
- `api/src/lib/slots.ts`: CO-1. Adds `SlotState` and the exported `slotStates`.
- `api/src/services/doctorService.ts`: CO-2. Removes the private `slotStates` method and calls the helper; the behaviour is the same.
- `api/src/repositories/doctorRepo.ts`: CO-3. Adds `OnDutyCandidate` and `onDuty(weekday)`.
- `api/src/repositories/appointmentRepo.ts`: CO-4. Adds `occupyingBetweenForDoctors(ids, from, to)`.
- `api/src/services/dashboardService.ts`: CO-5 and CO-6. Adds `OnDutyRow`, `Dashboard.onDuty` and the private `onDuty(today, now)`.
- `web/src/api/types.ts`: CO-7. Adds `OnDutyRow` and `Dashboard.onDuty`.
- `web/src/pages/DashboardPage.tsx`: CO-8. Adds the On duty today section.
- `web/src/__tests__/DashboardPage.test.tsx`: CO-7. The typed `Dashboard` fixture gains `onDuty: []`, because the design changes that type (C11). No new tests: the design asks for none, and broad tests are the unit-test step's job.

## Known
- CO-1: built as designed (C1, C2).
- CO-2: built as designed (C3).
- CO-3: built as designed (C4).
- CO-4: built as designed (C5, C6).
- CO-5: built as designed (C7, C10).
- CO-6: built as designed (C8).
- CO-7: built as designed (C8, C11).
- CO-8: built as designed (C9, C12, C13).
- EP-1: `GET /api/dashboard` returns `onDuty` with the design's fields: doctorId, doctorName, department {name, status}, booked, free, nextFree.

Defaults:
- Names are compared with `toLowerCase()` and code-point order in TypeScript. Trade-off: this matches `lower(...)` in the doctor list for plain names, but may differ from the database collation for accented names.
- The local typecheck and lint passed on the changed files.

## Assumed
None.

## Unknown
None.

## Open questions
None.
