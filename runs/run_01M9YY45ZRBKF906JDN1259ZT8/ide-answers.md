# IDE answers: run_01M9YY45ZRBKF906JDN1259ZT8

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: plan
- attempt: 1
- asked_at: 2026-12-16T08:09:56Z
- answered_at: 2026-12-16T08:10:17Z
- answered_by: eng-3fd6
- tool_use_id: toolu_018whjiSbBB2FY8Mb2BGiuRj
- question: Q-01: The ticket (AC 3) says Active and Inactive patients both get the "New" tag. The Dashboard tile's "+N registered in the last 7 days" counts only Active patients (status = 'ACTIVE' in dashboardService.ts line 121). So the list can show more tags than the tile's number. Which patients get the tag?
- options: Active and Inactive (proposed default) | Active only, like the tile
- answer: Active and Inactive (proposed default)

## A-02
- step: plan
- attempt: 1
- asked_at: 2026-12-16T08:09:56Z
- answered_at: 2026-12-16T08:10:17Z
- answered_by: eng-3fd6
- tool_use_id: toolu_018whjiSbBB2FY8Mb2BGiuRj
- question: Q-02: The tag must use the existing `badge` style in a colour that differs from the status badges (Active is green, Scheduled blue, No-show orange, Cancelled and Inactive grey). Which colour should the new `badge-new` use?
- options: Teal accent tint (proposed default) | Dark ink pill
- answer: Teal accent tint (proposed default)
