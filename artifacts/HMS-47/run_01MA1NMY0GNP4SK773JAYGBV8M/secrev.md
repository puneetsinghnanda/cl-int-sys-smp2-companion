---
schema: secure-review.v1
run_id: run_01MA1NMY0GNP4SK773JAYGBV8M
step: secrev
attempt: 2
skill: secure-code-review@1.4.0
inputs:
- path: artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/impl.md
  sha256: c858104895a3da9e3a080d76b3deb68e4d67e1dba0ebb11b151d76789ece8415
- path: context/conventions.md
  sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8
- path: context/architecture.md
  sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
- id: C1
  text: The Free cell link encodes the start instant with `encodeURIComponent(slot.start)`
  cites:
  - sample-system:web/src/components/WeekCalendar.tsx#L72
- id: C2
  text: 'A Booked cell shows only the patient''s name: `slot.appointment.patient.fullName`'
  cites:
  - sample-system:web/src/components/WeekCalendar.tsx#L70
- id: C3
  text: The week is loaded through one `useAsync` call keyed by doctor and week start
  cites:
  - sample-system:web/src/components/WeekCalendar.tsx#L23
- id: C4
  text: The week helpers reject a value that is not a real date with a `RangeError`
  cites:
  - sample-system:web/src/lib/week.ts#L10
- id: C5
  text: The change adds no API route and reuses `/api/doctors/:id/slots`
  cites:
  - artifacts/HMS-47/run_01MA1NMY0GNP4SK773JAYGBV8M/impl.md#claim:C5
- id: C6
  text: Logs carry method, route and error message only, `never request bodies`
  cites:
  - context/conventions.md#logging-and-data
- id: C7
  text: A failed slots load is shown through the page's existing `ErrorBanner`
  cites:
  - sample-system:web/src/components/WeekCalendar.tsx#L43
trace:
- REQ-3
- REQ-9
- REQ-10
- REQ-11
- REQ-12
- REQ-14
- REQ-17
known:
- REQ-3
- REQ-9
- REQ-10
- REQ-11
- REQ-12
- REQ-14
- REQ-17
assumed: []
unknown:
- id: U-1
  blocking: false
questions: []
resolves:
- id: F-1
  how: The open read access, read load and unlogged reads now stay under Unknown as
    U-1, pending the tech lead's answer to the run's open question Q-01.
scans:
- kind: sast
  report_sha256: a0a3350a1e22049c34d17588b1aae2c95817dddfe699432d00de45fdd7f6c731
- kind: secrets
  report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings:
- id: SF-1
  severity: minor
  text: Seven slots reads per week view with no client-side limit; add a debounce
    on the week controls if the read load is not accepted.
  cites:
  - sample-system:web/src/components/WeekCalendar.tsx#L24
- id: SF-2
  severity: minor
  text: Week helpers throw in render for a non-date; keep callers on validated dates
    or catch and show the error banner.
  cites:
  - sample-system:web/src/lib/week.ts#L10
---
# Secure code review: HMS-47

## Summary
Overall risk is low. The change is web-only: it adds no API route, no store and no logging (C5, C6), and reads data through the existing slots endpoint under its existing permission. Output is rendered through React and link values are built from validated dates and an encoded start instant (C1); a Booked cell shows only the patient's name (C2), so no medical history or contact detail reaches the grid. The SAST and secrets scans from the implement step are attached unchanged. The two findings are minor: the seven parallel reads per week (SF-1), and a helper that throws in render if a future caller passes an invalid date (SF-2).

## Findings
- SF-1 (minor): seven slots requests per week view with no client-side limit; read load only, stale results already ignored (C3). Cite web/src/components/WeekCalendar.tsx line 24.
- SF-2 (minor): `weekStart`/`weekDays` throw a RangeError for a non-date (C4); safe for today's callers, a robustness risk for a future one. Cite web/src/lib/week.ts line 10.

Checked with no new finding: input validation (dates only from validated sources and the helpers), authorisation (no new route; the existing permission on the slots route is granted to every request in the MVP, which stays an accepted-or-not residual risk under U-1), output encoding (React text nodes, `encodeURIComponent` on the start instant), error leakage (errors shown through the existing banner, C7, as on the rest of the page), logging (none added), dependencies (none added).

## Known
- REQ-3, REQ-9, REQ-10, REQ-11, REQ-12, REQ-14, REQ-17: the code serving these was read at head and reviewed above.

## Resolved review findings
- F-1: The open read access, read load and unlogged reads now stay under Unknown as U-1, pending the tech lead's answer to the run's open question Q-01.

## Assumed
None

## Unknown
- U-1 (non-blocking): whether the tech lead accepts, for the MVP, that any request can read any doctor's week of patient names, that each week view adds seven reads with no limit (SF-1), and that reads are not logged. This review does not re-ask it; it waits on runs/run_01MA1NMY0GNP4SK773JAYGBV8M/open-questions.md#q-01.

## Open questions
None new. The run's open question on these residual risks is runs/run_01MA1NMY0GNP4SK773JAYGBV8M/open-questions.md#q-01 (non-blocking, tech lead).
