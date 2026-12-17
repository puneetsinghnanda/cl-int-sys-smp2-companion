---
schema: open-questions.v1
run_id: run_01MA1MH2HRSY72HVDQ84ME3K2J
ticket: HMS-47
workflow: brownfield-change@1.4.0
step: threat@1.5.0
created_at: '2026-12-17T09:23:55Z'
status: open
---

# Open questions — HMS-47 (threat step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01MA1MH2HRSY72HVDQ84ME3K2J`

## Q-01 · non-blocking · ask: tech lead
**Question:** Q-01: The Week calendar shows a week of patient names for any doctor to any request, adds seven slots requests per week view, and reads are not recorded. Do you accept these three residual risks for the MVP (open access, no rate limit in the inputs, unlogged reads)?
**Why it matters:** T-3, T-7, T-9 and T-10 rely on these being accepted; the inputs show no control that removes them, so a human must sign them off.
**Evidence:** context/architecture.md#identity, context/data-model.md#appointments, sample-system:api/src/routes/doctors.ts#L64
**Options:**
  A. Accept all three for the MVP (proposed default)
  B. Accept open access and unlogged reads, but add a limit on week requests
  C. Do not accept: require a control before release
**Proposed default:** Accept all three for the MVP
answer:
answered_by:
decision:
