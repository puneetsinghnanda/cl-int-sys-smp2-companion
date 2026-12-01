# IDE answers: run_01M8R140803HWKSRAWNWJF5AA8

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-12-01T05:28:58Z
- answered_at: 2026-12-01T05:29:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01CNYuqqjY3Na4cARC2XsCwY
- question: Q-01: A doctor has availability today, but every slot has already passed (shift is over). The ticket lists every Active doctor 'who has availability today' and says 'Fully booked' when no free slots are left. Should such a doctor still be listed?
- options: List, Fully booked (proposed default) | List, show 'Finished' | Hide the doctor
- answer: List, Fully booked (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-12-01T05:28:58Z
- answered_at: 2026-12-01T05:29:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01CNYuqqjY3Na4cARC2XsCwY
- question: Q-02: The section shows the doctor's department. If that department is Inactive, should the row mark it the way the doctor page does?
- options: Append "(Inactive)" (proposed default) | Name only
- answer: Append "(Inactive)" (proposed default)

## A-03
- step: req
- attempt: 1
- asked_at: 2026-12-01T05:28:58Z
- answered_at: 2026-12-01T05:29:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01CNYuqqjY3Na4cARC2XsCwY
- question: Q-03: The ticket sets no limit on the number of rows in 'On duty today'. The dashboard's appointment list stops at 10. Should this section be capped?
- options: No cap, all rows (proposed default) | Cap at 10
- answer: No cap, all rows (proposed default)

## A-04
- step: req
- attempt: 1
- asked_at: 2026-12-01T05:30:06Z
- answered_at: 2026-12-01T05:30:06Z
- answered_by: eng-3c51
- tool_use_id: toolu_01NpLGRhAPf87kAhQxoESotR
- question: Q-04: The terms 'on duty' and 'day schedule' are not in the glossary. Use these meanings for HMS-23: 'on duty' = an Active doctor with at least one slot today in hospital time; 'day schedule' = the doctor page's per-day slot list (APT-10, slots Free/Booked/Past)?
- options: Use these meanings (proposed default) | Ask product owner
- answer: Use these meanings (proposed default)

## A-05
- step: design
- attempt: 1
- asked_at: 2026-12-01T05:37:08Z
- answered_at: 2026-12-01T05:37:14Z
- answered_by: eng-3c51
- tool_use_id: toolu_01US8s9ZZJVsTDiefHqYutuZ
- question: Q-01: Where should the dashboard get the 'On duty today' rows from?
- options: Add onDuty to GET /api/dashboard (proposed default) | New GET /api/dashboard/on-duty
- answer: Add onDuty to GET /api/dashboard (proposed default)

## A-06
- step: design
- attempt: 1
- asked_at: 2026-12-01T05:37:08Z
- answered_at: 2026-12-01T05:37:14Z
- answered_by: eng-3c51
- tool_use_id: toolu_01US8s9ZZJVsTDiefHqYutuZ
- question: Q-02: In what format should the API return each row's next free slot time?
- options: nextFree "HH:MM" local (proposed default) | nextFree ISO UTC instant
- answer: nextFree "HH:MM" local (proposed default)
