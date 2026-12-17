---
schema: test-plan.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: tplan
attempt: 3
skill: test-plan@1.5.0
inputs:
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/split.md
  sha256: a39ec5d9c6b9f9777e5a278a7b07830611c45aa2090ec64087875b9d3df43955
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md
  sha256: 809c3caa93a80e5465cc2c86b65e1e87daf6e40f4af9bf922f9b62bc8486ab59
- path: context/test-strategy.md
  sha256: 5e2aaa484c80db824e24ead30ca1d3d6e0b6d7e9a5fb80e690e6a1b8463982b5
- path: context/generated/test-layout.json
  sha256: 325663739821a413251951aea918a7212b3f9ca4cbc85eab4add31f1d509b095
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
- id: C1
  text: Web tests use Vitest with jsdom and `Testing Library`
  cites:
  - context/test-strategy.md#layers
- id: C2
  text: API tests use `Supertest` against a throwaway PostgreSQL with a fixed clock
  cites:
  - context/test-strategy.md#layers
- id: C3
  text: 'The calendar reuses the existing slots endpoint with no new or changed fields:
    `/api/doctors/:id/slots`'
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:EP-1
- id: C4
  text: The new component is `WeekCalendar` in the web module
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:CO-1
- id: C5
  text: The threat model requires the week helpers to `reject any input` that is not
    a real YYYY-MM-DD date
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/threat.md#item:T-6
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
- TP-1
- TP-2
- TP-3
- TP-4
- TP-5
- TP-6
- TP-7
- TP-8
- TP-9
- TP-10
- TP-11
- TP-12
- TP-13
- TP-14
- TP-15
- TP-16
- TP-17
- TP-18
- TP-19
- TP-20
assumed: []
unknown: []
questions: []
tests:
- id: TP-1
  title: Grid shows seven Monday-to-Sunday columns after Next 7 days and before Upcoming
    appointments
  covers:
  - S-1/AC1
  level: unit
- id: TP-2
  title: Rows are the distinct slot labels of the week in time order; a missing time
    and a day without availability are empty unavailable cells
  covers:
  - S-1/AC2
  - S-1/AC3
  - S-1/AC4
  level: unit
- id: TP-3
  title: Booked cell shows the patient's name, Free cell shows Free, Past cell shows
    Past, as returned by the server
  covers:
  - S-2/AC1
  - S-2/AC2
  - S-2/AC3
  level: unit
- id: TP-4
  title: Slots endpoint marks a slot starting exactly at the fixed clock time as PAST
  covers:
  - S-2/AC4
  level: integration
- id: TP-5
  title: Opens on the current week with no date in the address
  covers:
  - S-3/AC1
  level: unit
- id: TP-6
  title: A ?date= value across a year end selects its week and the Day schedule date
  covers:
  - S-3/AC2
  level: unit
- id: TP-7
  title: At 00:30 local on a Monday (still Sunday in UTC) the week starts that Monday
  covers:
  - S-3/AC3
  level: unit
- id: TP-8
  title: Next week, Previous week and This week move the week and the selected date
  covers:
  - S-4/AC1
  - S-4/AC2
  - S-4/AC3
  level: unit
- id: TP-9
  title: A past week whose slots the server marks PAST shows no Free cell
  covers:
  - S-4/AC4
  level: unit
- id: TP-10
  title: Free cell links to the booking page with doctor, date and start; each Booked
    cell links to its own appointment
  covers:
  - S-5/AC1
  - S-5/AC2
  level: unit
- id: TP-11
  title: Day header links to the doctor page with that date, moves the Day schedule
    and keeps the week
  covers:
  - S-5/AC3
  level: unit
- id: TP-12
  title: Inactive doctor gets no Week calendar and keeps the other sections and the
    Inactive warning
  covers:
  - S-6/AC1
  - S-6/AC4
  level: unit
- id: TP-13
  title: Active doctor with and without an upcoming appointment keeps every other
    section
  covers:
  - S-6/AC2
  - S-6/AC3
  level: unit
- id: TP-14
  title: Review the change's file list for any new table, migration or store
  covers:
  - S-7/AC1
  level: manual
- id: TP-15
  title: Confirm no new API endpoint was added, so the endpoint parity and test-name
    criteria do not apply
  covers:
  - S-7/AC2
  - S-7/AC3
  level: manual
- id: TP-16
  title: A passed slot holding a Completed appointment renders Booked with the name
  covers:
  - S-8/AC1
  level: unit
- id: TP-17
  title: Slots endpoint shows a slot whose only appointment is Cancelled as FREE in
    the future and PAST after the fixed clock
  covers:
  - S-8/AC2
  - S-8/AC3
  level: integration
- id: TP-18
  title: 'Negative: an invalid ?date= value is ignored and the calendar opens on the current week'
  covers:
  - S-3/AC1
  level: unit
- id: TP-19
  title: 'Negative: the week helpers reject a non-date (threat model T-6) and give Monday-to-Sunday weeks for real dates, including across a year end'
  covers:
  - S-3/AC2
  level: unit
- id: TP-20
  title: 'Negative: when the slots request fails, the Week calendar section and its week controls still show, with the error in place of the grid'
  covers:
  - S-1/AC1
  level: unit
resolves:
- id: F-1
  how: The negative checks are plan items TP-18, TP-19 and TP-20, each with a level and the criterion whose negative partition it covers.
---
# Test plan: HMS-47

## Scope
In scope: the new Week calendar component, its week helpers and its place on the doctor page (web unit tests with Vitest, jsdom and Testing Library, C1), plus the two slot-state rules that live on the server and decide what the calendar shows (API integration tests with Supertest against a throwaway PostgreSQL and a fixed clock, C2). Out of scope: a new API contract, because the design reuses the existing slots endpoint with no new or changed fields (C3); there is therefore no new endpoint or input field that needs a negative API test. The negative tests target the new component and helpers instead (C4, C5): TP-18 (invalid address date), TP-19 (helpers reject a non-date, as the threat model's T-6 control requires) and TP-20 (failed slots request).

## Tests
- TP-1 (unit): seven Monday-to-Sunday columns placed between Next 7 days and Upcoming appointments. Covers S-1/AC1.
- TP-2 (unit): distinct slot-label rows in time order and empty unavailable cells. Covers S-1/AC2, S-1/AC3, S-1/AC4.
- TP-3 (unit): Booked, Free and Past cells as the server returns them. Covers S-2/AC1, S-2/AC2, S-2/AC3.
- TP-4 (integration): a slot starting exactly at the fixed clock time comes back PAST from the slots endpoint. Covers S-2/AC4.
- TP-5 (unit): opens on the current week. Covers S-3/AC1.
- TP-6 (unit): a ?date= across a year end selects its week. Covers S-3/AC2.
- TP-7 (unit): the local-midnight Monday case. Covers S-3/AC3.
- TP-8 (unit): the three week controls and the selected date. Covers S-4/AC1, S-4/AC2, S-4/AC3.
- TP-9 (unit): a past week has no Free cell. Covers S-4/AC4.
- TP-10 (unit): Free and Booked cell links. Covers S-5/AC1, S-5/AC2.
- TP-11 (unit): day header link. Covers S-5/AC3.
- TP-12 (unit): Inactive doctor. Covers S-6/AC1, S-6/AC4.
- TP-13 (unit): Active doctor with and without an upcoming appointment. Covers S-6/AC2, S-6/AC3.
- TP-14 (manual): review the file list for a new table, migration or store; a file review is the only way to prove absence, so it is not automated. Covers S-7/AC1.
- TP-15 (manual): confirm no new endpoint exists; S-7 AC2 and AC3 only apply to a new endpoint, so a check of the route list is all that can be done. Covers S-7/AC2, S-7/AC3.
- TP-16 (unit): a passed Completed appointment renders Booked. Covers S-8/AC1.
- TP-17 (integration): Cancelled appointments leave the slot FREE in the future and PAST after the clock. Covers S-8/AC2, S-8/AC3.
- TP-18 (unit, negative): an invalid ?date= is ignored and the calendar opens on the current week. Covers S-3/AC1 (the no-valid-date partition).
- TP-19 (unit, negative): the week helpers reject a non-date and give correct weeks for real dates across a year end. Covers S-3/AC2 (the week arithmetic behind it).
- TP-20 (unit, negative): a failed slots request leaves the Week calendar section and controls in place with the error instead of the grid. Covers S-1/AC1 (the section is still shown).

## Resolved review findings
- F-1: The negative checks are plan items TP-18, TP-19 and TP-20, each with a level and the criterion whose negative partition it covers.

## Known
- TP-1 to TP-20: each covers criteria from the stories at the lowest level that proves them; unit for what the component renders, integration for the two server-side slot rules, manual only where a file or route review is the only proof.

## Assumed
None

## Unknown
None

## Open questions
None
