---
schema: design.v1
run_id: run_01M8VCF14RW016D4BGFNMFWNYP
step: design
attempt: 1
skill: design@1.10.0
inputs:
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/split.md
    sha256: c330b70a6209ff9d414f6a9ae94c1fd7c158cb738586dddda1b8591d07994f6a
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/req.md
    sha256: ffa4eb8dcb4de0f795761361a82803c200e1b2c57751fd00c948ba5e4a738456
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
    text: "Weekly availability is stored in the existing `availability_block` table, so no migration is needed."
    cites: ["context/generated/db-schema.json#table:availability_block"]
  - id: C2
    text: "Availability blocks number weekdays with `weekday 1 = Monday`."
    cites: ["context/data-model.md#doctors"]
  - id: C3
    text: "The repository's doctor list counts matching doctors with `count(*)` over the same WHERE clause as the page query."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L92"]
  - id: C4
    text: "The doctor list query orders by `ORDER BY lower(d.full_name), d.id` and pages with LIMIT and OFFSET."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L94"]
  - id: C5
    text: "The repository's list filters are declared in `DoctorFilter`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L54"]
  - id: C6
    text: "`DoctorRepo` is declared in the doctor repository."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L74"]
  - id: C7
    text: "The doctor service parses the status filter with `oneOf`."
    cites: ["sample-system:api/src/services/doctorService.ts#L42"]
  - id: C8
    text: "`oneOf` rejects any other value with the message `must be one of` the allowed values, collected into one ValidationError."
    cites: ["sample-system:api/src/lib/validate.ts#L65"]
  - id: C9
    text: "The doctor service's DOC-2 list method returns `Page<DoctorSummary | DoctorListRow>`."
    cites: ["sample-system:api/src/services/doctorService.ts#L34"]
  - id: C10
    text: "The API's doctor list row type is `DoctorListRow` (HMS-6), which extends DoctorSummary."
    cites: ["sample-system:api/src/types.ts#L46"]
  - id: C11
    text: "List-only item types are named `PatientListItem`-style: a ListItem type extends the Summary type with list-only fields."
    cites: ["sample-system:api/src/types.ts#L101"]
  - id: C12
    text: "The web app mirrors the API types, including `DoctorListRow`."
    cites: ["sample-system:web/src/api/types.ts#L44"]
  - id: C13
    text: "The web client's `doctorsWithToday` passes every list parameter through to GET /api/doctors unchanged."
    cites: ["sample-system:web/src/api/client.ts#L60"]
  - id: C14
    text: "The app's weekday names are full names in `WEEKDAYS`, Monday first."
    cites: ["sample-system:web/src/lib/format.ts#L3"]
  - id: C15
    text: "The doctor list page reads its filters from the address with `useSearchParams`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L16"]
  - id: C16
    text: "The doctors router hands the whole `req.query` to the service, so a new query parameter needs no router change."
    cites: ["sample-system:api/src/routes/doctors.ts#L16"]
  - id: C17
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C18
    text: "GET /api/doctors already exists in `api/src/routes/doctors.ts`, so EP-1 is changed, not new."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
  - id: C19
    text: "The doctor list page shows a failed list request in `ErrorBanner`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]
  - id: C20
    text: "The doctor list page is the `DoctorsPage` component."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L15"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26]
known: [CO-1, CO-2, CO-3, CO-4, CO-5, CO-6, CO-7, CO-8, EP-1]
assumed: []
unknown: []
questions: []
components:
  - id: CO-1
    name: "DoctorRepo.list and DoctorFilter: weekday filter and weekdays per item"
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L74", "sample-system:api/src/repositories/doctorRepo.ts#L54", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-05", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-06"]
  - id: CO-2
    name: "DoctorService.list: parse and validate the weekday query parameter"
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/services/doctorService.ts#L34", "sample-system:api/src/services/doctorService.ts#L42", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-05"]
  - id: CO-3
    name: "API types: new DoctorListItem (DoctorSummary plus weekdays); DoctorListRow extends it"
    module: module:sample-system:api
    change: changed
    cites: ["sample-system:api/src/types.ts#L46", "sample-system:api/src/types.ts#L101", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-06"]
  - id: CO-4
    name: "Web API types: mirror DoctorListItem and DoctorListRow"
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/api/types.ts#L44", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-06"]
  - id: CO-5
    name: "DoctorsPage: Works on filter and Works on column"
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L15", "sample-system:web/src/pages/DoctorsPage.tsx#L16", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-01", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-03", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-05"]
  - id: CO-6
    name: "format.ts: weekdayShort helper (Mon..Sun from WEEKDAYS)"
    module: module:sample-system:web
    change: changed
    cites: ["sample-system:web/src/lib/format.ts#L3"]
  - id: CO-7
    name: "doctorsRouter GET /: passes req.query through"
    module: module:sample-system:api
    change: existing
    cites: ["sample-system:api/src/routes/doctors.ts#L16"]
  - id: CO-8
    name: "api client doctorsWithToday: passes list parameters through"
    module: module:sample-system:web
    change: existing
    cites: ["sample-system:web/src/api/client.ts#L60"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/doctors
    change: changed
    fields:
      - name: weekday
        type: "query string"
        nullable: true
        format: "optional; one of 1, 2, 3, 4, 5, 6, 7 with 1 = Monday and 7 = Sunday; absent or empty means Any day; any other value is a 400 VALIDATION error with fields.weekday"
        example: "6"
        status: known
      - name: "items[].weekdays"
        type: "integer[]"
        nullable: false
        format: "distinct weekdays 1..7 (1 = Monday) on which the doctor has at least one availability block, ascending; [] when the doctor has none"
        example: "[1, 3, 6]"
        status: known
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-05", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-06", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-02"]
answers:
  - id: A-05
    kind: question
    about: Q-01
    answer: "weekday=1..7 (proposed default)"
    decides: [EP-1, CO-1, CO-2, CO-5]
  - id: A-06
    kind: question
    about: Q-02
    answer: "weekdays: number[] on list items (proposed default)"
    decides: [EP-1, CO-1, CO-3, CO-4]
---
# Design: HMS-28

## Overview
The change extends the existing doctor list endpoint and page. No new endpoint, table, migration or
infrastructure is needed: weekly availability already lives in `availability_block` (C1), and GET
/api/doctors already exists (C18).

- **API filter.** GET /api/doctors takes an optional `weekday` query parameter, 1 to 7 with 1 = Monday
  (A-05, C2). `DoctorService.list` validates it with `oneOf` like the status filter, so any other value
  is a 400 VALIDATION error naming the `weekday` field (C7, C8, A-02). `DoctorRepo.list` adds
  `EXISTS (SELECT 1 FROM availability_block ab WHERE ab.doctor_id = d.id AND ab.weekday = $n)` to the
  WHERE clause it already shares between the page query and the `count(*)` (C3).
  Trade-off: EXISTS instead of a JOIN keeps one row per doctor, so a doctor with two blocks on the day
  is neither listed twice nor counted twice (split S-2 AC4, S-4 AC2 to AC4). The order
  `lower(d.full_name), d.id` and the 20-per-page paging are unchanged (C4).
- **API weekdays.** Every list item carries `weekdays`, the distinct weekdays of the doctor's blocks in
  ascending order, or [] (A-06). The repository selects it with a correlated
  `ARRAY(SELECT DISTINCT weekday FROM availability_block WHERE doctor_id = d.id ORDER BY weekday)` in
  the list query only. `DoctorRepo.get` and GET /api/doctors/:id are unchanged.
  Trade-off: one sub-select per row of a 20-row page, instead of a second query and a merge in the
  service; acceptable at this page size.
- **Types.** A new `DoctorListItem` extends DoctorSummary with `weekdays: number[]`, named like
  `PatientListItem` (C11). `DoctorListRow` (C10) extends DoctorListItem instead of DoctorSummary, so
  the with_today rows keep today_count and gain weekdays. The web mirror changes the same way (C12).
- **Web.** `DoctorsPage` (C20) reads `weekday` from the address next to the other filters (C15) and
  sends it through `doctorsWithToday`, which passes parameters through unchanged (C13).
  - The filter's choices are "Any day" (empty) and Monday to Sunday with values 1 to 7, labelled from
    `WEEKDAYS` (C14, A-03).
  - A new column "Works on" sits after Status and before Today (A-01). It shows `weekdays` mapped
    through a new `weekdayShort` helper in format.ts and joined with ", ", or "No availability" when
    the array is empty.
  - `weekdayShort` derives the short names from `WEEKDAYS` (first three letters: Mon to Sun).
    Trade-off: one list of names instead of a second hand-written list.
  - Changing the filter clears the page number, as the existing `set` helper does for every filter.
  - A bad `weekday` in the address reaches the API and comes back as the 400, which the page shows in
    `ErrorBanner` (C19).

Story coverage:
- S-1 → CO-1, CO-3, CO-4, CO-5, CO-6, EP-1.
- S-2 → CO-1, CO-2, CO-5, EP-1.
- S-3 → CO-1 (the weekday clause is ANDed with the existing filters), EP-1.
- S-4 → CO-1 (the shared WHERE drives both `total` and the page). For S-4 AC4, the HMS-41 count line
  is not in the pinned code. Once it is, it reads the same `total`, so it needs no extra change.
- S-5 → CO-5, CO-8.
- S-6 → CO-2, CO-5.
- S-7 → CO-5 (every other column, the Today link, search and the empty message stay as they are).

## Components
- CO-1 DoctorRepo.list and DoctorFilter (changed, api):
  - `DoctorFilter` gains `weekday?: number` (C5).
  - `list` adds the EXISTS clause when `weekday` is set and selects `weekdays` per row.
  - The list returns `DoctorListItem[]`.
- CO-2 DoctorService.list (changed, api):
  - Reads `weekday` with `f.oneOf('weekday', ['1','2','3','4','5','6','7'])` and passes it to the
    repository as a number.
  - Return type becomes `Page<DoctorListItem | DoctorListRow>`.
- CO-3 API types (changed, api): new `DoctorListItem extends DoctorSummary { weekdays: number[] }`;
  `DoctorListRow extends DoctorListItem`.
- CO-4 Web API types (changed, web): the same two changes in web/src/api/types.ts.
- CO-5 DoctorsPage (changed, web):
  - Adds the `weekday` filter to the filters object and a "Works on" select ("Any day", Monday to
    Sunday).
  - Adds the "Works on" header and cell between Status and Today.
- CO-6 format.ts (changed, web): new `weekdayShort(isoWeekday)` returning the first three letters of
  the `WEEKDAYS` name.
- CO-7 doctorsRouter GET / (existing, api): unchanged; passes `req.query` through.
- CO-8 api client doctorsWithToday (existing, web): unchanged; passes list parameters through.
- EP-1 GET /api/doctors (changed). Fields:
  - `weekday` (query string, optional): one of 1 to 7, with 1 = Monday and 7 = Sunday. Absent or
    empty means Any day; any other value is a 400 VALIDATION error with fields.weekday. Example "6".
    Known (A-05).
  - `items[].weekdays` (integer[], never null): the distinct weekdays 1 to 7 on which the doctor has
    at least one availability block, ascending; [] when none. Example [1, 3, 6]. Known (A-06).
  - `total` and `page_size` keep their meaning: matching doctors, 20 per page.

## Known
- CO-1: the repository and its filter type are in the code (C5, C6); the filter and field shape come
  from A-05 and A-06.
- CO-2: the service list method and its `oneOf` validation are in the code (C7, C8, C9); the parameter
  comes from A-05.
- CO-3: `DoctorListRow` (C10) and the `PatientListItem` naming (C11) are in api/src/types.ts; the field
  comes from A-06.
- CO-4: the web mirror of `DoctorListRow` is in the code (C12).
- CO-5: `DoctorsPage` and its address-based filters are in the code (C15, C20); the column position
  comes from A-01 and the labels from A-03.
- CO-6: `WEEKDAYS` is in format.ts (C14).
- CO-7: the router passes `req.query` through (C16).
- CO-8: `doctorsWithToday` passes parameters through (C13).
- EP-1: GET /api/doctors exists (C18); its new fields come from A-05 and A-06, and the error from A-02.

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-05 (Q-01): Which query parameter and value format does the Works on filter use? → "weekday=1..7
  (proposed default)". Decides EP-1, CO-1, CO-2, CO-5. No mismatch with the inputs.
- A-06 (Q-02): How does GET /api/doctors return each doctor's weekdays? → "weekdays: number[] on list
  items (proposed default)". Decides EP-1, CO-1, CO-3, CO-4. No mismatch with the inputs.
