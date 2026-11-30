# IDE answers: run_01M8NZ74V8E66NN70SMKSBDNPJ

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-11-30T10:17:08Z
- answered_at: 2026-11-30T10:18:46Z
- answered_by: eng-1df5
- tool_use_id: toolu_01A5PNyJDx2JviULsgWzEB2z
- question: Q-01: HMS-28 keeps the chosen weekday in the doctor list's page address. What should happen when the address holds a weekday value that is not valid (for example a hand-edited or old link)?
- options: Show error (proposed default) | Ignore, use Any day
- answer: Show error (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-11-30T10:17:08Z
- answered_at: 2026-11-30T10:18:46Z
- answered_by: eng-1df5
- tool_use_id: toolu_01A5PNyJDx2JviULsgWzEB2z
- question: Q-02: Where should the new "Works on" column go in the doctor list table? Today the columns are Code, Name, Specialization, Department, Fee, Status, Today.
- options: After Status (proposed default) | Last, after Today | After Department
- answer: After Status (proposed default)

## A-03
- step: design
- attempt: 1
- asked_at: 2026-11-30T10:33:20Z
- answered_at: 2026-11-30T10:34:57Z
- answered_by: eng-1df5
- tool_use_id: toolu_0167uqL5cHSi7jEHeK8kki3V
- question: Q-01: HMS-28 adds a weekday filter to GET /api/doctors, and the doctor list keeps it in the page address under the same name. Which query parameter name and value form should it use?
- options: weekday=1..7 (proposed default) | worksOn=1..7 | weekday=MON..SUN
- answer: weekday=1..7 (proposed default)

## A-04
- step: design
- attempt: 1
- asked_at: 2026-11-30T10:33:20Z
- answered_at: 2026-11-30T10:34:57Z
- answered_by: eng-1df5
- tool_use_id: toolu_0167uqL5cHSi7jEHeK8kki3V
- question: Q-02: The doctor list needs each doctor's weekdays for the new "Works on" column. Which field should GET /api/doctors return, and on which rows?
- options: weekdays: number[] on list-page rows (proposed default) | weekdays: number[] on every list item | worksOn: preformatted string
- answer: weekdays: number[] on list-page rows (proposed default)
