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
