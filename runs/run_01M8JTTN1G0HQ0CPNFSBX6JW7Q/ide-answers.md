# IDE answers: run_01M8JTTN1G0HQ0CPNFSBX6JW7Q

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:01:46Z
- answered_at: 2026-11-29T05:03:09Z
- answered_by: eng-dffd
- tool_use_id: toolu_01KchYVqWxLH1gbpzcCjFkBi
- question: Q-01: How should Scheduled appointments become Stale? The system has no background jobs yet (context/architecture.md#open-points says clean-ups would be the first).
- options: Background job (proposed default) | Computed on read | Sweep on each request
- answer: Background job (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:01:46Z
- answered_at: 2026-11-29T05:03:09Z
- answered_by: eng-dffd
- tool_use_id: toolu_01KchYVqWxLH1gbpzcCjFkBi
- question: Q-02: The ticket says 'within one day'. When does that day start and end?
- options: 24h after start time (proposed default) | 24h after end time | End of next local day
- answer: 24h after start time (proposed default)

## A-03
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:01:46Z
- answered_at: 2026-11-29T05:03:09Z
- answered_by: eng-dffd
- tool_use_id: toolu_01KchYVqWxLH1gbpzcCjFkBi
- question: Q-03: Once an appointment is Stale, can staff still change it (complete, mark no-show, reschedule, cancel)?
- options: Closed, never changes (proposed default) | Staff can still close it
- answer: Staff can still close it

## A-04
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:01:46Z
- answered_at: 2026-11-29T05:03:09Z
- answered_by: eng-dffd
- tool_use_id: toolu_01KchYVqWxLH1gbpzcCjFkBi
- question: Q-04: Every appointment change is recorded in appointment_event with an actor. Which actor should the automatic Stale change record?
- options: Actor `staff` (proposed default) | New actor `system` | No event recorded
- answer: New actor `system`

## A-05
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:08:32Z
- answered_at: 2026-11-29T05:09:32Z
- answered_by: eng-dffd
- tool_use_id: toolu_01T7XDhz8fkNFZd2HGLhfhg2
- question: Q-01: How often should the Stale background job run? (No existing job sets a convention; context/architecture.md#open-points.)
- options: Every minute (proposed default) | Every 5 minutes | Every hour
- answer: Every hour

## A-06
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:08:32Z
- answered_at: 2026-11-29T05:09:32Z
- answered_by: eng-dffd
- tool_use_id: toolu_01T7XDhz8fkNFZd2HGLhfhg2
- question: Q-02: What event name should the job write to appointment_event for the Scheduled → Stale change?
- options: stale (proposed default) | marked_stale
- answer: stale (proposed default)

## A-07
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:08:32Z
- answered_at: 2026-11-29T05:09:32Z
- answered_by: eng-dffd
- tool_use_id: toolu_01T7XDhz8fkNFZd2HGLhfhg2
- question: Q-03: At exactly 24h after the start time, is the appointment Stale?
- options: Yes, at 24h or later (proposed default) | Only strictly after 24h
- answer: Yes, at 24h or later (proposed default)

## A-08
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:08:32Z
- answered_at: 2026-11-29T05:09:32Z
- answered_by: eng-dffd
- tool_use_id: toolu_01T7XDhz8fkNFZd2HGLhfhg2
- question: C20: I assumed the appointment status column has a CHECK constraint listing the four statuses in db/migrations/20261016T090300__create_appointments.sql, so a new migration must widen it to add STALE. Is that right?
- options: Yes, confirm | No constraint; text only | Implement must confirm
- answer: Yes, confirm

## A-09
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:09:38Z
- answered_at: 2026-11-29T05:10:27Z
- answered_by: eng-dffd
- tool_use_id: toolu_01XpWU1U2Qe4Kedd6u69HM4B
- question: C21: I assumed the job lives in a new file api/src/jobs/staleAppointments.ts and is started and stopped from api/src/server.ts (which has the shutdown handler). Is that right?
- options: Yes, confirm | Put it in api/src/services | Start it from app.ts
- answer: Put it in api/src/services

## A-10
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:09:38Z
- answered_at: 2026-11-29T05:10:27Z
- answered_by: eng-dffd
- tool_use_id: toolu_01XpWU1U2Qe4Kedd6u69HM4B
- question: C22: I assumed the Actor interface in api/src/auth/identity.ts can carry a fixed system actor id (`system`) for the job without changing identify or requirePermission. Is that right?
- options: Yes, confirm | Pass a plain string
- answer: Yes, confirm

## A-11
- step: design
- attempt: 2
- asked_at: 2026-11-29T05:15:02Z
- answered_at: 2026-11-29T05:15:32Z
- answered_by: eng-dffd
- tool_use_id: toolu_01T5w9ESHDQUwHWLbv51aZpf
- question: Q-04: Review found appointment_event.event has a CHECK allowing only upper-case names (BOOKED, RESCHEDULED, CANCELLED, COMPLETED, NO_SHOW; sample-system:db/migrations/20261016T090300__create_appointments.sql#L35). Earlier you chose the event name 'stale'. Which value should the migration add?
- options: STALE (proposed default) | Keep lower-case stale
- answer: STALE (proposed default)
