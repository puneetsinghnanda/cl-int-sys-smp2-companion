---
schema: open-questions.v1
run_id: run_01M9SQMQF8QFFBZT9VMG2MRSZP
ticket: HMS-47
workflow: brownfield-small@1.1.0
step: impl@1.6.0
created_at: '2026-12-14T07:55:56Z'
status: open
---

# Open questions — HMS-47 (impl step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M9SQMQF8QFFBZT9VMG2MRSZP`

## Q-01 · blocking · ask: tech lead
**Question:** The run branch diff contains demo.md, which this change did not write and the plan does not allow (REQ-17, AC-13). Remove it from the run branch before the pull request?
**Why it matters:** AC-13 requires the changed files to be only DashboardPage.tsx, styles.css and the Dashboard test, so AC-13 cannot pass while demo.md is on the run branch. This step cannot remove it: demo.md is not a path the plan names, and taking it off the branch is a git change for the engineer.
**Evidence:** sample-system:demo.md#L1, artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:REQ-17, artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/plan.md#item:AC-13
**Options:**
  A. Remove demo.md from the run branch before the PR (proposed default)
  B. Keep demo.md in this PR
**Proposed default:** Remove demo.md from the run branch before the PR (proposed default)
answer:
answered_by:
decision:

## Q-02 · blocking · ask: tech lead
**Question:** Unknown U-1 needs a decision
**Proposed default:** none
answer:
answered_by:
decision:
