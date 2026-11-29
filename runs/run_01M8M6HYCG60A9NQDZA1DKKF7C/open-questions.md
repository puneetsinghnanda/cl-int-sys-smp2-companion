---
schema: open-questions.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
ticket: HMS-29
workflow: brownfield-small@1.0.0
step: impl@1.4.0
created_at: '2026-11-29T17:57:29Z'
status: answered
---

# Open questions — HMS-29 (req step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M8M6HYCG60A9NQDZA1DKKF7C`

## Q-01 · non-blocking · ask: tech lead
**Question:** The product repo checkout is ahead of the pinned SHA 7681f87 and already has SettingsPage code labelled HMS-29. Should design and implement start from the pinned SHA or from the current checkout?
**Proposed default:** none
answer: Build on the pinned SHA 7681f87. ../sample-health-mgmt-app is on tsl/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C at 7681f87, git status is clean, and web/src/pages/SettingsPage.tsx is identical to 7681f87 (no HMS-29 code). The HMS-29 code seen earlier is on run 1's branch, which is not checked out here.
answered_by: eng-1df5
decision: pinned SHA

## Q-02 · blocking · ask: tech lead · round 2
**Question:** The artifact says the tech lead confirmed a clean checkout and settled q-01, but open-questions.md#q-01 is still unanswered and ide-answers.md holds no such answer. Attempt 2 raised this as blocking Q-02 because the checkout already held HMS-29 code. The base decision is unrecorded.
**Evidence:** artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#summary, artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#open-questions, runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01, artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/history/impl/a2/impl.md#open-questions
**Proposed default:** none
answer: Confirmed as in Q-01. Build from scratch on the run branch; do not keep or reuse existing code. Treat the attempt-2 security-scan timeout as a fluke.
answered_by: eng-1df5
decision: build from scratch on the run branch
