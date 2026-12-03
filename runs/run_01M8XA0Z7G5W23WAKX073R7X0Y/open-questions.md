---
schema: open-questions.v1
run_id: run_01M8XA0Z7G5W23WAKX073R7X0Y
ticket: HMS-41
workflow: brownfield-small@1.1.0
step: secrev@1.4.0
created_at: '2026-12-03T07:07:18Z'
status: open
---

# Open questions — HMS-41 (secrev step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M8XA0Z7G5W23WAKX073R7X0Y`

## Q-01 · non-blocking · ask: tech lead
**Question:** No SAST or secrets scan ran for HMS-41 (both checks were skipped in the implement step). Should a SAST and secrets scan be run on the change before merge, or is the code-reading review accepted for this two-file web change?
**Why it matters:** The security sign-off rests only on reading the code; the rubric counts a missing scan as a major gap.
**Evidence:** artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.checks.json#L121-L123, artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.checks.json#L128-L130
**Options:**
  A. Run SAST and secrets scans on the branch before merge and attach the reports
  B. Accept the code-reading review for this change
**Proposed default:** Run SAST and secrets scans on the branch before merge and attach the reports
answer:
answered_by:
decision:
