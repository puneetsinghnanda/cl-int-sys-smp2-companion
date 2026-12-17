---
schema: intent.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: req
attempt: 2
skill: requirement-review@1.6.0
inputs:
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md
  sha256: f8f35d1ac3ca453156af1bf675232cffe2768fb76f94a014c960141c5ad7ec40
- path: context/intent-baseline.md
  sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
- path: context/glossary.md
  sha256: d37506fa79f3bbd7b3c58bc8fb65d64e13316e9b8b94b42a899f679176c8eb09
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
- id: C1
  text: The hospital time zone is `Asia/Kolkata`
  cites:
  - context/intent-baseline.md#constraints
- id: C2
  text: The ticket asks for seven columns, `Monday to Sunday`, one row per slot time,
    for the week containing the selected date
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L17
- id: C3
  text: The day schedule marks a slot with an appointment BOOKED, and an empty slot
    whose start is at or before now `PAST`, otherwise FREE
  cites:
  - sample-system:api/src/services/doctorService.ts#L161
- id: C4
  text: 'The day schedule links a free slot to the booking page with the doctor, date
    and start time: `/appointments/new?doctorId=`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L192
- id: C5
  text: 'The day schedule links a booked slot to the appointment page: `/appointments/${s.appointment.id}`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L188
- id: C6
  text: The doctor page reads the selected day from the URL with `searchParams.get('date')`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L31
- id: C7
  text: Without a ?date= value the selected day starts as `todayIn(timeZone)`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L32
- id: C8
  text: 'The Next 7 days links open the doctor page at a chosen day: `?date=${n.date}`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L123
- id: C9
  text: 'An Inactive doctor gets no Next 7 days summary: `doctor.status === ''INACTIVE''`'
  cites:
  - sample-system:api/src/services/doctorService.ts#L75
- id: C10
  text: The doctor page has a `Next 7 days` section followed by an Upcoming appointments
    section
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L108
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L143
- id: C11
  text: The slots endpoint of a doctor is a generated fact in `api/src/routes/doctors.ts`
  cites:
  - context/generated/api-inventory.json#http:GET:/api/doctors/:id/slots
- id: C12
  text: 'New requirements get tests that name their ID: `New requirements get new
    IDs and tests`'
  cites:
  - context/test-strategy.md#requirement-ids
- id: C13
  text: Appointment pages are served at the UI route `/appointments/:id`
  cites:
  - context/generated/api-inventory.json#ui:/appointments/:id
- id: C14
  text: Slot start times of a weekday come from `slotStarts`, which steps through
    each availability block by the slot length
  cites:
  - sample-system:api/src/lib/slots.ts#L10-L18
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
resolves:
- id: F-1
  how: 'REQ-8 is split: REQ-19 says past weeks can be viewed and REQ-8 says a past
    week shows no Free cells.'
assumed: []
unknown: []
requirements:
- id: REQ-1
  title: Week calendar section
  type: functional
  status: known
  statement: The doctor page has a section titled Week calendar with seven day columns,
    Monday to Sunday in the hospital time zone, and one row per slot time.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L17
  - context/intent-baseline.md#constraints
- id: REQ-2
  title: Week shown follows the selected date, default current week
  type: functional
  status: known
  statement: The calendar shows the week that contains the selected date of the doctor
    page; with no selected date it opens on the current week.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L17
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L32
  - runs/run_01MA1NMY0GNP4SK773JAYGBV8M/ide-answers.md#a-02
- id: REQ-3
  title: Booked and Free cells follow the day schedule
  type: functional
  status: known
  statement: Each cell shows the slot as Booked, with the patient's name, or Free,
    by the same rule the day schedule uses for that day.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L18
  - sample-system:api/src/services/doctorService.ts#L161
- id: REQ-4
  title: Past cells
  type: functional
  status: known
  statement: A slot with no appointment whose start has passed shows as Past; a passed
    slot that holds an appointment shows as Booked, as in the day schedule.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L18
  - sample-system:api/src/services/doctorService.ts#L161
  - runs/run_01MA1NMY0GNP4SK773JAYGBV8M/ide-answers.md#a-01
- id: REQ-5
  title: Unavailable cells
  type: functional
  status: known
  statement: A day or time outside the doctor's availability for that weekday shows
    as an empty, unavailable cell.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L19
- id: REQ-6
  title: Week controls
  type: functional
  status: known
  statement: Previous week, Next week and This week controls change the week shown.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L20
- id: REQ-7
  title: Selected date moves with the week
  type: functional
  status: known
  statement: Previous week and Next week move the selected date by 7 days and This
    week sets it to today, so the Day schedule shows the same date as the week.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L20
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L31
  - runs/run_01MA1NMY0GNP4SK773JAYGBV8M/ide-answers.md#a-02
- id: REQ-19
  title: Past weeks can be viewed
  type: functional
  status: known
  statement: Weeks in the past can be viewed with the week controls.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L20
- id: REQ-8
  title: Past weeks have no Free cells
  type: functional
  status: known
  statement: A week in the past shows no Free cells.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L20
  - sample-system:api/src/services/doctorService.ts#L161
- id: REQ-9
  title: Free cell opens booking
  type: functional
  status: known
  statement: Clicking a Free cell opens the existing booking page with that doctor,
    date and start time already chosen.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L21
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L192
- id: REQ-10
  title: Booked cell opens the appointment
  type: functional
  status: known
  statement: Clicking a Booked cell opens that appointment's detail page.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L21
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L188
  - context/generated/api-inventory.json#ui:/appointments/:id
- id: REQ-11
  title: Day header links to the day schedule
  type: functional
  status: known
  statement: A day column header links to the day schedule for that date, which is
    the doctor page opened with that ?date= value.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L22
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L123
- id: REQ-12
  title: Inactive doctor shows no section
  type: functional
  status: known
  statement: An Inactive doctor shows no Week calendar section.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L23
  - sample-system:api/src/services/doctorService.ts#L75
- id: REQ-13
  title: Rest of the doctor page unchanged
  type: constraint
  status: known
  statement: The rest of the doctor page is unchanged.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L24
- id: REQ-14
  title: No new data store
  type: constraint
  status: known
  statement: The calendar needs no new data store.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L25
- id: REQ-15
  title: Section placement
  type: functional
  status: known
  statement: The Week calendar section sits on the doctor page after the Next 7 days
    section and before Upcoming appointments.
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L108
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L143
  - runs/run_01MA1NMY0GNP4SK773JAYGBV8M/ide-answers.md#a-03
- id: REQ-16
  title: Any new endpoint has a test naming its requirement ID
  type: constraint
  status: known
  statement: Any new API endpoint is covered by a test that names its requirement
    ID.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L25
  - context/test-strategy.md#requirement-ids
- id: REQ-17
  title: New endpoint reuses the slot logic
  type: constraint
  status: known
  statement: Any new API endpoint for the calendar reuses the slot logic behind GET
    /api/doctors/:id/slots.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L25
  - context/generated/api-inventory.json#http:GET:/api/doctors/:id/slots
- id: REQ-18
  title: Rows are the distinct slot times of the week
  type: functional
  status: known
  statement: The rows are every distinct slot start time the doctor has on any day
    of the shown week, in time order; a day with no slot at a row's time shows the
    unavailable cell.
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L17
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L19
  - sample-system:api/src/lib/slots.ts#L10-L18
  - runs/run_01MA1NMY0GNP4SK773JAYGBV8M/ide-answers.md#a-04
unknowns: []
questions: []
answers:
- id: A-01
  kind: question
  about: Q-01
  answer: Booked (proposed default)
  requirements:
  - REQ-4
  mismatch:
    text: The ticket says slots that have already passed show as Past; the user decided
      that a passed slot holding an appointment shows as Booked, as in the day schedule.
    cites:
    - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/ticket.md#L18
- id: A-02
  kind: question
  about: Q-02
  answer: Selected date moves with the week (proposed default)
  requirements:
  - REQ-2
  - REQ-7
- id: A-03
  kind: assumption
  about: REQ-15
  answer: Yes, confirm
  requirements:
  - REQ-15
- id: A-04
  kind: assumption
  about: REQ-18
  answer: Yes, confirm
  requirements:
  - REQ-18
glossary:
- term: Slot
  found: true
- term: Inactive
  found: true
- term: Front-desk staff
  found: true
---
# Requirements review: HMS-47

## Summary
The ticket adds a "Week calendar" section to the doctor page: seven day columns (Monday to Sunday) with one row per slot time, showing each slot as Booked, Free or Past by the same rule as the existing day schedule, with week navigation and links into booking, the appointment page and the day schedule. Inactive doctors get no section and the rest of the page stays unchanged. Main risks are keeping the calendar and the day schedule on one slot rule, and the week controls interacting with the page's selected date. Both were settled in the IDE, so no question is left open.

## Requirements
- REQ-1 Week calendar section (known): the doctor page has a Week calendar with seven day columns, Monday to Sunday in the hospital time zone, and one row per slot time.
- REQ-2 Week shown follows the selected date, default current week (known): the week that contains the selected date; the current week when none is selected.
- REQ-3 Booked and Free cells follow the day schedule (known): Booked shows the patient's name; Free and Booked use the day schedule's rule.
- REQ-4 Past cells (known): an empty slot whose start has passed shows Past; a passed slot with an appointment shows Booked.
- REQ-5 Unavailable cells (known): a day or time outside the doctor's availability shows as an empty, unavailable cell.
- REQ-6 Week controls (known): Previous week, Next week and This week change the week shown.
- REQ-7 Selected date moves with the week (known): Previous and Next move the selected date by 7 days, This week sets it to today.
- REQ-8 Past weeks have no Free cells (known): a week in the past shows no Free cells.
- REQ-9 Free cell opens booking (known): opens the booking page with doctor, date and start time chosen.
- REQ-10 Booked cell opens the appointment (known): opens that appointment's detail page.
- REQ-11 Day header links to the day schedule (known): a day column header links to the day schedule for that date.
- REQ-12 Inactive doctor shows no section (known): no Week calendar for an Inactive doctor.
- REQ-13 Rest of the doctor page unchanged (known).
- REQ-14 No new data store (known): the calendar needs no new data store.
- REQ-15 Section placement (known): after the Next 7 days section and before Upcoming appointments.
- REQ-16 Any new endpoint has a test naming its requirement ID (known).
- REQ-17 New endpoint reuses the slot logic (known): any new API endpoint reuses the slot logic behind GET /api/doctors/:id/slots.
- REQ-18 Rows are the distinct slot times of the week (known): every distinct slot start time of any day of the shown week, in time order; a day with no slot at that time shows the unavailable cell.
- REQ-19 Past weeks can be viewed (known): the week controls can move to a week in the past.

## Resolved review findings
- F-1: REQ-8 is split: REQ-19 says past weeks can be viewed and REQ-8 says a past week shows no Free cells.

## Known
- REQ-1, REQ-3, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-16, REQ-17, REQ-19: stated in the ticket and checked against the product code or context pack.
- REQ-2, REQ-4, REQ-7, REQ-15, REQ-18: decided by the user's answers A-02, A-01, A-02, A-03 and A-04.

## Assumed
None

## Unknown
None

## Open questions
None open.

Answered in the IDE:
- A-01, Q-01, past slot that holds an appointment: user chose "Booked (proposed default)"; decided REQ-4. Mismatch with the ticket: the ticket says passed slots show as Past (ticket.md#L18), the user decided a passed slot with an appointment shows as Booked, as the day schedule does.
- A-02, Q-02, what the week controls do to the selected date: user chose "Selected date moves with the week (proposed default)"; decided REQ-2 and REQ-7.
- A-03, REQ-15, placement of the section: user confirmed "Yes, confirm"; decided REQ-15.
- A-04, REQ-18, which times the rows show: user confirmed "Yes, confirm"; decided REQ-18.

## Out of scope
- The look of the calendar (colours, cell size) is left to design; the ticket does not set it.
