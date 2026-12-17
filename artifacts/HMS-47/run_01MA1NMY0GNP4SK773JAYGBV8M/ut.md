---
schema: ut-result.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: ut
attempt: 2
skill: unit-test@1.5.0
inputs:
  - {path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/impl.md, sha256: c858104895a3da9e3a080d76b3deb68e4d67e1dba0ebb11b151d76789ece8415}
  - {path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/split.md, sha256: a39ec5d9c6b9f9777e5a278a7b07830611c45aa2090ec64087875b9d3df43955}
  - {path: context/test-strategy.md, sha256: 5e2aaa484c80db824e24ead30ca1d3d6e0b6d7e9a5fb80e690e6a1b8463982b5}
  - {path: context/generated/test-layout.json, sha256: 325663739821a413251951aea918a7212b3f9ca4cbc85eab4add31f1d509b095}
pack_sha: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
code:
  - repo: sample-system
    base_sha: 34c825962977dd210e0bdc1c23220e3bd625de03
    head_sha: 7dde2ea8dffaf98c0638b10979ee81fea5c6660d
    diff_sha256: ef56498888ee870fff31feb7e8e7814064841881153f447648a9d7b412494e41
    files: [web/src/__tests__/DoctorDetailPage.test.tsx]
claims:
  - {id: C1, text: "Web tests use Vitest with jsdom and `Testing Library`", cites: ["context/test-strategy.md#layers"]}
  - {id: C2, text: "The change added the component `WeekCalendar` and changed the doctor page", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/impl.md#claim:C1"]}
  - {id: C3, text: "The change renders the calendar on the `DoctorDetailPage` for Active doctors", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/impl.md#claim:C2"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-15, REQ-18, REQ-19]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-8]
assumed: []
unknown: [{id: U-1, blocking: false}, {id: U-2, blocking: false}]
questions: []
resolves:
  - {id: F-1, how: "S-8 AC2 and S-8 AC3 are no longer claimed as covered and are listed under Unknown with the server-side reason."}
  - {id: F-2, how: "The state-display tests are now described as checking how the calendar renders the server's state, and the Past fixture is dated before the test clock."}
  - {id: F-3, how: "Added a test where the slots request fails and the Week calendar shows the error instead of a grid."}
---
# Unit tests: HMS-47

## Summary
The web tests for the Week calendar sit in `web/src/__tests__/DoctorDetailPage.test.tsx`, next to the existing doctor page tests, and use Vitest with Testing Library and a stubbed slots endpoint (one answer per day). The implement step added the main tests; this step added five more for the cases still uncovered: a past week with no Free cell, two Booked cells in one row opening their own appointments, a passed slot with a Completed appointment staying Booked, an Active doctor with an upcoming appointment keeping every other section, and an Inactive doctor keeping every other section and its warning. Local type-check and lint pass. tsl records the test counts and coverage in checks.json when it runs the verifier (H3); they are not stated here.

## Tests
All tests are in web/src/__tests__/DoctorDetailPage.test.tsx.
- HMS-47 REQ-1/REQ-18/REQ-5: seven Monday-to-Sunday columns, rows are the distinct slot times, and Friday 09:30 and every Tuesday cell are empty unavailable cells. Covers S-1 AC1, S-1 AC2, S-1 AC3, S-1 AC4.
- HMS-47 REQ-13/REQ-15: the other sections are still shown and the calendar sits between Next 7 days and Upcoming appointments. Covers S-1 AC1 (placement), S-6 AC3.
- HMS-47 REQ-3/REQ-4/REQ-9/REQ-10: with the clock on Tuesday, a passed Monday slot the server marks PAST renders as Past text, a Booked cell shows the patient's name and links to the appointment, and a Free cell links to booking with doctor, date and start time. This checks how the calendar renders the server's state; the state itself is the existing server rule. Covers S-2 AC1, S-2 AC2, S-2 AC3 (rendering), S-5 AC1.
- HMS-47 REQ-1 error (new): a failed slots request shows the error in the Week calendar instead of a grid (error path of WeekCalendar).
- HMS-47 REQ-2: opens on the current week. Covers S-3 AC1.
- HMS-47 REQ-2: ?date= selects the week that contains it, across a year end. Covers S-3 AC2.
- HMS-47 REQ-2 edge: 00:30 local on a Monday is still Sunday in UTC, and the week is the one starting that Monday. Covers S-3 AC3.
- HMS-47 REQ-6/REQ-7/REQ-19: Next week, Previous week and This week move the week and the selected date, including to a past week. Covers S-4 AC1, S-4 AC2, S-4 AC3.
- HMS-47 REQ-8 (new): a past week whose slots the server marks PAST shows no Free cell, only Past cells. Covers S-4 AC4 (rendering).
- HMS-47 REQ-10 (new): each Booked cell opens its own appointment, not another one in the same row. Covers S-5 AC2.
- HMS-47 REQ-11: a day header links to the day schedule for that date, moves the selected date, and keeps the week. Covers S-5 AC3.
- HMS-47 REQ-12: an Inactive doctor shows no Week calendar. Covers S-6 AC1.
- HMS-47 REQ-13 (new): an Active doctor with an upcoming appointment keeps every other section. Covers S-6 AC2.
- HMS-47 REQ-13 (new): an Inactive doctor keeps the other sections and the Inactive warning. Covers S-6 AC4.
- HMS-47 REQ-4 (new): a passed slot that the server returns as BOOKED with a Completed appointment shows Booked with the name, not Past (the calendar keys on the appointment, not on the clock). Covers S-8 AC1 (rendering).
- HMS-47 REQ-1 helpers: weeks run Monday to Sunday on calendar dates, and a non-date is rejected with a RangeError (error path). Covers the week arithmetic behind S-3 and S-4.

Not unit-tested in this step: S-2 AC4, S-8 AC2, S-8 AC3, S-7 AC1, S-7 AC2 and S-7 AC3 (see Unknown).

## Resolved review findings
- F-1: S-8 AC2 and S-8 AC3 are no longer claimed as covered and are listed under Unknown with the server-side reason.
- F-2: The state-display tests are now described as checking how the calendar renders the server's state, and the Past fixture is dated before the test clock.
- F-3: Added a test where the slots request fails and the Week calendar shows the error instead of a grid.

## Known
- S-1, S-2, S-3, S-4, S-5, S-6 and S-8: each criterion listed above has a test, except S-2 AC4, S-8 AC2 and S-8 AC3, which are under Unknown.

## Assumed
None

## Unknown
- U-1 (non-blocking): S-2 AC4 (a slot starting exactly at the current time shows Past), S-8 AC2 and S-8 AC3 (a slot whose only appointment is Cancelled shows Free or Past) are decided by the existing server rule, which ignores Cancelled appointments and compares the slot start with the clock; the calendar only renders the state it is given, and the web tests stub that state. A test needs the api tests with a fixed clock and a database, which this step does not touch.
- U-2 (non-blocking): S-7 AC1, S-7 AC2 and S-7 AC3, and their requirements REQ-14, REQ-16 and REQ-17, describe a new API endpoint and a reviewed file list; the change added no endpoint (A-05), so there is nothing to unit-test for them.

## Open questions
None
