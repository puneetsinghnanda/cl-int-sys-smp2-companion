---
schema: ticket-snapshot.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
ticket: HMS-41
source: file
fetched_at: '2026-11-30T11:19:20Z'
title: Show the patient's registration date on the patient page
issue_type: Story
source_sha256: fab21f09d4a6679bffd4894c7ef519e0016dc71eb665904d611a87bbe46caa94
---
# HMS-41 Show the patient's registration date on the patient page

As front-desk staff, I want to see when a patient was registered on the patient's own page, so that
I can tell a new patient from a returning one without searching old appointments.

The patient API already sends `registeredAt` (a UTC ISO instant, the time the patient record was
created) for every patient, but no page shows it today.

Acceptance criteria:
1. The details list on the patient page (PAT-3) has a new row "Registered on" after the Date of
   birth row.
2. The row shows the registration date and time in the hospital time zone, in the same format the
   app already uses for appointment times (for example `01 Oct 2026, 10:00` for
   `2026-10-01T04:30:00Z` in Asia/Kolkata).
3. Near midnight, the date is the hospital's day, not the browser's day or the UTC day.
4. The API, the patient list, the patient form and the rest of the patient page are unchanged.
5. The change adds no medical history and no contact details to any other page.
