---
schema: design.v1
run_id: run_01M8NZ74V8E66NN70SMKSBDNPJ
step: design
attempt: 2
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/split.md
    sha256: 1452d00be19811f158a5b0c8387393ab8a31fdd643e0200b2921ae91bf990921
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md
    sha256: d42f3599fb0487227e613c8ae30ed016bb8906a25344c723197e1f2b255e87b2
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
    text: "The doctor list page is the `DoctorsPage` component."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]
  - id: C2
    text: "Full weekday names Monday to Sunday already exist in `WEEKDAYS` in the web format helpers."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:WEEKDAYS"]
  - id: C3
    text: "The web row type of the doctor list is `DoctorListRow` in web/src/api/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:DoctorListRow"]
  - id: C4
    text: "The API row type of the doctor list is `DoctorListRow` in api/src/types.ts."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:DoctorListRow"]
  - id: C5
    text: "List rules live in the `DoctorService` class."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/doctorService.ts:DoctorService"]
  - id: C6
    text: "Doctor SQL lives in the `DoctorRepo` class."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorRepo"]
  - id: C7
    text: "The list filters are passed to the repository as a `DoctorFilter`."
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorFilter"]
  - id: C8
    text: "GET /api/doctors is served by `api/src/routes/doctors.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C9
    text: "The list page calls the API with `with_today` set to true."
    cites: ["sample-system:web/src/api/client.ts#L61"]
  - id: C10
    text: "The list total is a `count(*)` over the same WHERE clause as the rows."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]
  - id: C11
    text: "The service validates the status filter with `oneOf`."
    cites: ["sample-system:api/src/services/doctorService.ts#L42"]
  - id: C12
    text: "A value outside a oneOf list fails with `must be one of` the allowed values."
    cites: ["sample-system:api/src/lib/validate.ts#L65"]
  - id: C13
    text: "Lists answer `{ items, page, page_size, total }`, 20 per page."
    cites: ["context/conventions.md#lists"]
  - id: C14
    text: "Availability weekdays are numbered `1 = Monday` to 7 = Sunday."
    cites: ["sample-system:db/migrations/20261016T090100__create_doctors.sql#L21"]
  - id: C15
    text: "The list page keeps its filters in the address with `useSearchParams`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L16"]
  - id: C16
    text: "An empty filter value is removed from the address: `next.delete(key)`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L31"]
  - id: C17
    text: "Without the flag the service returns plain rows early: `withToday` is false."
    cites: ["sample-system:api/src/services/doctorService.ts#L54"]
  - id: C18
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C19
    text: "Invalid input is 400 with one message per field (`ValidationError`)."
    cites: ["context/conventions.md#errors"]
  - id: C20
    text: "Rows are ordered by `lower(d.full_name)`, then id."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L94"]
  - id: C21
    text: "The doctor list route in the web app is `/doctors`."
    cites: ["context/generated/api-inventory.json#ui:/doctors"]
  - id: C22
    text: "Availability blocks have a non-null `weekday` column; no migration is needed."
    cites: ["context/generated/db-schema.json#column:availability_block.weekday"]
  - id: C23
    text: "The list table has a `Today` column header today."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L74"]
  - id: C24
    text: "Today counts are fetched per page of ids with `countTodayByDoctor`."
    cites: ["sample-system:api/src/services/doctorService.ts#L58"]
  - id: C25
    text: "The filter is `weekday=1..7`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-03"]
  - id: C26
    text: "The rows carry `weekdays: number[]` on list-page rows."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-04"]
  - id: C27
    text: "An invalid weekday in the address is handled as `Show error`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01"]
  - id: C28
    text: "The Works on column goes `After Status`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-02"]
  - id: C29
    text: "The API client builds query strings with `query`, dropping empty values."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:query"]
  - id: C30
    text: "A 400 VALIDATION carries the generic message `Some fields are not valid`; the per-field messages are only in fields."
    cites: ["sample-system:api/src/lib/errors.ts#L16"]
  - id: C31
    text: "The web client keeps the response's `error.message` as the error message."
    cites: ["sample-system:web/src/api/client.ts#L31"]
  - id: C32
    text: "The web client's `ApiError` keeps the per-field messages in fields."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:ApiError"]
  - id: C33
    text: "useAsync stores only the thrown error's message: `err.message`."
    cites: ["sample-system:web/src/hooks/useAsync.ts#L19"]
  - id: C34
    text: "The doctor list shows list.error in an `ErrorBanner`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [S-1, S-2, S-3, S-4, S-5]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "DoctorsPage now turns a 400 ApiError's field messages into the banner text, so an invalid weekday shows \"weekday must be one of 1, 2, 3, 4, 5, 6, 7\"."
components:
  - id: CO-1
    name: "DoctorsPage: Works on filter (select), Works on column after Status, and field messages in the list error banner"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-02", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-03", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01", "context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:ApiError"]
  - id: CO-2
    name: "format.ts: new helper worksOnLabel(weekdays) -> \"Mon, Wed, Sat\" or \"No availability\""
    module: module:sample-system:web
    change: new
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:WEEKDAYS"]
  - id: CO-3
    name: "web DoctorListRow type: add weekdays: number[]"
    module: module:sample-system:web
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/api/types.ts:DoctorListRow", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-04"]
  - id: CO-4
    name: "api client doctorsWithToday: passes the weekday filter through unchanged"
    module: module:sample-system:web
    change: existing
    cites: ["sample-system:web/src/api/client.ts#L61", "context/generated/module-map.json#sym:sample-system:web/src/api/client.ts:query"]
  - id: CO-5
    name: "DoctorService.list: validate weekday (1..7), pass it to the repository, add weekdays to with_today rows"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/services/doctorService.ts:DoctorService", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-03", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-04"]
  - id: CO-6
    name: "DoctorRepo: DoctorFilter.weekday with an EXISTS clause in list; new method weekdaysByDoctor(ids)"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorRepo", "context/generated/module-map.json#sym:sample-system:api/src/repositories/doctorRepo.ts:DoctorFilter"]
  - id: CO-7
    name: "api DoctorListRow type: add weekdays: number[]"
    module: module:sample-system:api
    change: changed
    cites: ["context/generated/module-map.json#sym:sample-system:api/src/types.ts:DoctorListRow", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-04"]
  - id: CO-8
    name: "doctors router GET /: passes req.query to the service unchanged"
    module: module:sample-system:api
    change: existing
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: CO-9
    name: "availability_block table: read only, no migration"
    module: module:sample-system:db
    change: existing
    cites: ["context/generated/db-schema.json#column:availability_block.weekday"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: changed
    fields:
      - name: weekday
        type: "query string, integer 1..7"
        nullable: true
        format: "ISO weekday, 1 = Monday to 7 = Sunday; absent or empty = Any day; any other value -> 400 VALIDATION with fields.weekday \"must be one of 1, 2, 3, 4, 5, 6, 7\""
        example: "6"
        status: known
      - name: items[].weekdays
        type: "integer[]"
        nullable: false
        format: "distinct ISO weekdays 1..7 of the doctor's availability blocks, ascending; [] when the doctor has no blocks; present only when with_today=true"
        example: "[1, 3, 6]"
        status: known
      - name: total
        type: integer
        nullable: false
        format: "number of doctors (not blocks) matching q, departmentId, specializationId, status and weekday together"
        example: "21"
        status: known
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-03", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-04", "runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01"]
answers:
  - id: A-03
    kind: question
    about: Q-01
    answer: "weekday=1..7 (proposed default)"
    decides: [EP-1, CO-1, CO-5, C25]
  - id: A-04
    kind: question
    about: Q-02
    answer: "weekdays: number[] on list-page rows (proposed default)"
    decides: [EP-1, CO-3, CO-5, CO-7, C26]
---
# Design: HMS-28

## Overview
The doctor list (`/doctors`, C21, rendered by `DoctorsPage`, C1) gets a "Works on" column and a
"Works on" filter. The data already exists: each availability block has a local `weekday` 1..7
(C14, C22), so no migration is needed. The change stays inside the existing layers (C18): the page,
a format helper and the web type; the service, repository and API type; the router and client pass
the new parameter through unchanged.

- Filter: GET /api/doctors takes `weekday=1..7` (A-03). The service validates it with `oneOf`
  like the status filter (C11), so an invalid value is a 400 VALIDATION with
  fields.weekday "must be one of 1, 2, 3, 4, 5, 6, 7" (C12, C19). The API's top-level message is only
  "Some fields are not valid" (C30), the client keeps that as the message (C31), and useAsync keeps
  only the message (C33). So DoctorsPage's list fetcher catches an `ApiError` (C32) that has field
  messages and rethrows it as an Error whose message is the generic message, then ": ", then each field
  as "<name> <message>" joined with "; ". The `ErrorBanner` (C34) then reads
  "Some fields are not valid: weekday must be one of 1, 2, 3, 4, 5, 6, 7" (A-01). An invalid status
  in the address gets the same treatment. Trade-off: the mapping stays on this page instead of
  changing the shared client or useAsync, so other pages' banners are untouched. The repository adds
  `EXISTS (SELECT 1 FROM availability_block ab WHERE ab.doctor_id = d.id AND ab.weekday = $n)` to the
  shared WHERE clause, so the rows and the `count(*)` total (C10) both honour it, a doctor with two
  Saturday blocks is one row, and the name order (C20) and 20 per page (C13) stay as they are.
  Trade-off: EXISTS rather than a JOIN, so no DISTINCT or GROUP BY is needed and paging stays exact.
- The stored weekday is compared as it is, with no time-zone conversion. A Monday 00:30 block is
  Monday (S-2 AC4).
- Column data: on list-page rows (`with_today=true`, C9) each item gets `weekdays: number[]`
  (A-04). The service fetches it per page of ids with a new
  `DoctorRepo.weekdaysByDoctor(ids)`, the same pattern as `countTodayByDoctor` (C24):
  `SELECT doctor_id, array_agg(DISTINCT weekday::int ORDER BY weekday::int) AS weekdays FROM availability_block WHERE doctor_id = ANY($1) GROUP BY doctor_id`.
  A doctor missing from the result gets `[]`. Trade-off: one more small query per page, but the
  shared SELECT used by GET /api/doctors/:id stays unchanged, and so does the plain list without
  the flag (C17).
- Display: a new `worksOnLabel(weekdays)` in format.ts maps each ISO number n to the first three
  letters of `WEEKDAYS[n-1]` (C2): Monday -> Mon ... Sunday -> Sun. It sorts and de-duplicates the
  numbers, joins them with ", ", and returns "No availability" for an empty list. Trade-off: the
  short names are derived from the existing full names, not duplicated as a second list.
- Page: `filters.weekday = params.get('weekday') ?? ''` sits next to the other filters, so it lives in
  the address (C15). A new select labelled "Works on" offers "Any day" (value '') and then Monday to
  Sunday (values 1..7). Choosing Any day removes it from the address (C16), and the existing `set`
  resets the page. The "Works on" column header and cell go after Status and before Today (A-02,
  C23). Inactive doctors are not treated specially.

## Components
- CO-1 DoctorsPage (changed): adds the Works on select and the Works on column after Status. Its list fetcher adds a 400 ApiError's field messages to the banner text. The Today column, the other filters and the search stay as they are.
- CO-2 worksOnLabel in web/src/lib/format.ts (new function in an existing file): turns weekdays into "Mon, Wed, Sat", or "No availability" when there are none.
- CO-3 web DoctorListRow (changed): adds `weekdays: number[]`.
- CO-4 api client doctorsWithToday (existing): `query` already passes `weekday` through and drops it when empty (C29).
- CO-5 DoctorService.list (changed): `f.oneOf('weekday', ['1'..'7'])` turned into a number and passed to the repository; with_today rows get `weekdays`.
- CO-6 DoctorRepo (changed): `DoctorFilter.weekday?: number`; an EXISTS clause in `list`; new `weekdaysByDoctor(ids): Promise<Map<number, number[]>>`.
- CO-7 api DoctorListRow (changed): adds `weekdays: number[]`.
- CO-8 doctors router GET / (existing): already hands `req.query` to the service.
- CO-9 availability_block table (existing): read only; no migration.
- EP-1 GET /api/doctors (changed):
  - `weekday`: optional query parameter, integer 1..7 as text, ISO (1 = Monday); absent or empty means Any day; any other value gives 400 VALIDATION with fields.weekday "must be one of 1, 2, 3, 4, 5, 6, 7"; example "6".
  - `items[].weekdays`: integer[], not null, distinct and ascending, [] when there are no blocks, present only when with_today=true; example [1, 3, 6].
  - `total`: integer, the number of doctors (not blocks) that match all filters together, weekday included; example 21.

Stories served:
- S-1 (column): CO-1, CO-2, CO-3, CO-5, CO-6, CO-7, EP-1.
- S-2 (weekday filter): CO-1, CO-5, CO-6, EP-1.
- S-3 (combining and paging): CO-6 (shared WHERE and count), CO-5, EP-1.
- S-4 (page address, invalid value): CO-1, CO-4, CO-5, EP-1.
- S-5 (unchanged): CO-1 keeps the existing cells and filters; CO-5 leaves today_count and the plain list as they are.

Tests that will need touching (for the unit-test step): the DoctorsPage web test fixture adds `weekdays` to its rows; the API doctors-today test still holds, because rows without the flag gain no fields.

## Known
- S-1: the column data is `weekdays` on with_today rows (A-04, C26), labels come from WEEKDAYS (C2), and the position follows A-02 (C28).
- S-2: the filter is `weekday=1..7` (A-03, C25); it is an EXISTS on the stored local weekday (C14, C22).
- S-3: the weekday condition joins the shared WHERE, so search, the other filters, the total (C10), the order (C20) and the page size (C13) all apply.
- S-4: the filter lives in the address like the others (C15, C16). An invalid value is a 400 from `oneOf` (C11, C12, A-01, C27), and the page adds its field message to the banner (C30 to C34).

## Resolved findings
- F-1: DoctorsPage now turns a 400 ApiError's field messages into the banner text, so an invalid weekday shows "weekday must be one of 1, 2, 3, 4, 5, 6, 7".
- S-5: the plain list and today_count are unchanged (C17, C24); the page keeps its existing columns (C23).

## Assumed
None. Every file and type named above has a module-map fact or a cited declaration line.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-03 (Q-01): which query parameter name and form for the weekday filter? Answer: "weekday=1..7 (proposed default)". Decides EP-1, CO-1, CO-5 and C25. No mismatch with the inputs.
- A-04 (Q-02): which field carries each doctor's weekdays, and on which rows? Answer: "weekdays: number[] on list-page rows (proposed default)". Decides EP-1, CO-3, CO-5, CO-7 and C26. No mismatch with the inputs.
- Earlier answers reused, not asked again: A-01 (an invalid weekday shows an error, C27) and A-02 (the column goes after Status, C28).
