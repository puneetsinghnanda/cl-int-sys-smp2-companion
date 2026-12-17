---
schema: change.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - {path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md, sha256: 809c3caa93a80e5465cc2c86b65e1e87daf6e40f4af9bf922f9b62bc8486ab59}
  - {path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/split.md, sha256: a39ec5d9c6b9f9777e5a278a7b07830611c45aa2090ec64087875b9d3df43955}
  - {path: context/conventions.md, sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8}
  - {path: context/generated/module-map.json, sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d}
pack_sha: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
code:
  - repo: sample-system
    base_sha: 032acadf92615bdfa995288be37bd8d21414babd
    head_sha: 3cc69b19b514cea2d55144e52127ee2888e478b9
    diff_sha256: ad0bc742598a0c921a4a017a870647f7039a7b78c03b093023ebca45828676a2
    files: [docs/tickets/HMS-47.md, web/src/__tests__/DoctorDetailPage.test.tsx, web/src/components/WeekCalendar.tsx, web/src/lib/week.ts, web/src/pages/DoctorDetailPage.tsx]
claims:
  - {id: C1, text: "The design adds the component `WeekCalendar` in the web module", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:CO-1"]}
  - {id: C2, text: "The design changes the page component `DoctorDetailPage` to render the calendar for Active doctors", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:CO-2"]}
  - {id: C3, text: "The design adds the `week-date helpers` as a new component of the web module", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:CO-3"]}
  - {id: C4, text: "The design adds new tests to the `DoctorDetailPage tests`, named with the requirement ID", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:CO-6"]}
  - {id: C5, text: "The calendar reuses the existing slots endpoint and adds no API change: `/api/doctors/:id/slots`", cites: ["artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/design.md#item:EP-1"]}
  - {id: C6, text: "The week arithmetic reuses the existing helper `addDaysTo`", cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:addDaysTo"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-7, S-8]
assumed: []
unknown: []
questions: []
summary: "Adds the Week calendar to the doctor page in the web module only: a new WeekCalendar component, new week helpers built on addDaysTo, the page change that renders it for Active doctors, and HMS-47 tests; no API change."
---
# Change: HMS-47

## Summary
The Week calendar is built in the web module only, as the design says. A new `WeekCalendar` component (CO-1) shows seven Monday-to-Sunday columns and one row per distinct slot time, reading one day of slots per day from the existing slots endpoint (EP-1, A-05). New week helpers (CO-3) give the week of a date and reject any input that is not a real YYYY-MM-DD date (threat T-6); the day arithmetic reuses the existing `addDaysTo`. `DoctorDetailPage` (CO-2) renders the calendar in its own card section between Next 7 days and Upcoming appointments, only for Active doctors, and the page's selected date drives the week. Tests named HMS-47 with a requirement ID were added to the doctor page tests (CO-6). The local type-check and lint pass; the tests are run by the verifier.

## Changes
- web/src/components/WeekCalendar.tsx: new, CO-1. Grid, week controls, cell and header links; rows keyed by the slot label; the page date is changed through `onDateChange`; a Booked cell shows only the patient's name.
- web/src/lib/week.ts: new, CO-3. `weekStart` and `weekDays` on YYYY-MM-DD dates, built on `addDaysTo`; an input that is not a real date throws a RangeError.
- web/src/pages/DoctorDetailPage.tsx: changed, CO-2. Imports the component and renders it in a new card section for Active doctors.
- web/src/__tests__/DoctorDetailPage.test.tsx: changed, CO-6. New tests: HMS-47 REQ-1/REQ-18/REQ-5 (grid, rows, unavailable cells), HMS-47 REQ-2 (current week, a year-end week, 00:30 local on a Monday), HMS-47 REQ-3/REQ-4/REQ-9/REQ-10 (cells and links), HMS-47 REQ-6/REQ-7/REQ-19 (week controls, selected date, past week), HMS-47 REQ-11 (day header), HMS-47 REQ-12 (Inactive doctor), HMS-47 REQ-13/REQ-15 (other sections and placement) and HMS-47 REQ-1 helpers.
- docs/tickets/HMS-47.md: the ticket file already on the run branch; not edited by this step.

## Known
- S-1 to S-8: each story has code or a test in the files above; EP-1 is unchanged, so S-7's endpoint criteria are met by reuse.

## Assumed
None

## Unknown
None

## Open questions
None
