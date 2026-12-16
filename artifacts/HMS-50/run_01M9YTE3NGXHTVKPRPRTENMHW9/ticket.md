---
schema: ticket-snapshot.v1
run_id: run_01M9YTE3NGXHTVKPRPRTENMHW9
ticket: HMS-50
source: file
fetched_at: '2026-12-16T07:00:30Z'
title: Tag newly registered patients on the patient list
issue_type: Story
source_sha256: 9b546a5400c6033ce6e1230128aad3d3966aab58aec42843196a58ea8696efd2
---
# HMS-50 Tag newly registered patients on the patient list

As front-desk staff, I want to see on the patient list which patients registered recently, so
that I can spot first-time patients (to check their details and welcome them) without opening
each one.

The redesigned Dashboard tile "Active patients" already says "+N registered in the last 7 days"
(UX-1, `insights.newPatients7d`, counted over today and the 6 days before), but the patient list
(PRD PAT-2) gives no way to tell those patients apart. The list response already sends
`registeredAt` (a UTC ISO instant) for every patient, so nothing new is needed from the API.

Acceptance criteria:
1. On the patient list, a patient registered in the last 7 days shows a small "New" tag right after
   their name in the Name column. The name stays a link to the patient page; the tag is not part
   of the link.
2. "The last 7 days" is the same window as the Dashboard tile: the registration date, in the
   hospital time zone, is today or one of the 6 days before. Near midnight the hospital's day
   counts, not the browser's or the UTC day. For example, with today 16 Dec 2026 in Asia/Kolkata,
   a patient registered on 10 Dec shows the tag and one registered on 9 Dec does not.
3. Patients registered before that window show no tag. Active and Inactive patients are treated
   the same.
4. The tag uses the existing `badge` style with a colour different from the status badges, and
   has the accessible text "New patient" so a screen reader does not just read "New".
5. The tag shows on every page of the list and with any search or status filter, since it depends
   only on each patient's registration date.
6. Only `web/src/pages/PatientsPage.tsx` and `web/src/styles.css` change (plus the patient list
   test). No API or database change is made. The columns, sort order, search, filters, count and
   paging of the patient list are unchanged, and the existing patient list tests pass unchanged.
