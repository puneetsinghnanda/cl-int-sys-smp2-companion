---
schema: threat-model.v1
run_id: run_01M9WQMJ9R59455TG3J6NDMYYP
step: threat
attempt: 2
skill: threat-model@1.5.0
inputs:
- path: artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/design.md
  sha256: 02190f4d5f47984e6410c2f4edf3e42be1564ffada027752b5067c87c128b2c8
- path: context/architecture.md
  sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
- path: context/data-model.md
  sha256: 2386ae151d54a73cdbe4fd9e0b69f8e8539c2870f5e52c12e5ed0191cfa95e55
- path: context/generated/api-inventory.json
  sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
- id: C1
  text: The slots route of a doctor requires the permission `appointments:read`
  cites:
  - sample-system:api/src/routes/doctors.ts#L64
- id: C2
  text: 'The slots route rejects a date that is not a day: `isDay`'
  cites:
  - sample-system:api/src/routes/doctors.ts#L67
- id: C3
  text: The doctor page accepts a ?date= value only through `validDay`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L18
- id: C4
  text: Every API request passes `requirePermission`, and in the MVP the actor is
    `staff` and every permission is granted
  cites:
  - context/architecture.md#identity
- id: C5
  text: 'The day schedule shows only the patient''s name and the appointment code:
    `s.appointment.patient.fullName`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L172
- id: C6
  text: 'Medical history stays on the patient''s own page: `Medical history`'
  cites:
  - context/data-model.md#patients
- id: C7
  text: 'The Free link encodes the start time: `encodeURIComponent(s.start)`'
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L175
- id: C8
  text: The hook `useAsync` ignores results that arrive after a newer request
  cites:
  - sample-system:web/src/hooks/useAsync.ts#L9
- id: C9
  text: The Book appointment button is shown only when `d.status === 'ACTIVE'`
  cites:
  - sample-system:web/src/pages/DoctorDetailPage.tsx#L61
- id: C10
  text: Changes to an appointment are recorded in `appointment_event`
  cites:
  - context/data-model.md#appointments
- id: C11
  text: 'Seed and test data is invented: `Seed data is invented`'
  cites:
  - context/data-model.md#data-rules
- id: C12
  text: The existing doctor page tests use invented names such as `Test Doctor 001`
  cites:
  - sample-system:web/src/__tests__/DoctorDetailPage.test.tsx#L11
- id: C13
  text: 'The web client builds the slots call from the doctor id and the date: `/slots`'
  cites:
  - sample-system:web/src/api/client.ts#L68
resolves:
- id: F-1
  how: The accepted risks of open access, no rate limit and unlogged reads are now
    an open question to the tech lead, Q-01.
trace:
- REQ-2
- REQ-3
- REQ-9
- REQ-10
- REQ-11
- REQ-12
- REQ-14
- REQ-16
- REQ-17
- REQ-18
known:
- REQ-2
- REQ-3
- REQ-9
- REQ-10
- REQ-11
- REQ-12
- REQ-14
- REQ-16
- REQ-17
- REQ-18
assumed: []
unknown:
- id: U-1
  blocking: false
questions:
- id: Q-01
  blocking: false
  ask: tech lead
  text: 'Q-01: The Week calendar shows a week of patient names for any doctor to any
    request, adds seven slots requests per week view, and reads are not recorded.
    Do you accept these three residual risks for the MVP (open access, no rate limit
    in the inputs, unlogged reads)?'
  why: T-3, T-7, T-9 and T-10 rely on these being accepted; the inputs show no control
    that removes them, so a human must sign them off.
  evidence:
  - context/architecture.md#identity
  - context/data-model.md#appointments
  - sample-system:api/src/routes/doctors.ts#L64
  options:
  - Accept all three for the MVP (proposed default)
  - Accept open access and unlogged reads, but add a limit on week requests
  - 'Do not accept: require a control before release'
  default: Accept all three for the MVP
threats:
- id: T-1
  component: WeekCalendar
  stride: information_disclosure
  threat: The grid shows a whole week of patient names at once, so any extra field
    read from a slot could widen what is shown beyond the day schedule.
  mitigation: 'New control the implement step must build: a Booked cell shows only
    the patient''s name, as the day schedule does (C5), and never medical history
    (C6) or contact details.'
- id: T-2
  component: WeekCalendar
  stride: tampering
  threat: Header, Free-cell and Booked-cell links are built from dates and a start
    time; a malformed value could send staff to a wrong date or booking.
  mitigation: Dates come only from the week-date helpers and the start time is encoded
    as the Day schedule already does (C7); the implement step must reuse that link
    shape.
- id: T-3
  component: WeekCalendar
  stride: denial_of_service
  threat: Each week view makes one slots request per day, so rapid use of the week
    controls can pile up requests and show a stale week.
  mitigation: 'New control the implement step must build: load the week through one
    `useAsync` call keyed by doctor and week start, which keeps only the newest result
    (C8). The input files record no rate limit, so the extra server load of reads
    is a residual risk for the tech lead to accept in Q-01.'
- id: T-4
  component: DoctorDetailPage
  stride: spoofing
  threat: The ?date= address value is outside input and could carry text that is not
    a real day, steering the week and the Day schedule.
  mitigation: 'Existing control: the page uses a ?date= value only when `validDay`
    accepts it (C3); the calendar must take its date from the page state and add no
    second address reader.'
- id: T-5
  component: DoctorDetailPage
  stride: elevation_of_privilege
  threat: A Week calendar on an Inactive doctor would offer Free cells that lead to
    booking for a doctor who must not receive new bookings.
  mitigation: 'Existing pattern, new use: the page already offers booking only for
    an Active doctor (C9); the implement step must render the Week calendar only when
    the doctor is Active (REQ-12).'
- id: T-6
  component: week-date helpers
  stride: tampering
  threat: A malformed or out-of-range date passed to the helpers could produce an
    invalid date and so a wrong week or a broken link.
  mitigation: 'New control the implement step must build: the helpers accept only
    YYYY-MM-DD dates and always return YYYY-MM-DD, and callers pass dates from `validDay`
    or `todayIn` only.'
- id: T-7
  component: api client schedule method
  stride: information_disclosure
  threat: Seven calls per week return appointments with patient details for a doctor
    id taken from the address, so a wrong or guessed id would show another doctor's
    week.
  mitigation: 'Existing control: the slots route requires `appointments:read` (C1);
    in the MVP every permission is granted (C4), so access control stays the same
    as for the Day schedule today and changes only when sign-in is added; the open
    read access is a residual risk for the tech lead to accept in Q-01.'
- id: T-8
  component: DoctorService slot rule
  stride: tampering
  threat: Seven requests per week each carry a date, and an invalid date could reach
    the slot rule.
  mitigation: 'Existing control: the route rejects a date that `isDay` does not accept
    with a bad request (C2); the design adds no new input.'
- id: T-9
  component: DoctorService slot rule
  stride: elevation_of_privilege
  threat: The slot rule is reached through a route whose permission is granted to
    every request in the MVP, so any user can read any doctor's week.
  mitigation: 'Existing control: `requirePermission(''appointments:read'')` on the
    route (C1), replaced when sign-in is added (C4); the design does not widen it.'
- id: T-10
  component: DoctorService slot rule
  stride: repudiation
  threat: A reader of a week could later deny having seen patient names.
  mitigation: The calendar only reads and the system records changes to appointments,
    not reads (C10); the design adds no write, and leaving reads unlogged is a residual
    risk for the tech lead to accept in Q-01.
- id: T-11
  component: DoctorDetailPage tests
  stride: information_disclosure
  threat: New tests for the calendar could copy real patient or doctor details into
    fixtures.
  mitigation: 'Existing rule: seed and test data is invented (C11); tests reuse the
    invented fixture style of the current doctor page tests (C12).'
---
# Threat model: HMS-47

## Components
- WeekCalendar: handles patient names, slot times and links for one doctor's week.
- DoctorDetailPage: handles the selected date from the address and the doctor's status.
- week-date helpers: handle YYYY-MM-DD dates only.
- api client schedule method: sends the doctor id and a date, receives slots with appointments.
- DoctorService slot rule: existing server rule that returns slot states (not changed).
- DoctorDetailPage tests: test fixtures for the doctor page.

## Threats
- T-1 WeekCalendar, information_disclosure: more patient data shown than the day schedule shows. Mitigation: a Booked cell shows the patient's name only (new control).
- T-2 WeekCalendar, tampering: links built from malformed values. Mitigation: dates from the helpers and an encoded start time, as the Day schedule does.
- T-3 WeekCalendar, denial_of_service: many requests and a stale week. Mitigation: one keyed `useAsync` load that keeps the newest result (new control).
- T-4 DoctorDetailPage, spoofing: untrusted ?date= value. Mitigation: `validDay` (existing).
- T-5 DoctorDetailPage, elevation_of_privilege: booking offered for an Inactive doctor. Mitigation: render the calendar only for an Active doctor.
- T-6 week-date helpers, tampering: invalid dates give a wrong week. Mitigation: YYYY-MM-DD in and out, callers pass validated dates (new control).
- T-7 api client schedule method, information_disclosure: another doctor's week read by id. Mitigation: `appointments:read` on the route (existing; all permissions granted in the MVP).
- T-8 DoctorService slot rule, tampering: invalid date reaches the rule. Mitigation: the route's `isDay` check (existing).
- T-9 DoctorService slot rule, elevation_of_privilege: every request may read any week in the MVP. Mitigation: the existing permission, replaced with sign-in.
- T-10 DoctorService slot rule, repudiation: reads are not recorded. Mitigation: accepted, no write is added.
- T-11 DoctorDetailPage tests, information_disclosure: real data in fixtures. Mitigation: invented data only.

## Known
- REQ-2, REQ-3, REQ-9, REQ-10, REQ-11, REQ-12, REQ-14, REQ-16, REQ-17, REQ-18: the design components that serve these requirements each have at least one threat above.

## Assumed
None

## Resolved review findings
- F-1: The accepted risks of open access, no rate limit and unlogged reads are now an open question to the tech lead, Q-01.

## Unknown
- U-1 (non-blocking): whether the tech lead accepts the residual risks behind T-3, T-7, T-9 and T-10, raised by Q-01.

## Open questions
- Q-01 (non-blocking, ask the tech lead): do you accept open read access in the MVP, no rate limit on the seven requests per week view, and unlogged reads? Proposed default: accept all three for the MVP.
