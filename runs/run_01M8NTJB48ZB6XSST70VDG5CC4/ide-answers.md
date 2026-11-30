# IDE answers: run_01M8NTJB48ZB6XSST70VDG5CC4

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-11-30T08:54:51Z
- answered_at: 2026-11-30T08:59:37Z
- answered_by: eng-a037
- tool_use_id: toolu_01Hr4DdNYkcLHkd3rVdetKfF
- question: Q-01: When the doctor's specialization or department is itself Inactive, should the appointment page add a marker? The doctor page appends " (Inactive)" (DoctorDetailPage.tsx L72, L74); the doctors list shows the plain name (DoctorsPage.tsx L82-L83).
- options: Append (Inactive) (proposed default) | Plain name only
- answer: Append (Inactive) (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-11-30T08:54:51Z
- answered_at: 2026-11-30T08:59:37Z
- answered_by: eng-a037
- tool_use_id: toolu_01Hr4DdNYkcLHkd3rVdetKfF
- question: Q-02: When the appointment's doctor is Inactive, should the appointment page mark the doctor as Inactive next to the name? Today the page shows only the linked name (AppointmentDetailPage.tsx L59); the ticket only says the details still show (AC 3).
- options: No marker (proposed default) | Show Inactive badge
- answer: No marker (proposed default)

## A-03
- step: design
- attempt: 1
- asked_at: 2026-11-30T09:06:52Z
- answered_at: 2026-11-30T09:08:55Z
- answered_by: eng-a037
- tool_use_id: toolu_01MSAbwaDdVM42W3LuRs991r
- question: Q-01: GET /api/appointments/:id must now return the doctor's specialization, department and fee. Where should these fields go in the AppointmentDetail response?
- options: Widen detail's doctor (proposed default) | New doctorProfile field
- answer: Widen detail's doctor (proposed default)
