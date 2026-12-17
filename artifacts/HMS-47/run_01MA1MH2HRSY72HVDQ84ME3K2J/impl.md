---
schema: change.v1
run_id: run_01MA1MH2HRSY72HVDQ84ME3K2J
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - {path: artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/design.md, sha256: 552f5cbf5ea13d6805638b3d29957c82b1e6aadb2ea10dc7c3cf1b629d0821f8}
  - {path: artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/split.md, sha256: bd54d074ed883df402ae4e11d1692080ccfd1c073216c5fda58dadfe741e9d29}
  - {path: context/conventions.md, sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8}
  - {path: context/generated/module-map.json, sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: 032acadf92615bdfa995288be37bd8d21414babd
    head_sha: d584469013bd30641c1d801647e42b8266787751
    diff_sha256: c1f342bf56e601db6946b5864aa9a00bd9ce22be356d06385070fe63352709dc
    files: [docs/tickets/HMS-47.md, web/src/__tests__/DoctorDetailPage.test.tsx, web/src/components/WeekCalendar.tsx, web/src/lib/week.ts, web/src/pages/DoctorDetailPage.tsx]
claims:
  - {id: C1, text: "The design adds the component `WeekCalendar` in the web module", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/design.md#item:CO-1"]}
  - {id: C2, text: "The design changes the page component `DoctorDetailPage` to render the calendar for Active doctors", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/design.md#item:CO-2"]}
  - {id: C3, text: "The design adds the `week-date helpers` as a new component of the web module", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/design.md#item:CO-3"]}
  - {id: C4, text: "The design adds new tests to the `DoctorDetailPage tests`, named with the requirement ID", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/design.md#item:CO-6"]}
  - {id: C5, text: "The calendar reuses the existing slots endpoint and adds no API change: `/api/doctors/:id/slots`", cites: ["artifacts/HMS-47/run_01MA1MH2HRSY72HVDQ84ME3K2J/design.md#item:EP-1"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-7, S-8]
assumed: []
unknown: []
questions: []
summary: "Adds the Week calendar to the doctor page in the web module only: a new WeekCalendar component, new week-date helpers, the page change that renders it for Active doctors, and HMS-47 tests; no API change."
---
# Change: HMS-47

## Summary
The Week calendar is built in the web module only, as the design says. A new `WeekCalendar` component (CO-1) shows seven Monday-to-Sunday columns and one row per distinct slot time, reading one day of slots per day from the existing slots endpoint (EP-1, A-06). New week-date helpers (CO-3) do the week arithmetic on YYYY-MM-DD dates. `DoctorDetailPage` (CO-2) renders the calendar in its own card section between Next 7 days and Upcoming appointments, only for Active doctors, and the page's selected date drives the week. The run branch holds a newer doctor page than the context pack (card sections, a date picker component), so the calendar follows the page's current markup. Tests named HMS-47 with a requirement ID were added to the doctor page tests (CO-6). The local type-check and lint pass; the tests are run by the verifier.

## Changes
- web/src/components/WeekCalendar.tsx: new, CO-1. Grid, week controls, cell and header links; rows keyed by the slot label; the page date is changed through `onDateChange`.
- web/src/lib/week.ts: new, CO-3. `addDays`, `weekStart` and `weekDays` on YYYY-MM-DD dates; an invalid date throws a RangeError.
- web/src/pages/DoctorDetailPage.tsx: changed, CO-2. Imports the component and renders it in a new card section for Active doctors.
- web/src/__tests__/DoctorDetailPage.test.tsx: changed, CO-6. New tests: HMS-47 REQ-1/REQ-18/REQ-5 (grid, rows, unavailable cells), HMS-47 REQ-2 (current week, a year-end week, 00:30 local on a Monday), HMS-47 REQ-3/REQ-4/REQ-9/REQ-10 (cells and links), HMS-47 REQ-6/REQ-7 (week controls and selected date), HMS-47 REQ-11 (day header), HMS-47 REQ-12 (Inactive doctor), HMS-47 REQ-13/REQ-15 (other sections and placement) and HMS-47 REQ-1 helpers.
- docs/tickets/HMS-47.md: the ticket file already on the run branch; not edited by this step.

## Known
- S-1 to S-8: each story has code or a test in the files above; EP-1 is unchanged, so S-7's endpoint criteria are met by reuse.

## Assumed
None

## Unknown
None

## Open questions
None
