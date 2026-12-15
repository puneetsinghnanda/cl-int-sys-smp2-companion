---
schema: change.v1
run_id: run_01M9WQMJ9R59455TG3J6NDMYYP
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - {path: artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md, sha256: 02190f4d5f47984e6410c2f4edf3e42be1564ffada027752b5067c87c128b2c8}
  - {path: artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/split.md, sha256: 9c2b77dcf77a68647859201bc68f7044b0a3d08a1c4e9d5cd746921f39294ede}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: e50750fd77ac3ab2a1417d301e804efe7ba5a598
    head_sha: eef4ff4b0252ca20475d13a14c91bdf8c6b10fea
    diff_sha256: c5d6ce79ef84e2c1b88f894dc38691ea4ccc3e6a5baeab5f99ab32c156eb9832
    files: [docs/tickets/HMS-47.md, web/src/__tests__/DoctorDetailPage.test.tsx, web/src/components/WeekCalendar.tsx, web/src/lib/week.ts, web/src/pages/DoctorDetailPage.tsx]
claims:
  - {id: C1, text: "The design adds the component `WeekCalendar` in the web module", cites: ["artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md#item:CO-1"]}
  - {id: C2, text: "The design changes the page component `DoctorDetailPage` to render the calendar for Active doctors", cites: ["artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md#item:CO-2"]}
  - {id: C3, text: "The design adds the `week-date helpers` as a new component of the web module", cites: ["artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md#item:CO-3"]}
  - {id: C4, text: "The design adds new tests to the `DoctorDetailPage tests`, named with the requirement ID", cites: ["artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md#item:CO-6"]}
  - {id: C5, text: "The calendar reuses the existing slots endpoint and adds no API change: `/api/doctors/:id/slots`", cites: ["artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md#item:EP-1"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-7, S-8]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions:
  - {id: Q-02, blocking: false, ask: tech lead, text: "Q-02: The local type-check and lint did not run on this machine (npm ci failed on a cache file that already exists), so the new code and tests were not run before the verifier. Is it enough to rely on the verifier (H3) for them? The error was: npm ci failed on a cache file that already exists, with the advice to remove it or run npm with force.", why: "Nothing in the change was compiled or tested locally; the verifier is the first run.", evidence: ["context/conventions.md#code-layout"], options: ["Rely on the verifier (proposed default)", "Fix the npm cache and re-run the local checks first"], default: "Rely on the verifier"}
summary: "Adds the Week calendar to the doctor page in the web module only: a new WeekCalendar component, new week-date helpers, the page change that renders it for Active doctors, and HMS-47 tests; no API change."
---
# Change: HMS-47

## Summary
The Week calendar is built in the web module only, as the design says. A new `WeekCalendar` component (CO-1) shows seven Monday-to-Sunday columns and one row per distinct slot time, reading one day of slots per day from the existing slots endpoint (EP-1, A-06). New week-date helpers (CO-3) do the week arithmetic on YYYY-MM-DD dates. `DoctorDetailPage` (CO-2) renders the calendar in its own card section between Next 7 days and Upcoming appointments, only for Active doctors, and the page's selected date drives the week. The run branch holds a newer doctor page than the context pack (card sections, a date picker component), so the calendar follows the page's current markup. Tests named HMS-47 with a requirement ID were added to the doctor page tests (CO-6). The local type-check and lint did not run (see Unknown).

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
- U-1 (non-blocking): the local type-check and lint did not run here, so none of the new code or tests has been compiled or executed yet; the verifier is the first run (Q-02).

## Open questions
- Q-02 (non-blocking, ask the tech lead): is it enough to rely on the verifier for the new code and tests, given that the local checks could not run? Proposed default: rely on the verifier.
