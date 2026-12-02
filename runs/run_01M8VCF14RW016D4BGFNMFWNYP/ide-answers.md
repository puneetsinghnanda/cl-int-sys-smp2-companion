# IDE answers: run_01M8VCF14RW016D4BGFNMFWNYP

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-12-02T12:44:01Z
- answered_at: 2026-12-02T12:44:41Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01D51mzZJfcRVFqVdviiMvr7
- question: Q-01: The ticket lists the doctor list columns as code, name, specialization, department, fee and status, but the list today also has a "Today" column (HMS-6) as the last column. Where should the new "Works on" column go?
- options: After Status, before Today (proposed default) | Last, after Today | After Department, before Fee
- answer: After Status, before Today (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-12-02T12:44:01Z
- answered_at: 2026-12-02T12:44:41Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01D51mzZJfcRVFqVdviiMvr7
- question: Q-02: What should happen when the page address has a "Works on" value that is not a weekday (for example a hand-edited link)?
- options: Error, like other filters (proposed default) | Ignore it, show Any day
- answer: Error, like other filters (proposed default)

## A-03
- step: req
- attempt: 1
- asked_at: 2026-12-02T12:44:01Z
- answered_at: 2026-12-02T12:44:41Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01D51mzZJfcRVFqVdviiMvr7
- question: REQ-9: I assumed the "Works on" filter labels its weekday choices with full names (Monday … Sunday), because the ticket says "Monday to Sunday" and the app's weekday names are full names (web/src/lib/format.ts WEEKDAYS). Is that right?
- options: Yes, confirm | Use short names
- answer: Yes, confirm

## A-04
- step: req
- attempt: 1
- asked_at: 2026-12-02T12:44:01Z
- answered_at: 2026-12-02T12:44:41Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01D51mzZJfcRVFqVdviiMvr7
- question: REQ-18: I assumed the "N doctors" count above the list (HMS-41) also reflects the Works on filter, because it shows the total of every doctor matching the search and filters. Is that right?
- options: Yes, confirm | No, leave count unfiltered
- answer: Yes, confirm

## A-05
- step: design
- attempt: 1
- asked_at: 2026-12-02T12:55:10Z
- answered_at: 2026-12-02T12:56:20Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01LF3iqoB3hzoXnSnRU1cofR
- question: Q-01: The doctor list API (GET /api/doctors) needs a new query parameter for the Works on filter, and the page address uses the same name (as it does for departmentId, specializationId and status). Which name and value format?
- options: weekday=1..7 (proposed default) | worksOn=1..7 | weekday=MONDAY..SUNDAY
- answer: weekday=1..7 (proposed default)

## A-06
- step: design
- attempt: 1
- asked_at: 2026-12-02T12:55:10Z
- answered_at: 2026-12-02T12:56:20Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01LF3iqoB3hzoXnSnRU1cofR
- question: Q-02: How should GET /api/doctors return each doctor's working weekdays for the Works on column?
- options: weekdays: number[] on list items (proposed default) | worksOn: preformatted string | weekdays on DoctorSummary
- answer: weekdays: number[] on list items (proposed default)
