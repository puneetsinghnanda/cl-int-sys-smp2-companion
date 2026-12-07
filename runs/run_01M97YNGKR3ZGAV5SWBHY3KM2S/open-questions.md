---
schema: open-questions.v1
run_id: run_01M97YNGKR3ZGAV5SWBHY3KM2S
ticket: HMS-45
workflow: brownfield-small@1.1.0
step: ut@1.6.0
created_at: '2026-12-07T10:04:01Z'
status: open
---

# Open questions — HMS-45 (ut step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M97YNGKR3ZGAV5SWBHY3KM2S`

## Q-01 · non-blocking · ask: tech lead
**Question:** AC-10 and AC-11 (no API change, no database change) are checks on the diff, not unit tests. Is the run's code[] file list, which names only web files, enough evidence for them?
**Why it matters:** A unit test cannot prove that a file was not changed; only the branch diff can.
**Evidence:** artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/impl.md#claim:C1, artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-2, artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-3
**Options:**
  A. Yes: the code[] file lists of impl and ut are the evidence
  B. No: the PR reviewer confirms by reading the diff
**Proposed default:** Yes: the code[] file lists of impl and ut are the evidence
answer:
answered_by:
decision:
