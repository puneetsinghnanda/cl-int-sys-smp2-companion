---
schema: change.v1
run_id: run_01M8VCF14RW016D4BGFNMFWNYP
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/design.md
    sha256: 78ca8209b9c12b9555c8ab18efa605e0a785c906337dbf634269081b7e2c5697
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/split.md
    sha256: c330b70a6209ff9d414f6a9ae94c1fd7c158cb738586dddda1b8591d07994f6a
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 6ebba79804221ff6f5dc2acd6dcac73f62c52b9a
    diff_sha256: c4f9ced01c7ef135470f56eeca6049395fe69c86e5f35c505992bb2870c88559
    files:
      - api/src/repositories/doctorRepo.ts
      - api/src/services/doctorService.ts
      - api/src/types.ts
      - web/src/__tests__/DoctorsPage.test.tsx
      - web/src/api/types.ts
      - web/src/lib/format.ts
      - web/src/pages/DoctorsPage.tsx
claims:
  - id: C1
    text: "The doctor list count and page query share one WHERE clause, counted with `count(*)`, so a filter added there narrows both."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L103"]
  - id: C2
    text: "The repository's list filters are declared in `DoctorFilter`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L59"]
  - id: C3
    text: "The status filter is validated with `oneOf`, which the weekday filter reuses."
    cites: ["sample-system:api/src/services/doctorService.ts#L45"]
  - id: C4
    text: "`oneOf` reports any other value as `must be one of` the allowed values, in one ValidationError."
    cites: ["sample-system:api/src/lib/validate.ts#L65"]
  - id: C5
    text: "The list item type follows the `PatientListItem` naming."
    cites: ["sample-system:api/src/types.ts#L106"]
  - id: C6
    text: "`DoctorListRow` (HMS-6) now extends the new list item type."
    cites: ["sample-system:api/src/types.ts#L51"]
  - id: C7
    text: "Weekday names come from `WEEKDAYS`, Monday first."
    cites: ["sample-system:web/src/lib/format.ts#L3"]
  - id: C8
    text: "The page keeps filters in the address with `useSearchParams`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L16"]
  - id: C9
    text: "Changing any filter drops the page number with `next.delete('page')`, so the weekday filter returns to page 1 like the others."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]
  - id: C10
    text: "The existing page test pinned the header list ending with `Today`, which this change extends."
    cites: ["sample-system:web/src/__tests__/DoctorsPage.test.tsx#L47"]
  - id: C11
    text: "The API takes `weekday=1..7` as the filter (A-05)."
    cites: ["runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-05"]
  - id: C12
    text: "List items carry `weekdays: number[]` (A-06)."
    cites: ["runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-06"]
  - id: C13
    text: "Weekly availability lives in the existing `availability_block` table; no migration."
    cites: ["context/generated/db-schema.json#table:availability_block"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-7]
assumed: []
unknown: []
questions: []
summary: "GET /api/doctors takes an optional weekday=1..7 filter (EXISTS on availability_block, validated like status) and returns weekdays per list item; the doctor list page adds a Works on filter (Any day, Monday..Sunday) kept in the address and a Works on column between Status and Today."
---
# Change: HMS-28

## Summary
The change implements the approved design in seven files of `sample-system`, with no migration (C13):

- **CO-1, DoctorRepo:**
  - `DoctorFilter` gains `weekday?: number` (C2).
  - `list` adds `EXISTS (SELECT 1 FROM availability_block ab WHERE ab.doctor_id = d.id AND ab.weekday = $n)` to the WHERE clause it shares with the `count(*)` (C1). A doctor with several blocks on the day is listed once and counted once, and `total` and the pager follow the filter.
  - The list query now selects `ARRAY(SELECT DISTINCT ab.weekday ... ORDER BY ab.weekday)::int[] AS weekdays` through a new `LIST_SELECT`.
  - The old `SELECT` was split into `COLUMNS_SQL` and `FROM_SQL`, so `get` and the detail response are byte-for-byte unchanged.
- **CO-2, DoctorService.list:**
  - Reads `weekday` with `f.oneOf('weekday', ['1'..'7'])` (C3, C11). Any other value is the existing 400 VALIDATION error with `fields.weekday` (C4, A-02).
  - Passes the weekday to the repository as a number.
  - The return type is now `Page<DoctorListItem | DoctorListRow>`.
- **CO-3 and CO-4, types:** a new `DoctorListItem extends DoctorSummary { weekdays: number[] }` (C5, C12), and `DoctorListRow` now extends it (C6). The change is in both api/src/types.ts and the web mirror.
- **CO-5, DoctorsPage:**
  - Reads `weekday` from the address next to the other filters (C8) and adds a "Works on" select: "Any day", then Monday to Sunday from `WEEKDAYS` with values 1 to 7 (C7, A-03).
  - Changing it returns the list to page 1 through the existing `set` (C9).
  - A new "Works on" column between Status and Today (A-01) shows the short names joined with ", ", or "No availability".
- **CO-6, format.ts:** a new `weekdayShort`, the first three letters of `weekdayName` (Mon to Sun).
- **CO-7 and CO-8:** unchanged. The router and client already pass the parameter through.

## Changes
- api/src/repositories/doctorRepo.ts: CO-1. The `weekday` filter with EXISTS, `weekdays` per list row, and the SELECT split into COLUMNS_SQL, FROM_SQL and LIST_SELECT.
- api/src/services/doctorService.ts: CO-2. `WEEKDAY_VALUES`, `oneOf` validation of `weekday`, and the return type.
- api/src/types.ts: CO-3. `DoctorListItem`, which `DoctorListRow` now extends.
- web/src/api/types.ts: CO-4. The same two types, mirrored.
- web/src/lib/format.ts: CO-6. `weekdayShort`.
- web/src/pages/DoctorsPage.tsx: CO-5. The Works on filter and column.
- web/src/__tests__/DoctorsPage.test.tsx: an existing test updated only where it pins changed behaviour (C10):
  - The header test, now named "HMS-6 REQ-1, REQ-11, HMS-28 REQ-6", expects "Works on" before "Today".
  - The fixtures carry `weekdays`, which DoctorListRow now requires.
  - No new tests were added; the unit-test step covers the stories.

The local type-check and lint passed.

## Known
- S-1: the column is built from `weekdays` and `weekdayShort` (CO-1, CO-5, CO-6; C7, C12).
- S-2: the filter options and the EXISTS clause (CO-1, CO-2, CO-5; C11).
- S-3: the weekday clause is ANDed with the existing search and filters (CO-1; C1).
- S-4: the shared WHERE drives both `total` and the page; the order is unchanged (CO-1; C1). The HMS-41 count line is not in this code. Once it is, it reads the same `total`.
- S-5: the weekday is kept in the address and the list returns to page 1 on change (CO-5; C8, C9).
- S-6: the API rejects other values with a validation error, which the page shows in its error banner (CO-2; C3, C4).
- S-7: the other columns, Today, search and "No doctors match." are untouched (CO-5; C10).

## Assumed
None.

## Unknown
None.

## Open questions
None.
