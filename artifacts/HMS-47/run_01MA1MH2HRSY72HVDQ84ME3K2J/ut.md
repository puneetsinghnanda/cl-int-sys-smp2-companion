---
schema: ut-result.v1
run_id: run_01MA1MH2HRSY72HVDQ84ME3K2J
step: ut
attempt: 1
skill: unit-test@1.5.0
inputs:
  - {path: artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/impl.md, sha256: 07b6d83b9698f5e4bdbd38f0135fda08dfd7967c58b34ee19b65ec6f2b213089}
  - {path: artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/split.md, sha256: bd54d074ed883df402ae4e11d1692080ccfd1c073216c5fda58dadfe741e9d29}
  - {path: context/test-strategy.md, sha256: 5e2aaa484c80db824e24ead30ca1d3d6e0b6d7e9a5fb80e690e6a1b8463982b5}
  - {path: context/generated/test-layout.json, sha256: 325663739821a413251951aea918a7212b3f9ca4cbc85eab4add31f1d509b095}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: b723cdb8637d110616f32107e206860d3ee52da0
    head_sha: 206c026793850417fd6280d610a74273ef4e192e
    diff_sha256: 02e1ed54502be5527a2c1249a6cf1700a443a77ef1d66a012c2ac0f7fd59230c
    files: [web/src/__tests__/DoctorDetailPage.test.tsx]
claims:
  - {id: C1, text: "Web tests use Vitest with jsdom and `Testing Library`", cites: ["context/test-strategy.md#layers"]}
  - {id: C2, text: "The change added the component `WeekCalendar` and changed the doctor page", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/impl.md#claim:C1"]}
  - {id: C3, text: "The change renders the calendar on the `DoctorDetailPage` for Active doctors", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/impl.md#claim:C2"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-15, REQ-18]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-8]
assumed: []
unknown: [{id: U-1, blocking: false}, {id: U-2, blocking: false}]
questions: []
---
# Unit tests: HMS-47

## Summary
The web tests for the Week calendar sit in `web/src/__tests__/DoctorDetailPage.test.tsx`, next to the existing doctor page tests, and use Vitest with Testing Library and a stubbed slots endpoint (one answer per day). The implement step added the main tests; this step added four more for the cases still uncovered: a past week with no Free cell, two Booked cells in one row opening their own appointments, a passed slot with a Completed appointment staying Booked, and an Active doctor with an upcoming appointment keeping every other section. Local type-check and lint pass. tsl records the test counts and coverage in checks.json when it runs the verifier (H3); they are not stated here.

## Tests
All tests are in web/src/__tests__/DoctorDetailPage.test.tsx.
- HMS-47 REQ-1/REQ-18/REQ-5: seven Monday-to-Sunday columns, rows are the distinct slot times, and Friday 09:30 and every Tuesday cell are empty unavailable cells. Covers S-1 AC1, S-1 AC2, S-1 AC3, S-1 AC4.
- HMS-47 REQ-13/REQ-15: the other sections are still shown and the calendar sits between Next 7 days and Upcoming appointments. Covers S-1 AC1 (placement).
- HMS-47 REQ-3/REQ-4/REQ-9/REQ-10: a Booked cell shows the patient's name and links to the appointment, a Free cell links to booking with doctor, date and start time, a Past cell is plain text. Covers S-2 AC1, S-2 AC2, S-2 AC3, S-5 AC1, S-8 AC2 (an empty slot shows Free), S-8 AC3 (an empty passed slot shows Past).
- HMS-47 REQ-2: opens on the current week. Covers S-3 AC1.
- HMS-47 REQ-2: ?date= selects the week that contains it, across a year end. Covers S-3 AC2.
- HMS-47 REQ-2 edge: 00:30 local on a Monday is still Sunday in UTC, and the week is the one starting that Monday. Covers S-3 AC3.
- HMS-47 REQ-6/REQ-7: Next week, Previous week and This week move the week and the selected date. Covers S-4 AC1, S-4 AC2, S-4 AC3.
- HMS-47 REQ-8 (new): a past week shows no Free cell, only Past cells. Covers S-4 AC4.
- HMS-47 REQ-10 (new): each Booked cell opens its own appointment, not another one in the same row. Covers S-5 AC2.
- HMS-47 REQ-11: a day header links to the day schedule for that date, moves the selected date, and keeps the week. Covers S-5 AC3.
- HMS-47 REQ-12: an Inactive doctor shows no Week calendar. Covers S-6 AC1.
- HMS-47 REQ-13 (new): an Active doctor with an upcoming appointment keeps every other section. Covers S-6 AC2.
- HMS-47 REQ-13/REQ-15: with no upcoming appointment, the other sections are shown. Covers S-6 AC3.
- HMS-47 REQ-4 (new): a passed slot that holds a Completed appointment still shows Booked with the name, not Past. Covers S-8 AC1.
- HMS-47 REQ-1 helpers: weeks run Monday to Sunday and dates are calendar dates; an invalid date throws. Covers the week arithmetic behind S-3 and S-4.

Not unit-tested in this step: S-2 AC4, S-7 AC1, S-7 AC2 and S-7 AC3 (see Unknown).

## Known
- S-1, S-2, S-3, S-4, S-5, S-6 and S-8: each criterion listed above has a test, except S-2 AC4, which is under Unknown.

## Assumed
None

## Unknown
- U-1 (non-blocking): S-2 AC4, a slot starting exactly at the current time shows Past, is decided by the existing server rule, not by the calendar, and the web tests only see the state the server returns. A test needs the api tests with a fixed clock and a database, which this step does not touch.
- U-2 (non-blocking): S-7 AC1, S-7 AC2 and S-7 AC3, and their requirements REQ-14, REQ-16 and REQ-17, describe a new API endpoint and a reviewed file list; the change added no endpoint (A-06), so there is nothing to unit-test for them.

## Open questions
None
