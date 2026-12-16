# IDE answers: run_01M9YSDNJRPB42SJPTMZZMN7N3

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: plan
- attempt: 1
- asked_at: 2026-12-16T06:46:19Z
- answered_at: 2026-12-16T06:47:39Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01LMsTrLN228MYBn6M7pgt8F
- question: Q-01: The ticket (lines 17-18, 26) says the "New" window matches a redesigned Dashboard tile "Active patients" showing "+N registered in the last 7 days" (insights.newPatients7d). At the pinned code there is no such tile: DashboardPage.tsx line 41 shows "Total patients", and the API's Dashboard type has no insights field. Which window should the tag use?
- options: Ticket AC2 rule (proposed default) | Wait for UX-1 tile | Also add +N to tile
- answer: Ticket AC2 rule (proposed default)

## A-02
- step: plan
- attempt: 1
- asked_at: 2026-12-16T06:46:19Z
- answered_at: 2026-12-16T06:47:39Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01LMsTrLN228MYBn6M7pgt8F
- question: Q-02: The tag has to use the existing `badge` style in a colour that differs from every status badge (styles.css lines 76-81: teal, green, red, purple, grey, plus amber for warning). Which colour should the new `badge-new` class use?
- options: Filled blue (proposed default) | Outlined blue | Filled accent teal
- answer: Filled blue (proposed default)

## A-03
- step: plan
- attempt: 1
- asked_at: 2026-12-16T06:46:19Z
- answered_at: 2026-12-16T06:47:39Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01LMsTrLN228MYBn6M7pgt8F
- question: Q-03: registeredAt comes from the server's clock (patientRepo.ts line 96, created_at), but 'today' is computed from the browser's clock in the hospital zone (todayIn, format.ts line 32). If the browser clock runs a little behind near midnight, a patient registered just now can get a hospital-local registration date one day after the browser's 'today'. Should that patient show the tag?
- options: Show the tag (proposed default) | No tag
- answer: Show the tag (proposed default)
