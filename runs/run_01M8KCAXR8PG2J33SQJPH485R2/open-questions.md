---
schema: open-questions.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
ticket: HMS-34
workflow: brownfield-small@1.0.0
step: impl@1.5.0
created_at: '2026-11-29T10:38:49Z'
status: answered
---

# Open questions — HMS-34 (impl step)

Answer each question below the line `answer:`. Keep the ids. Then run:
`/truminds:resume run_01M8KCAXR8PG2J33SQJPH485R2`

## Q-01 · blocking · ask: tech lead
**Question:** The design (CO-1) needs a new migration under db/migrations to allow STALE in the appointment.status and appointment_event.event CHECKs, but **/migrations/** is a sensitive path in the change limits. May implement add that one new migration file?
**Why it matters:** Every Stale write (REQ-1, REQ-2, REQ-6, REQ-8) fails the existing CHECKs without it, and conventions allow only a new SQL file, not an edit to the merged one.
**Evidence:** artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/design.md#item:CO-1, context/conventions.md#database-changes, runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-14, tsl.yaml#L37
**Options:**
  A. Approve one new migration file (proposed default): <UTC timestamp>__appointment_stale_status.sql that only drops and re-adds the two CHECKs with STALE
  B. Tech lead writes the migration; implement does the API and web changes only
  C. Do not change the schema; rework the design
**Proposed default:** Approve one new migration file
answer: A. Approve one new migration file: <UTC timestamp>__appointment_stale_status.sql that only drops and re-adds the two CHECKs with STALE
answered_by: eng-dffd
decision: approve

## Q-02 · blocking · ask: tech lead
**Question:** Unknown U-1 needs a decision
**Proposed default:** none
answer: Same as Q-01: approve the one new migration only; keep the system actor in api/src/services/appointmentService.ts and do not change api/src/auth/identity.ts
answered_by: eng-dffd
decision: approve
