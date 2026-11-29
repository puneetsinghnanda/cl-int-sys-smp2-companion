# IDE answers: run_01M8JWN358QM3JHV77QADNAFPA

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:33:40Z
- answered_at: 2026-11-29T05:34:59Z
- answered_by: eng-dffd
- tool_use_id: toolu_015tu4gpkSmirC3E84L4F2uK
- question: Q-01: The ticket says "within one day" but does not say one day from what, or how the day is counted. When does a past Scheduled appointment become Stale?
- options: 24h after start (proposed default) | End of next local day | 24h after end
- answer: 24h after start (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:33:40Z
- answered_at: 2026-11-29T05:34:59Z
- answered_by: eng-dffd
- tool_use_id: toolu_015tu4gpkSmirC3E84L4F2uK
- question: Q-02: Once an appointment is Stale, can staff still change it (mark Completed or No-show, reschedule, cancel), or is it closed like Completed, Cancelled and No-show?
- options: Closed, never changes (proposed default) | Can still be closed | Fully changeable
- answer: Fully changeable

## A-03
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:33:40Z
- answered_at: 2026-11-29T05:34:59Z
- answered_by: eng-dffd
- tool_use_id: toolu_015tu4gpkSmirC3E84L4F2uK
- question: REQ-5: I assumed only Scheduled appointments become Stale, so Cancelled and No-show appointments are never marked Stale, because only Scheduled appointments can change (glossary). Is that right?
- options: Yes, confirm | No-show also counts
- answer: Yes, confirm

## A-04
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:33:40Z
- answered_at: 2026-11-29T05:34:59Z
- answered_by: eng-dffd
- tool_use_id: toolu_015tu4gpkSmirC3E84L4F2uK
- question: REQ-7: I assumed that marking an appointment Stale is recorded in its appointment history (appointment_event) with the actor `staff`, as every other change is. Is that right?
- options: Yes, confirm | Use a system actor | Do not record it
- answer: Use a system actor

## A-05
- step: req
- attempt: 1
- asked_at: 2026-11-29T05:35:06Z
- answered_at: 2026-11-29T05:36:31Z
- answered_by: eng-dffd
- tool_use_id: toolu_012b9rWtcNWw3GLAsu1tcQ4x
- question: Q-03: You chose a separate system actor for the Stale change. The MVP records every change with the actor `staff` (glossary: Actor). What should the system actor be called in created_by/updated_by and appointment history?
- options: system (proposed default) | stale-job | Leave it to design
- answer: system (proposed default)

## A-06
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:43:53Z
- answered_at: 2026-11-29T05:45:25Z
- answered_by: eng-dffd
- tool_use_id: toolu_01BJn3QUYa4T1oKd5eDhLPG6
- question: Q-01: There are no background jobs in the system yet (architecture: open points). How should Stale be applied to Scheduled appointments that are past 24h after start?
- options: Sweep on read (proposed default) | In-process timer | Both
- answer: In-process timer

## A-07
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:43:53Z
- answered_at: 2026-11-29T05:45:25Z
- answered_by: eng-dffd
- tool_use_id: toolu_01BJn3QUYa4T1oKd5eDhLPG6
- question: Q-02: Marking an appointment Stale writes an appointment_event row. What value goes in appointment_event.event for that change?
- options: STALE (proposed default) | MARKED_STALE
- answer: STALE (proposed default)

## A-08
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:43:53Z
- answered_at: 2026-11-29T05:45:25Z
- answered_by: eng-dffd
- tool_use_id: toolu_01BJn3QUYa4T1oKd5eDhLPG6
- question: Q-03: What time should the Stale event record in appointment_event.at?
- options: The 24h deadline (proposed default) | When the sweep ran
- answer: When the sweep ran

## A-09
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:43:53Z
- answered_at: 2026-11-29T05:45:25Z
- answered_by: eng-dffd
- tool_use_id: toolu_01BJn3QUYa4T1oKd5eDhLPG6
- question: C9: I assumed appointment.status is a text column with a CHECK constraint listing the four statuses (create_appointments migration, near line 17), so a new migration must replace that constraint to allow STALE. Is that right?
- options: Yes, confirm | Not sure, implement checks
- answer: Yes, confirm

## A-10
- step: design
- attempt: 1
- asked_at: 2026-11-29T05:48:14Z
- answered_at: 2026-11-29T05:48:23Z
- answered_by: eng-dffd
- tool_use_id: toolu_015EeN5ybo4YjtpBs9ry6NgE
- question: Q-04: You chose an in-process timer for the Stale sweep. How often should it run, and where is the interval set? (api/src/config.ts already reads integer settings from the environment with intEnv.)
- options: Every minute, env override (proposed default) | Every 5 minutes, env override | Every minute, fixed
- answer: Every hour, fixed: a constant in code, no setting
