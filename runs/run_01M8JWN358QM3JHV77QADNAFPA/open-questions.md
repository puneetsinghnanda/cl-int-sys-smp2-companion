---
schema: open-questions.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
ticket: HMS-34
workflow: brownfield-small@1.0.0
step: impl@1.5.0
created_at: '2026-11-29T05:39:19Z'
status: answered
---

# Open questions — HMS-34 (req step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M8JWN358QM3JHV77QADNAFPA`

## Q-04 · non-blocking · ask: tech lead
**Question:** Add a glossary entry for Stale?
**Why it matters:** Later steps and reviews check terms against the glossary; Stale has no entry.
**Evidence:** context/glossary.md#glossary, context/glossary.md#scheduled
**Options:**
  A. Add an entry from REQ-1 to REQ-6
  B. Leave the glossary unchanged
**Proposed default:** Add an entry: a Scheduled appointment not marked Completed or rescheduled within 24 hours after its start; staff can still change it.
answer: Tech lead edits it when the PR is merged
answered_by: eng-dffd
decision: approve

## Q-05 · non-blocking · ask: product owner
**Question:** When staff reschedule a Stale appointment, does it become Scheduled again at the new time?
**Why it matters:** REQ-6 lets staff reschedule a Stale appointment; the resulting status decides whether booking rules and double-booking constraints apply to it.
**Evidence:** context/system-baseline.md#key-flows, context/architecture.md#double-booking, context/intent-baseline.md#booking-rules
**Options:**
  A. Becomes Scheduled at the new time, under the normal booking rules
  B. Stays Stale with the new time
**Proposed default:** Becomes Scheduled at the new time, under the normal booking rules (per context/intent-baseline.md#booking-rules).
answer: A. Becomes Scheduled at the new time, under the normal booking rules
answered_by: eng-dffd
decision: approve

## Q-01 · blocking · ask: product owner · round 2
**Question:** With the hourly sweep you chose, an appointment can show Scheduled for up to an hour past 24h after start. Should S-1 AC1 allow that hour of latency, or must Stale show at the exact deadline (needs a read-time check)?
**Proposed default:** none
answer: Allow up to an hour late: keep the hourly sweep only, no read-time check
answered_by: eng-dffd
decision: approve

## Q-02 · blocking · ask: tech lead · round 3
**Question:** Unknown U-1 needs a decision
**Proposed default:** none
answer: Migration only: add the migration under db/migrations; keep the system actor value in api/src/services/appointmentService.ts and do not change api/src/auth/identity.ts
answered_by: eng-dffd
decision: approve
