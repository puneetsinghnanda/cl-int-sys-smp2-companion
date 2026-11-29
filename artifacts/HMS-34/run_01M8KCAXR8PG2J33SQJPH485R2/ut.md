---
schema: ut-result.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: ut
attempt: 1
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/impl.md
    sha256: 2b0ee882b49c5eca1c3b41f8e95a36c45eb4aa42d65f5b1de983717278bf534f
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/split.md
    sha256: 887c542df0a1bd3b9a134adcf43488a606d20d6ad25c00b5c25b9e7de35a5422
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 9233a6a0577137b70301ef151ceabd660fe01d0c
    head_sha: 407006aba0f5bd57d413285fcdbd2217fcd91dff
    diff_sha256: 11cf22f1f48dff1426cfb4a4861e31af7ecdeed91d1cb26064fb8b743b5ffe19
    files:
      - api/test/appointments-stale.test.ts
      - web/src/__tests__/AppointmentDetailPage.test.tsx
claims:
  - id: C1
    text: "API tests use `Vitest` and Supertest against a throwaway PostgreSQL 16 with a fixed clock."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Every test name starts with its requirement ID, as the `Requirement IDs` rule asks."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C3
    text: "Existing appointment API tests live in `api/test/appointments.test.ts`."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/appointments.test.ts"]
  - id: C4
    text: "Database tests are skipped without a PostgreSQL 16 binary or `HMS_TEST_DATABASE_URL`."
    cites: ["context/test-strategy.md#database-for-tests"]
  - id: C5
    text: "The verifier skips `coverage`, so no run reports it."
    cites: ["context/test-strategy.md#gaps"]
  - id: C6
    text: "The 24h window is measured from the start: `24h after start`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01"]
  - id: C7
    text: "A rescheduled Stale appointment becomes `Scheduled again`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-09"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-10, REQ-11, REQ-12]
known: [S-1, S-2, S-3, S-4, S-5]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions: []
---
# Unit tests: HMS-34

## Summary
I added a new API test file, `api/test/appointments-stale.test.ts`. It uses Vitest and Supertest on a fresh database per test with a fixed clock (C1), and it is named and placed next to `api/test/appointments.test.ts` (C3). Each test runs `AppointmentService.markStale(now)` at chosen instants. The tests cover:
- the 24h-after-start boundary on both sides (C6), across local midnight and with a UTC date different from the local date;
- that closed appointments are never marked;
- that a reschedule is judged against the new start;
- every action on a Stale appointment, including the refusals (C7).

I also added a new web test file, `web/src/__tests__/AppointmentDetailPage.test.tsx`. It covers the "Stale" badge, the actions offered on a Stale appointment, the "Marked stale" history line, and that a Completed appointment stays closed. Every test name starts with its requirement id (C2).

Local type-check and lint passed. I did not run the tests here, and no verifier result is in this step's data, so this artifact reports no test counts or coverage. tsl records them in checks.json when it runs the verifier (H3). Coverage is skipped by the verifier in this project anyway (C5). Database tests skip when no PostgreSQL is available (C4).

## Tests
`api/test/appointments-stale.test.ts`:
- REQ-1/REQ-2: an appointment starting 02:00 local on 11 Nov (20:30 UTC on 10 Nov) is Stale when the job runs at 02:01 local on 12 Nov. Covers S-1 AC1.
- REQ-2 edge: at 00:00 and 01:59 local on 12 Nov it is still Scheduled, and at 02:00 it is Stale. Covers S-1 AC2.
- REQ-8: one STALE event with actor system, even after a second run. updated_by is system and updated_at is the job's now. Covers S-1 AC3.
- REQ-2 edge: a future Scheduled appointment stays Scheduled with no event. Covers S-1 AC4.
- REQ-6: the job's result is stored and listable with `status=STALE`. Only the stale one is listed; a future one is not.
- REQ-3/REQ-5: an appointment marked Completed, No-show or Cancelled at 06:00 local keeps that status, with no STALE event. One case per status. Covers S-2 AC1, S-2 AC2 and S-2 AC3.
- REQ-4/REQ-10: rescheduled within 24h to 10:00 local on 16 Nov (a Monday, inside doctor 1's availability), it stays Scheduled at 02:01 on 12 Nov and at 09:59 on 17 Nov, and is Stale at 10:01 on 17 Nov. Covers S-3 AC1, S-3 AC2 and S-3 AC3.
- REQ-7: a Stale appointment can be marked Completed. Covers S-4 AC1.
- REQ-7: a Stale appointment can be marked No-show. Covers S-4 AC2.
- REQ-7: a Stale appointment can be cancelled with a reason, which is stored. Covers S-4 AC3.
- REQ-7 error: cancelling without a reason gives 400, and it stays Stale. Covers S-4 AC4.
- REQ-11: rescheduling to a free future slot makes it Scheduled at the new time. Covers S-5 AC1.
- REQ-12 error: the doctor's slot is held by another Scheduled appointment, so the result is 409 and it stays Stale at its old time. Covers S-5 AC2.
- REQ-12 error: the new time overlaps the patient's Scheduled appointment with another doctor, so the result is 409 and it stays Stale. Covers S-5 AC3.
- REQ-12 error: a past slot or a slot outside availability gives 400, and it stays Stale. Covers S-5 AC4.

`web/src/__tests__/AppointmentDetailPage.test.tsx`:
- REQ-1: STATUS_LABEL and StatusBadge show STALE as "Stale". Covers the badge side of S-1 AC1.
- REQ-7: a Stale appointment shows Reschedule, Cancel, Mark completed and Mark no-show, and no "closed" note. Covers the UI side of S-4 AC1, S-4 AC2, S-4 AC3 and S-5 AC1.
- REQ-8: the history shows "Marked stale" by system. Covers the UI side of S-1 AC3.
- REQ-7 edge: a Completed appointment is still closed, with no actions.

## Known
- S-1: S-1 AC1 to AC4 are tested at the instants the ACs name.
- S-2: S-2 AC1 to AC3 are tested, one case per status.
- S-3: S-3 AC1 to AC3 are tested. The new start is 16 Nov 10:00 instead of the AC's 15 Nov, because 15 November 2026 is a Sunday, outside doctor 1's availability. The boundaries are the same: 09:59 and 10:01 on the next day.
- S-4: S-4 AC1 to AC4 are tested.
- S-5: S-5 AC1 to AC4 are tested.

## Assumed
None.

## Unknown
- U-1 (non-blocking): REQ-9 and S-6 AC1 (the glossary defines Stale) cannot be unit-tested. The entry goes in context/glossary.md in the companion repo, and its owner adds it outside the product change, per the design. Should the owner confirm the entry when updating the context?

## Open questions
None. U-1 is non-blocking and is for the context owner.
