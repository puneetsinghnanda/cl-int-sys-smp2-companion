---
schema: design.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: design
attempt: 2
skill: design@1.10.0
inputs:
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/impact.md
  sha256: f12d02a57a998a5c0d9a04b9de8d7443b6cc0822db658939e3004f1421acae76
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/split.md
  sha256: a39ec5d9c6b9f9777e5a278a7b07830611c45aa2090ec64087875b9d3df43955
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md
  sha256: 71b90eeb51eaecc61c19ad41e1f777b866126e17315e52688d4d6fc3d6d3c562
- path: context/intent-baseline.md
  sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
- path: context/architecture.md
  sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d
- path: context/generated/module-map.json
  sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d
- path: context/generated/api-inventory.json
  sha256: 0a3635e6f8ac48b970653af93229d711a2d0a5f0988348880c231d64c9224960
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
- id: C1
  text: The doctor page is the component `DoctorDetailPage`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L26
- id: C2
  text: 'The selected date is page state that starts from the address or today: `urlDate
    ?? todayIn(timeZone)`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L32
- id: C3
  text: The Day schedule loads one day with `api.schedule(id, date)`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L39
- id: C4
  text: 'The slots endpoint already returns the slot state: `state: ''FREE'' | ''BOOKED''
    | ''PAST''`'
  cites:
  - sample-system:api/src/services/doctorService.ts#L20
- id: C5
  text: 'A Free slot links to booking with doctor, date and start time: `&start=${encodeURIComponent(s.start)}`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L192
- id: C6
  text: 'A booked slot links to its appointment: `/appointments/${s.appointment.id}`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L188
- id: C7
  text: The hook `useAsync` reloads whenever its key changes and ignores late results
  cites:
  - sample-system:web/src/hooks/useAsync.ts#L9
- id: C8
  text: The date helper `todayIn` and the weekday names `WEEKDAYS` already exist in
    the web format helpers
  cites:
  - sample-system:web/src/lib/format.ts#L3
  - sample-system:web/src/lib/format.ts#L32
- id: C9
  text: Page components live in `../components/AppointmentTable` style files under
    web/src/components
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L4
- id: C10
  text: Web tests name the ticket and requirement, for example `HMS-7 REQ-1`, and
    live in web/src/__tests__
  cites:
  - sample-system:web/src/__tests__/DoctorDetailPage.test.tsx#L38
- id: C11
  text: The slots route of a doctor already exists in `api/src/routes/doctors.ts`
  cites:
  - context/generated/api-inventory.json#http:GET:/api/doctors/:id/slots
- id: C12
  text: The booking page already exists at the UI route in `web/src/App.tsx`
  cites:
  - context/generated/api-inventory.json#ui:/appointments/new
- id: C13
  text: The appointment detail page already exists at the UI route in `web/src/App.tsx`
  cites:
  - context/generated/api-inventory.json#ui:/appointments/:id
- id: C14
  text: The page shows the Book appointment button only when `d.status === 'ACTIVE'`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L62
- id: C15
  text: 'The web module holds all of this: `web/package.json`'
  cites:
  - context/generated/module-map.json#module:sample-system:web
- id: C17
  text: 'The page re-syncs its state from the address only when it changes: `setDate(urlDate)`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L35
- id: C18
  text: Each slot carries a local time text in `label`, for example 09:00, set where
    the day's slots are built
  cites:
  - sample-system:api/src/lib/slots.ts#L42
- id: C19
  text: The page's loading placeholders come from the `Loading` components file
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L6
- id: C20
  text: The web format helpers already export `addDaysTo` for YYYY-MM-DD day arithmetic
  cites:
  - context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:addDaysTo
resolves:
- id: F-1
  how: The week helpers reuse the existing addDaysTo instead of adding a second addDays.
trace:
- REQ-1
- REQ-2
- REQ-3
- REQ-4
- REQ-5
- REQ-6
- REQ-7
- REQ-8
- REQ-9
- REQ-10
- REQ-11
- REQ-12
- REQ-13
- REQ-14
- REQ-15
- REQ-16
- REQ-17
- REQ-18
- REQ-19
known:
- S-1
- S-2
- S-3
- S-4
- S-5
- S-6
- S-7
- S-8
assumed: []
unknown: []
questions: []
components:
- id: CO-1
  name: WeekCalendar
  module: module:sample-system:web
  change: new
  cites:
  - context/generated/module-map.json#module:sample-system:web
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L4
- id: CO-2
  name: DoctorDetailPage
  module: module:sample-system:web
  change: changed
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L26
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L62
- id: CO-3
  name: week-date helpers
  module: module:sample-system:web
  change: new
  cites:
  - context/generated/module-map.json#module:sample-system:web
  - sample-system:web/src/lib/format.ts#L32
- id: CO-4
  name: api client schedule method
  module: module:sample-system:web
  change: existing
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L39
- id: CO-5
  name: DoctorService slot rule
  module: module:sample-system:api
  change: existing
  cites:
  - sample-system:api/src/services/doctorService.ts#L20
  - context/generated/module-map.json#module:sample-system:api
- id: CO-6
  name: DoctorDetailPage tests
  module: module:sample-system:web
  change: changed
  cites:
  - sample-system:web/src/__tests__/DoctorDetailPage.test.tsx#L38
endpoints:
- id: EP-1
  method: GET
  path: /api/doctors/:id/slots
  change: existing
  fields: []
  cites:
  - context/generated/api-inventory.json#http:GET:/api/doctors/:id/slots
  - sample-system:api/src/services/doctorService.ts#L20
  - runs/run_01MA1NMY0GNP4SK773JAYGBV8M/ide-answers.md#a-05
answers: []
---
# Design: HMS-47

## Overview
The Week calendar is built in the web module only. A new component, `WeekCalendar` (CO-1), is placed on `DoctorDetailPage` (CO-2) in its own card section after the Next 7 days section and before Upcoming appointments, for Active doctors only (S-6). The week is derived from the page's existing selected date, so Previous week and Next week move that date by 7 days and This week sets it to today, which keeps the Day schedule on the same date (S-3, S-4). The calendar gets its data from the existing slots endpoint (EP-1, A-05) with one call per day of the shown week, using the existing client method (CO-4); the server already marks each slot FREE, BOOKED or PAST (CO-5), so the calendar adds no slot rule of its own (S-2, S-7, S-8).

Choices and trade-offs:
- Seven calls to the existing endpoint instead of a new week endpoint: no API change and no second copy of the slot rule, at the cost of seven requests per week.
- Week derived from the selected date instead of a separate week state: the page state `date` is the one source of truth for both the calendar and the Day schedule, at the cost of coupling the calendar to the page's date. The address only seeds that state (it is read at load and re-synced when it changes, C17); the week controls and the day headers set the state directly through `onDateChange`, so a header click moves the state even when the address already holds that date.
- Date arithmetic on YYYY-MM-DD strings in new helpers (CO-3) instead of on local instants: the week cannot shift with the browser's time zone, and "today" still comes from `todayIn` in the hospital zone.
- Rows are the union of the slot times returned for the seven days, in time order; a day with no slot at a time shows an empty unavailable cell (S-1). The key of a row is the slot's local `label` (HH:MM text, C18), never the UTC `start`, which differs from day to day; rows sort by label, which orders HH:MM text correctly.
- While the week loads, the calendar shows the table skeleton the page's loading file already provides (C19), so the page keeps its look.
- Header, Free and Booked cells are links using the same address shapes the Day schedule already uses (S-5).

## Components
- CO-1 WeekCalendar (new, module:sample-system:web): a component in the new file web/src/components/WeekCalendar.tsx that renders the grid from seven day schedules, the three week controls and the cell and header links. Props, exactly: `doctorId: number` (the doctor whose slots are read), `date: string` (the selected date, YYYY-MM-DD; the week shown is the Monday-to-Sunday week that contains it), `today: string` (today in the hospital time zone, YYYY-MM-DD, from `todayIn`) and `onDateChange: (date: string) => void` (called with a YYYY-MM-DD date). Previous week calls `onDateChange(addDaysTo(date, -7))`, Next week calls `onDateChange(addDaysTo(date, 7))`, This week calls `onDateChange(today)`, and a day header is a link to `/doctors/<doctorId>?date=<day>` whose click also calls `onDateChange(<day>)`. Each cell is addressed by day (YYYY-MM-DD) and slot label (HH:MM). A Booked cell shows only the patient's name.
- CO-2 DoctorDetailPage (changed, module:sample-system:web): renders `<WeekCalendar doctorId={d.id} date={date} today={todayIn(timeZone)} onDateChange={setDate} />` in a new card section for Active doctors, between the Next 7 days section and Upcoming appointments, and leaves every other section as it is.
- CO-3 week-date helpers (new, module:sample-system:web): the new file web/src/lib/week.ts with `weekStart(date: string): string` and `weekDays(date: string): string[]`, both built on the existing `addDaysTo` of the web format helpers (C20) for the day arithmetic, which is not duplicated. Every date is YYYY-MM-DD, calculated on the calendar date alone with no time zone; `weekStart` returns the Monday on or before the date; `weekDays` returns the seven dates from that Monday to the Sunday in order. The week controls also use `addDaysTo(date, -7)` and `addDaysTo(date, 7)`.
- CO-4 api client schedule method (existing, module:sample-system:web): called once per day of the shown week.
- CO-5 DoctorService slot rule (existing, module:sample-system:api): returns each slot's state; not changed.
- CO-6 DoctorDetailPage tests (changed, module:sample-system:web): new tests named with HMS-47 and the requirement ID, beside the existing HMS-7 and HMS-9 tests.
- EP-1 GET /api/doctors/:id/slots (existing): no new or changed fields, so there is no contract to specify.

## Resolved review findings
- F-1: The week helpers reuse the existing addDaysTo instead of adding a second addDays.

## Known
- S-1 to S-8: each story is served by CO-1 to CO-6 and EP-1, with no unserved story.

## Assumed
None

## Unknown
None

## Open questions
None open. Answered in the IDE: none in this step; the choices above follow from answers A-02 (selected date moves with the week), A-03 (section placement), A-04 (rows are the distinct slot times) and A-05 (reuse the existing slots endpoint).
