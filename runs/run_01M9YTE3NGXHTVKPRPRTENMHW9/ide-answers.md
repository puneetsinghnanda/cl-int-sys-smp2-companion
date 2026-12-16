# IDE answers: run_01M9YTE3NGXHTVKPRPRTENMHW9

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: plan
- attempt: 1
- asked_at: 2026-12-16T07:02:39Z
- answered_at: 2026-12-16T07:02:42Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01PimaQgWfxs5YpZivSSs4YA
- question: Q-01: HMS-50 (L17-L18) says the Dashboard tile "Active patients" already shows "+N registered in the last 7 days" (`insights.newPatients7d`). The code has no such tile: DashboardPage.tsx L41 shows a "Total patients" tile, and the Dashboard type (web/src/api/types.ts L138-L143) has no `insights`. The ticket still defines the window itself (L26-L27: hospital-zone date is today or one of the 6 days before), which matches the glossary's 'Last 7 days' Period and api/src/lib/periods.ts `lastDays`. How should the plan go?
- options: Use ticket's rule (proposed default) | Pause for UX-1 | Also add tile line
- answer: Use ticket's rule (proposed default)

## A-02
- step: plan
- attempt: 1
- asked_at: 2026-12-16T07:02:39Z
- answered_at: 2026-12-16T07:02:42Z
- answered_by: eng-3fd6
- tool_use_id: toolu_01PimaQgWfxs5YpZivSSs4YA
- question: Q-02: Ticket L32 asks for the existing `badge` style in a colour different from the status badges. In web/src/styles.css L76-L81 the status colours are teal (Active/Scheduled), green (Completed), red (Cancelled), purple (No-show) and grey (Inactive); there is also an amber `badge-warning`. No input picks a colour for "New". Which one?
- options: New blue badge-new (proposed default) | Reuse badge-warning | badge-new on --focus
- answer: New blue badge-new (proposed default)
