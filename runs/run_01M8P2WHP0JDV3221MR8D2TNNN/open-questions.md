---
schema: open-questions.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
ticket: HMS-41
workflow: brownfield-small@1.0.0
step: ut@1.5.0
created_at: '2026-11-30T11:44:46Z'
status: open
---

# Open questions — HMS-41 (ut step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M8P2WHP0JDV3221MR8D2TNNN`

## Q-01 · non-blocking · ask: tech lead
**Question:** Are regression tests wanted for files this change does not touch (patient API, patient form, dashboard, doctor page, appointment list)?
**Why it matters:** S-2 AC1, S-2 AC3 and the non-list parts of S-3 AC1 and AC2 concern files outside the diff; their behaviour cannot change in this run.
**Evidence:** artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/impl.md#claim:C1, context/test-strategy.md#gaps
**Options:**
  A. No: the diff proves they are unchanged (proposed default)
  B. Yes: add tests for those pages in a follow-up
**Proposed default:** No: the diff proves they are unchanged
answer:
answered_by:
decision:
