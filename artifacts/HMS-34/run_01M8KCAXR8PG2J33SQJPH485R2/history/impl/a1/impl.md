---
schema: change.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/design.md
    sha256: b8ca8ef40d0db824b1e3de1915b234e474b870a0e148732d722cefd8a39de13b
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/split.md
    sha256: 887c542df0a1bd3b9a134adcf43488a606d20d6ad25c00b5c25b9e7de35a5422
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: f2b2e6084f36f0ed4d7e353c83d1e0b4e9bc2efc
    diff_sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
    files: []
claims:
  - id: C1
    text: "The design's CO-1 is a new migration file `__appointment_stale_status.sql` that widens the status and event CHECKs."
    cites: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/design.md#item:CO-1"]
  - id: C2
    text: "Database changes are `New SQL files only`, so the CHECKs can only be widened by a new file under db/migrations."
    cites: ["context/conventions.md#database-changes"]
  - id: C3
    text: "Without widening the `appointment_event.event` and status CHECKs, writing STALE fails."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-14"]
  - id: C4
    text: "The change limits list `**/migrations/**` as a sensitive path."
    cites: ["tsl.yaml#L37"]
trace: [REQ-1, REQ-2, REQ-6, REQ-8]
known: [CO-1]
assumed: []
unknown: [{id: U-1, blocking: true}]
questions:
  - id: Q-01
    blocking: true
    ask: tech lead
    text: "The design (CO-1) needs a new migration under db/migrations to allow STALE in the appointment.status and appointment_event.event CHECKs, but **/migrations/** is a sensitive path in the change limits. May implement add that one new migration file?"
    why: "Every Stale write (REQ-1, REQ-2, REQ-6, REQ-8) fails the existing CHECKs without it, and conventions allow only a new SQL file, not an edit to the merged one."
    evidence: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/design.md#item:CO-1", "context/conventions.md#database-changes", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-14", "tsl.yaml#L37"]
    options:
      - "Approve one new migration file (proposed default): <UTC timestamp>__appointment_stale_status.sql that only drops and re-adds the two CHECKs with STALE"
      - "Tech lead writes the migration; implement does the API and web changes only"
      - "Do not change the schema; rework the design"
    default: "Approve one new migration file"
summary: "No product code changed yet. Implementing the design needs a new migration under db/migrations (CO-1), which is a sensitive path in the change limits, so implement stopped before any edit and asks the tech lead (Q-01, blocking)."
---
# Change: HMS-34

## Summary
No product files were edited in this attempt. Implementing the design (C1) needs CO-1, a new migration that widens the appointment.status and appointment_event.event CHECKs to allow STALE (C3). Conventions allow only a new SQL file for this (C2). The change limits list `**/migrations/**` as a sensitive path (C4), so implement stopped before editing and asks the tech lead in Q-01.

The rest of the design is ready to build once Q-01 is answered, and none of it is on a sensitive path:
- CO-2 to CO-5 in the api module.
- CO-6 to CO-8 in the web module.

Building them first would leave code that writes a status the database rejects. That is why no partial change was made.

## Changes
None yet. Planned once Q-01 is answered:
- CO-1: a new migration under db/migrations.
- CO-2: api/src/types.ts.
- CO-3: api/src/repositories/appointmentRepo.ts.
- CO-4: api/src/services/appointmentService.ts.
- CO-5: api/src/server.ts.
- CO-6: web/src/api/types.ts.
- CO-7: web/src/components/StatusBadge.tsx.
- CO-8: web/src/pages/AppointmentDetailPage.tsx.

## Known
- CO-1: it needs a new file under db/migrations (C1 to C4), which is why this step stopped.
- C1: the design's CO-1 is a new migration file.
- C2: conventions allow only new SQL files.
- C3: per A-14, both CHECKs must be widened to allow STALE.
- C4: the change limits mark `**/migrations/**` as sensitive.

## Assumed
None.

## Unknown
- U-1 (blocking): may implement add the new migration file on the sensitive path `**/migrations/**`? See Q-01.

## Open questions
- Q-01 (blocking, tech lead; raises U-1): approve one new migration file `<UTC timestamp>__appointment_stale_status.sql` that drops and re-adds the two CHECKs with STALE. The alternatives are that the tech lead writes the migration, or that the design is reworked. The proposed default is to approve the one file.
