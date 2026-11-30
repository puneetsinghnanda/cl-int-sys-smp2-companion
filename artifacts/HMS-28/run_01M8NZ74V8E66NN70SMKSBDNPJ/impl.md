---
schema: change.v1
run_id: run_01M8NZ74V8E66NN70SMKSBDNPJ
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md
    sha256: 1f42e02e825652660772f1de54de006a1a26f7c6e7ce5fe7e2aa641ebb24be02
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/split.md
    sha256: 1452d00be19811f158a5b0c8387393ab8a31fdd643e0200b2921ae91bf990921
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 90723f9986ee8c5740ba4f9611167be4fe99744e
    diff_sha256: 280d01eda13b9610c4e4b904bd8fdd5b71636ad31c15b8ec7368121e5792d925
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
    text: "GET /api/doctors takes the `weekday` filter as ISO 1..7 and returns weekdays on with_today rows, per the design endpoint."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md#item:EP-1"]
  - id: C2
    text: "The repository filters with an `EXISTS` clause and adds weekdaysByDoctor, per design CO-6."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md#item:CO-6"]
  - id: C3
    text: "The service change is in `DoctorService.list`, per design CO-5."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md#item:CO-5"]
  - id: C4
    text: "The label helper is `worksOnLabel` in format.ts, per design CO-2."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md#item:CO-2"]
  - id: C5
    text: "The page adds the `Works on` select, column and banner field messages, per design CO-1."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md#item:CO-1"]
  - id: C6
    text: "The API and web row types `DoctorListRow` gain weekdays, per design CO-7 and CO-3."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/design.md#item:CO-7"]
  - id: C7
    text: "Id arrays are bound as `ANY($1::int[])`, as the neighbouring today-count query does."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L129"]
  - id: C8
    text: "Invalid input stays a 400 with one message per field (`ValidationError`); weekday uses the existing oneOf reader."
    cites: ["context/conventions.md#errors"]
  - id: C9
    text: "An empty or missing query value is treated as absent by the `absent` check, so Any day sends no filter."
    cites: ["sample-system:api/src/lib/validate.ts#L26"]
  - id: C10
    text: "The existing web test pins the full header list (`'Fee', 'Status'` then Today), which the design changes."
    cites: ["sample-system:web/src/__tests__/DoctorsPage.test.tsx#L47"]
  - id: C11
    text: "Weekdays are stored `1 = Monday` to 7 = Sunday, the numbering the label helper maps."
    cites: ["sample-system:db/migrations/20261016T090100__create_doctors.sql#L21"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [S-1, S-2, S-3, S-4, S-5]
assumed: []
unknown: []
questions: []
summary: "Adds the HMS-28 Works on column and weekday filter to the doctor list. The API takes weekday=1..7 (EXISTS on availability_block, so the rows and the total count each doctor once) and returns weekdays on with_today rows. The page shows the column after Status, adds an Any day/Monday..Sunday select kept in the address, and puts 400 field messages in the error banner."
---
# Change: HMS-28

## Summary
This builds the approved design on the run branch. There are 7 files, well inside the limits of
400 lines and 15 files, and no sensitive paths are touched.
- CO-6 DoctorRepo: `DoctorFilter.weekday` adds an `EXISTS (... ab.weekday = $n)` condition to the
  shared WHERE clause, so the row query and the `count(*)` total both honour it. A doctor with
  several blocks that day stays one row. The new `weekdaysByDoctor(ids)` returns each doctor's
  distinct weekdays in ascending order with
  `array_agg(DISTINCT weekday::int ORDER BY weekday::int)` and `ANY($1::int[])` (C2, C7).
- CO-5 DoctorService.list: reads `weekday` with `oneOf` against '1'..'7'. An invalid value is a 400
  VALIDATION with `fields.weekday` "must be one of 1, 2, 3, 4, 5, 6, 7", and an empty value means
  Any day (C1, C3, C8, C9). With `with_today=true` it fetches today counts and weekdays in parallel
  and sets `weekdays` ([] when there are no blocks). Without the flag the response is unchanged.
- CO-7 and CO-3: `weekdays: number[]` is added to `DoctorListRow` in api/src/types.ts and in
  web/src/api/types.ts (C6).
- CO-2: `worksOnLabel(isoWeekdays)` in web/src/lib/format.ts removes duplicates, sorts, maps each
  number to the first three letters of `WEEKDAYS` (Mon to Sun), joins them with ", ", and returns
  "No availability" for an empty list (C4, C11).
- CO-1 DoctorsPage: `weekday` is read from the address next to the other filters. A "Works on"
  select offers "Any day" (empty) and Monday to Sunday (values 1 to 7); the existing `set` removes
  an empty value and resets the page. A "Works on" header and cell sit between Status and Today. The
  list fetcher's `.catch(withFieldMessages)` rethrows a 400 `ApiError` with field messages as
  "<message>: <field> <message>; ...", so the banner names the allowed values (C5).
- CO-4 (client), CO-8 (router) and CO-9 (table) are unchanged, as the design says.

## Changes
- api/src/repositories/doctorRepo.ts: CO-6. `DoctorFilter.weekday`, the EXISTS clause in `list`, and the new `weekdaysByDoctor`.
- api/src/services/doctorService.ts: CO-5. `WEEKDAY_VALUES`, the `weekday` validation, the pass-through to the repository, and `weekdays` on with_today rows.
- api/src/types.ts: CO-7. `DoctorListRow.weekdays`.
- web/src/api/types.ts: CO-3. `DoctorListRow.weekdays`.
- web/src/lib/format.ts: CO-2. The new `worksOnLabel`.
- web/src/pages/DoctorsPage.tsx: CO-1. The Works on select, the column after Status, and `withFieldMessages` for the error banner.
- web/src/__tests__/DoctorsPage.test.tsx: an updated existing test (rule 10). It pinned the header order, which design CO-1 changes (C10). It is now named "HMS-6 REQ-1, REQ-11, HMS-28 REQ-5: Today stays last, with Works on between Status and Today" and expects Works on between Status and Today. The fixture rows gain `weekdays`, as the changed type requires. No other tests were written; broad tests belong to the unit-test step.

Local checks (`--self-check --local`): typecheck pass, lint pass.

## Known
- S-1: the column is built from `weekdays` and `worksOnLabel`, placed after Status (CO-1, CO-2, CO-3, CO-7).
- S-2: the weekday filter is an EXISTS on the stored local weekday, with Any day as the default (CO-1, CO-5, CO-6).
- S-3: the condition is in the shared WHERE clause, so search, the other filters, the total, the name order and the page size all apply (CO-6).
- S-4: `weekday` lives in the address like the other filters; an invalid value is a 400 whose field message reaches the banner (CO-1, CO-5).
- S-5: rows without `with_today` are unchanged, and the Today column, the other columns and the filters keep their code (CO-1, CO-5).

## Assumed
None.

## Unknown
None.

## Open questions
None.
