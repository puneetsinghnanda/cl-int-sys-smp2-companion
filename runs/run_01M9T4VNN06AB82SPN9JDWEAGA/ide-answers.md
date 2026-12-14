# IDE answers: run_01M9T4VNN06AB82SPN9JDWEAGA

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: plan
- attempt: 1
- asked_at: 2026-12-14T11:28:23Z
- answered_at: 2026-12-14T11:36:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01LHFAGyB5fcoBPAP4RGGL1Z
- question: Q-01: The ticket (AC3) says only a row's code or name is a link. Today other cells are links too, and they're features with tests: the doctor list's Today count (HMS-6), the patient list's Next appointment, the Doctor/Patient columns of appointment tables, and the doctor page's No-shows count, date and slot links. AC6 says no behaviour changes. What should happen to these other links?
- options: Keep, style as quiet (proposed default) | Remove them | Remove only in appointment tables
- answer: Keep, style as quiet (proposed default) (notes: Don't change them. Keep them as is.)

## A-02
- step: plan
- attempt: 1
- asked_at: 2026-12-14T11:28:23Z
- answered_at: 2026-12-14T11:36:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01LHFAGyB5fcoBPAP4RGGL1Z
- question: Q-02: AC4 shows Active in a neutral colour. Inactive is already neutral grey today (styles.css line 80), so the two would look the same. How should Inactive look?
- options: Amber warning hue (proposed default) | Darker grey | Red/danger hue
- answer: Amber warning hue (proposed default)

## A-03
- step: plan
- attempt: 1
- asked_at: 2026-12-14T11:28:23Z
- answered_at: 2026-12-14T11:36:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01LHFAGyB5fcoBPAP4RGGL1Z
- question: Q-03: AC3 right-aligns 'numbers such as Fee' with tabular digits. Which columns should count as numbers?
- options: All numeric columns (proposed default) | Fee only | Fee and counts only
- answer: All numeric columns (proposed default)

## A-04
- step: plan
- attempt: 1
- asked_at: 2026-12-14T11:28:23Z
- answered_at: 2026-12-14T11:36:05Z
- answered_by: eng-3c51
- tool_use_id: toolu_01LHFAGyB5fcoBPAP4RGGL1Z
- question: Q-04: AC3 lists the appointment, patient, doctor, dashboard and detail-page tables, but not the Departments & specializations (Settings) table. Should the table style apply there too?
- options: Yes, include Settings (proposed default) | No, leave Settings as is
- answer: Yes, include Settings (proposed default)

## A-05
- step: plan
- attempt: 1
- asked_at: 2026-12-14T11:36:12Z
- answered_at: 2026-12-14T11:36:52Z
- answered_by: eng-3c51
- tool_use_id: toolu_012kkRXzfZGvRVCEvnvbCzXm
- question: REQ-4: AC1 says every screen uses the shared design tokens. I assumed this is checked as: styles.css has no raw colour values outside the :root token block, and no component file sets inline colours. Today, raw hex values like #eef1f4 appear in rules (styles.css lines 67, 76-80, 103). Is that the right check?
- options: Yes, confirm | Colours and radii only | No mechanical check
- answer: Yes, confirm
