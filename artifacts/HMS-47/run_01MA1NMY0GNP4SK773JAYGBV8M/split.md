---
schema: stories.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md
  sha256: 71b90eeb51eaecc61c19ad41e1f777b866126e17315e52688d4d6fc3d6d3c562
- path: context/glossary.md
  sha256: d37506fa79f3bbd7b3c58bc8fb65d64e13316e9b8b94b42a899f679176c8eb09
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
- id: C1
  text: The Week calendar has seven day columns, `Monday to Sunday`, in the hospital
    time zone, one row per slot time
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-1
- id: C2
  text: The calendar shows the week of the selected date and opens on the `current
    week`
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-2
- id: C3
  text: A slot with no appointment whose start has passed `shows as Past`
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-4
- id: C4
  text: The day schedule treats a slot starting at or before now as `PAST`
  cites:
  - sample-system:api/src/services/doctorService.ts#L161
- id: C5
  text: Previous week and Next week move the selected date; `This week sets it to
    today`
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-7
- id: C6
  text: The rows are every `distinct slot start time` of the shown week
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-18
- id: C7
  text: The hospital time zone is `Asia/Kolkata`
  cites:
  - context/intent-baseline.md#constraints
- id: C8
  text: A Free cell opens the existing `booking page` with doctor, date and start
    time chosen
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-9
- id: C9
  text: 'An Inactive doctor shows no Week calendar: `Inactive doctor`'
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-12
- id: C10
  text: 'Tests are named with their requirement ID: `whose name starts with its ID`'
  cites:
  - context/test-strategy.md#requirement-ids
- id: C11
  text: A Cancelled appointment is called off and `its slot becomes free again`
  cites:
  - context/glossary.md#cancelled
- id: C12
  text: The day schedule lists only `non-cancelled` appointments of the day
  cites:
  - sample-system:api/src/services/doctorService.ts#L21
- id: C13
  text: Weeks in the past `can be viewed` with the week controls
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/req.md#item:REQ-19
resolves:
- id: F-1
  how: Added S-6 AC4 so the rest of the page is checked for an Inactive doctor too.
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
stories:
- id: S-1
  title: See the doctor's week as a grid of day columns and slot-time rows
  trace:
  - REQ-1
  - REQ-5
  - REQ-15
  - REQ-18
  acceptance_criteria:
  - id: AC1
    text: Given an Active doctor with availability, when staff open the doctor page,
      then a Week calendar section shows seven day columns from Monday to Sunday,
      placed after the Next 7 days section and before Upcoming appointments.
  - id: AC2
    text: Given a doctor with slots at 09:00 and 09:30 on Monday and at 09:00 and
      10:00 on Friday, when the week is shown, then the rows are 09:00, 09:30 and
      10:00 in that order, each time once.
  - id: AC3
    text: Given the same doctor, when the week is shown, then Friday at 09:30, which
      has no slot, is an empty, unavailable cell.
  - id: AC4
    text: Given the same doctor has no availability on Tuesday, when the week is shown,
      then every Tuesday cell is an empty, unavailable cell.
- id: S-2
  title: Each cell shows Booked, Free or Past as the day schedule does
  trace:
  - REQ-3
  - REQ-4
  acceptance_criteria:
  - id: AC1
    text: Given a future slot with a Scheduled appointment, when the week is shown,
      then its cell shows Booked with the patient's name.
  - id: AC2
    text: Given a future slot with no appointment, when the week is shown, then its
      cell shows Free.
  - id: AC3
    text: Given the current time is 09:10 and the 09:00 slot has no appointment, when
      the week is shown, then that cell shows Past.
  - id: AC4
    text: Given the current time is exactly 09:00 and the 09:00 slot has no appointment,
      when the week is shown, then that cell shows Past, as the day schedule does
      for a slot starting at the current time.
- id: S-3
  title: The calendar opens on the right week
  trace:
  - REQ-1
  - REQ-2
  acceptance_criteria:
  - id: AC1
    text: Given today is Tuesday 2026-12-15 (2026-12-15 is a Tuesday) and the page
      has no date in its address, when staff open the doctor page, then the calendar
      shows Monday 2026-12-14 to Sunday 2026-12-20.
  - id: AC2
    text: Given the page address selects 2026-12-30 (2026-12-30 is a Wednesday, two
      weeks after Wednesday 2026-12-16), when staff open the doctor page, then the
      calendar shows Monday 2026-12-28 to Sunday 2027-01-03 and the Day schedule shows
      2026-12-30.
  - id: AC3
    text: Given the hospital time zone is Asia/Kolkata = UTC+05:30, so 00:30 local
      on Monday 2026-12-21 is 19:00 UTC on Sunday 2026-12-20, when staff open the
      doctor page at that instant, then the calendar shows the week starting Monday
      2026-12-21, not the week before.
- id: S-4
  title: Move between weeks, including past weeks
  trace:
  - REQ-6
  - REQ-7
  - REQ-8
  - REQ-19
  acceptance_criteria:
  - id: AC1
    text: Given the calendar shows Monday 2026-12-14 to Sunday 2026-12-20 with selected
      date 2026-12-15, when staff press Next week, then it shows Monday 2026-12-21
      to Sunday 2026-12-27 and the selected date is 2026-12-22.
  - id: AC2
    text: Given the same week and selected date, when staff press Previous week, then
      it shows Monday 2026-12-07 to Sunday 2026-12-13 and the selected date is 2026-12-08.
  - id: AC3
    text: Given the calendar shows Monday 2026-12-21 to Sunday 2026-12-27 and today
      is Tuesday 2026-12-15, when staff press This week, then it shows Monday 2026-12-14
      to Sunday 2026-12-20 and the selected date is 2026-12-15.
  - id: AC4
    text: Given the calendar shows the week of Monday 2026-12-07 and today is Tuesday
      2026-12-15, when the week is shown, then slots with no appointment show Past
      and no cell shows Free.
- id: S-5
  title: Cells and day headers lead to booking, the appointment and the day schedule
  trace:
  - REQ-9
  - REQ-10
  - REQ-11
  acceptance_criteria:
  - id: AC1
    text: Given a Free cell for Wednesday 2026-12-16 at 10:00, when staff click it,
      then the booking page opens with that doctor, the date 2026-12-16 and that slot's
      start time already chosen.
  - id: AC2
    text: Given two Booked cells in the same row on different days, when staff click
      the second one, then the detail page of that cell's appointment opens, not the
      first one's.
  - id: AC3
    text: Given the calendar shows the week of Monday 2026-12-14, when staff click
      the header of Thursday 2026-12-17, then the doctor page shows the Day schedule
      for 2026-12-17 and the calendar still shows the same week.
- id: S-6
  title: Inactive doctors get no calendar and the rest of the page stays as it is
  trace:
  - REQ-12
  - REQ-13
  acceptance_criteria:
  - id: AC1
    text: Given an Inactive doctor with availability and an upcoming appointment,
      when staff open the doctor page, then no Week calendar section is shown.
  - id: AC2
    text: Given an Active doctor with an upcoming appointment, when staff open the
      doctor page, then the doctor details, Weekly availability, Next 7 days, Upcoming
      appointments and Day schedule show what they showed before this change.
  - id: AC3
    text: Given an Active doctor with no upcoming appointment, when staff open the
      doctor page, then those same sections show what they showed before this change.
  - id: AC4
    text: Given an Inactive doctor with an upcoming appointment, when staff open the
      doctor page, then the doctor details, Weekly availability, Upcoming appointments
      with its Inactive warning, and Day schedule show what they showed before this
      change.
- id: S-7
  title: The calendar reuses the slot logic and adds no data store
  trace:
  - REQ-14
  - REQ-16
  - REQ-17
  acceptance_criteria:
  - id: AC1
    text: Given the change is reviewed, when its files are listed, then it adds no
      new table, migration or other data store.
  - id: AC2
    text: Given a new API endpoint added for the calendar, when it is called for a
      doctor and a day of the shown week, then each slot's state equals the state
      returned by GET /api/doctors/:id/slots for the same doctor and day.
  - id: AC3
    text: Given a new API endpoint added for the calendar, when the test suite runs,
      then a passing test whose name starts with that endpoint's requirement ID exists.
- id: S-8
  title: A slot's cell follows the status of its appointment
  trace:
  - REQ-3
  - REQ-4
  acceptance_criteria:
  - id: AC1
    text: Given the current time is 09:10 and the 09:00 slot holds a Completed appointment,
      when the week is shown, then that cell shows Booked with the patient's name,
      not Past.
  - id: AC2
    text: Given a future slot whose only appointment is Cancelled, when the week is
      shown, then its cell shows Free, not Booked.
  - id: AC3
    text: Given the current time is 09:10 and the 09:00 slot's only appointment is
      Cancelled, when the week is shown, then that cell shows Past, not Booked.
---
# Stories: HMS-47

## Stories
- S-1 See the doctor's week as a grid of day columns and slot-time rows (REQ-1, REQ-5, REQ-15, REQ-18). AC1 to AC4: seven columns Monday to Sunday placed after Next 7 days; rows are the distinct slot times (09:00, 09:30, 10:00); a time with no slot and a day with no availability are unavailable cells.
- S-2 Each cell shows Booked, Free or Past as the day schedule does (REQ-3, REQ-4). AC1 to AC4: Booked with the patient's name, Free, Past after the slot start, and Past exactly at the start time.
- S-3 The calendar opens on the right week (REQ-1, REQ-2). AC1 to AC3: the current week with no date, the week of a chosen date across a year end, and the week at 00:30 local on a Monday, which is still Sunday in UTC.
- S-4 Move between weeks, including past weeks (REQ-6, REQ-7, REQ-8, REQ-19). AC1 to AC4: Next week and Previous week move the selected date by 7 days, This week sets it to today, a past week can be viewed (AC2) and has no Free cells (AC4).
- S-5 Cells and day headers lead to booking, the appointment and the day schedule (REQ-9, REQ-10, REQ-11). AC1 to AC3.
- S-6 Inactive doctors get no calendar and the rest of the page stays as it is (REQ-12, REQ-13). AC1 to AC4: Inactive doctor gets no section, Active doctor with and without an upcoming appointment keeps the other sections, and an Inactive doctor keeps the other sections too.
- S-7 The calendar reuses the slot logic and adds no data store (REQ-14, REQ-16, REQ-17). AC1 to AC3.
- S-8 A slot's cell follows the status of its appointment (REQ-3, REQ-4). AC1 to AC3: a passed slot with a Completed appointment stays Booked; a Cancelled appointment leaves the slot Free when it is in the future and Past when it has passed.

## Resolved review findings
- F-1: Added S-6 AC4 so the rest of the page is checked for an Inactive doctor too.

## Known
- S-1, S-2, S-3, S-4, S-5, S-6, S-7 and S-8 rest only on known requirements, so all eight are known.

## Assumed
None

## Unknown
None

## Open questions
None
