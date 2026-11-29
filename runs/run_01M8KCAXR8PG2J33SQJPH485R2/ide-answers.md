# IDE answers: run_01M8KCAXR8PG2J33SQJPH485R2

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:07:58Z
- answered_at: 2026-11-29T10:11:20Z
- answered_by: eng-dffd
- tool_use_id: toolu_01W6R5BmRx83CtpuK3RqrdKu
- question: Q-01: The ticket says "within one day" but doesn't say what that is measured from or how. When does a past Scheduled appointment become Stale?
- options: 24h after start (proposed default) | 24h after end | End of next local day
- answer: 24h after start (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:07:58Z
- answered_at: 2026-11-29T10:11:20Z
- answered_by: eng-dffd
- tool_use_id: toolu_01W6R5BmRx83CtpuK3RqrdKu
- question: Q-02: The system has no background jobs yet. How should appointments be marked Stale?
- options: Scheduled job (proposed default) | On read
- answer: Scheduled job (proposed default)

## A-03
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:07:58Z
- answered_at: 2026-11-29T10:11:20Z
- answered_by: eng-dffd
- tool_use_id: toolu_01W6R5BmRx83CtpuK3RqrdKu
- question: Q-03: Can a Stale appointment still be changed (marked Completed / No-show, rescheduled, cancelled)?
- options: No, Stale is closed (proposed default) | Yes, can still be closed | Yes, any action
- answer: Yes, any action

## A-04
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:07:58Z
- answered_at: 2026-11-29T10:11:20Z
- answered_by: eng-dffd
- tool_use_id: toolu_01W6R5BmRx83CtpuK3RqrdKu
- question: Q-04: Should marking an appointment Stale be recorded in its history, and with which actor?
- options: Event, actor staff (proposed default) | Event, actor system | No event
- answer: Event, actor system

## A-05
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:11:26Z
- answered_at: 2026-11-29T10:11:45Z
- answered_by: eng-dffd
- tool_use_id: toolu_01SiRx6BnDrhUv4xA5Lykfcd
- question: REQ-5: I assumed a past Scheduled appointment that is marked No-show or Cancelled within the 24 hours is also not marked Stale, because the ticket only makes Scheduled appointments Stale. Is that right?
- options: Yes, confirm | No, Cancelled can go Stale
- answer: Yes, confirm

## A-06
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:11:26Z
- answered_at: 2026-11-29T10:11:45Z
- answered_by: eng-dffd
- tool_use_id: toolu_01SiRx6BnDrhUv4xA5Lykfcd
- question: REQ-4: I assumed a rescheduled appointment is judged against its new start time: it becomes Stale only if it is still Scheduled 24 hours after the new start. Is that right?
- options: Yes, confirm | No, original start
- answer: Yes, confirm

## A-07
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:12:06Z
- answered_at: 2026-11-29T10:12:42Z
- answered_by: eng-dffd
- tool_use_id: toolu_01GRNFLv3VX2zuG7o2chkejb
- question: Q-05: "Stale" is not in the glossary. Should it be added with this definition: "A Scheduled appointment still not closed or rescheduled 24 hours after its start, marked by the system; it can still be completed, marked No-show, rescheduled or cancelled"?
- options: Add as written (proposed default) | Not now
- answer: Add as written (proposed default)

## A-08
- step: req
- attempt: 1
- asked_at: 2026-11-29T10:12:06Z
- answered_at: 2026-11-29T10:12:42Z
- answered_by: eng-dffd
- tool_use_id: toolu_01GRNFLv3VX2zuG7o2chkejb
- question: Q-06: "Reschedule" is not in the glossary, though the system already reschedules appointments. Should it be added as "Moving a Scheduled appointment to a new start time; it stays Scheduled"?
- options: Add as written (proposed default) | Not now
- answer: Not now

## A-09
- step: req
- attempt: 2
- asked_at: 2026-11-29T10:15:41Z
- answered_at: 2026-11-29T10:15:52Z
- answered_by: eng-dffd
- tool_use_id: toolu_01MJYtPDzHphNRZJ2NVEZLMs
- question: Q-07: When staff reschedule a Stale appointment (allowed per A-03), what is its status afterwards? Booking rules only check overlaps against Scheduled appointments.
- options: Scheduled again (proposed default) | Stays Stale
- answer: Scheduled again (proposed default)

## A-10
- step: design
- attempt: 1
- asked_at: 2026-11-29T10:25:31Z
- answered_at: 2026-11-29T10:27:07Z
- answered_by: eng-dffd
- tool_use_id: toolu_01X39ZFUtQ9if44izpjcoHVz
- question: Q-01: A-02 chose a scheduled job, but the system has no job runner and one process serves the API (architecture). How should the Stale job be scheduled, and how often?
- options: In-process, every 15 min (proposed default) | In-process, every 5 min | In-process, hourly | Separate Render cron
- answer: In-process, hourly

## A-11
- step: design
- attempt: 1
- asked_at: 2026-11-29T10:25:31Z
- answered_at: 2026-11-29T10:27:07Z
- answered_by: eng-dffd
- tool_use_id: toolu_01X39ZFUtQ9if44izpjcoHVz
- question: Q-02: Which value should the appointment_event.event column hold when the job marks an appointment Stale?
- options: STALE (proposed default) | marked_stale
- answer: STALE (proposed default)

## A-12
- step: design
- attempt: 1
- asked_at: 2026-11-29T10:25:31Z
- answered_at: 2026-11-29T10:27:07Z
- answered_by: eng-dffd
- tool_use_id: toolu_01X39ZFUtQ9if44izpjcoHVz
- question: Q-03: Where should the Stale glossary entry (REQ-9) be added?
- options: context/glossary.md (proposed default) | docs/PRD.md in the product | Both
- answer: context/glossary.md (proposed default)

## A-13
- step: design
- attempt: 1
- asked_at: 2026-11-29T10:25:31Z
- answered_at: 2026-11-29T10:27:07Z
- answered_by: eng-dffd
- tool_use_id: toolu_01X39ZFUtQ9if44izpjcoHVz
- question: C4: I assumed the new job lives in a new file api/src/jobs/staleJob.ts and is started next to the server in api/src/server.ts (where `shutdown` is declared). Is that right?
- options: Yes, confirm | Put it in services
- answer: Put the job logic in api/src/services/appointmentService.ts (a markStale function); server.ts starts it hourly and stops it on shutdown; no new file

## A-14
- step: design
- attempt: 1
- asked_at: 2026-11-29T10:27:15Z
- answered_at: 2026-11-29T10:27:55Z
- answered_by: eng-dffd
- tool_use_id: toolu_01QhH7WQQLuByrL6xESyABXo
- question: C5: I assumed the allowed status values are enforced by a CHECK constraint in db/migrations/20261016T090300__create_appointments.sql (line 17 per the data model), so a new migration must widen it to include STALE (merged migrations are never edited). Is that right?
- options: Yes, confirm | No constraint exists
- answer: Yes: the status CHECK is at line 10 (line 17 is the cancellation rule). The new migration must also widen the appointment_event.event CHECK (line 35) to allow STALE.

## A-15
- step: design
- attempt: 1
- asked_at: 2026-11-29T10:27:15Z
- answered_at: 2026-11-29T10:27:55Z
- answered_by: eng-dffd
- tool_use_id: toolu_01QhH7WQQLuByrL6xESyABXo
- question: C6: I assumed the SQL for the Stale update (set status STALE for SCHEDULED rows with starts_at older than 24h, and insert one appointment_event per row) goes in AppointmentRepo in api/src/repositories/appointmentRepo.ts, following the rule that SQL lives in repositories. Is that right?
- options: Yes, confirm | SQL in the service
- answer: Yes, confirm

## A-16
- step: design
- attempt: 2
- asked_at: 2026-11-29T10:32:55Z
- answered_at: 2026-11-29T10:33:37Z
- answered_by: eng-dffd
- tool_use_id: toolu_01VUiE5ZsJ8eHX2wsnfJXDh2
- question: Q-04: The Stale job runs outside any request, but every table takes updated_by from the request actor. When the job marks an appointment Stale, what should appointment.updated_by and updated_at be set to?
- options: system and now (proposed default) | Leave them unchanged
- answer: system and now (proposed default)

## A-17
- step: design
- attempt: 2
- asked_at: 2026-11-29T10:32:55Z
- answered_at: 2026-11-29T10:33:37Z
- answered_by: eng-dffd
- tool_use_id: toolu_01VUiE5ZsJ8eHX2wsnfJXDh2
- question: Q-05: S-6/REQ-9 adds the Stale entry to context/glossary.md in the companion repo, which the implement step does not change. How should it be delivered?
- options: Owner edits it (proposed default) | Product doc in this change | Drop from this ticket
- answer: Owner edits it (proposed default)
