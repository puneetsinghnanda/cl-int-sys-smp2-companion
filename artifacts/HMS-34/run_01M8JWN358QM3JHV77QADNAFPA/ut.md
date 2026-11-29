---
schema: ut-result.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
step: ut
attempt: 1
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/impl.md
    sha256: d4950ff2886f01d504f115f14e00741b95a9d1f19f1939fb9655903c8ef4b0d8
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/split.md
    sha256: 763a29e3381fe52dfa0f12c6433e5e8610ec7e7f3f0398d5ca917395c6d37d5a
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "API tests use `Vitest and Supertest` against a throwaway PostgreSQL 16 with a fixed clock; web tests use Vitest with jsdom and Testing Library."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Every requirement has a test whose name `starts with its ID`, so each new test title starts with HMS-34 and its REQ id."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C3
    text: "Database tests are skipped without PostgreSQL 16 binaries or `HMS_TEST_DATABASE_URL`."
    cites: ["context/test-strategy.md#database-for-tests"]
  - id: C4
    text: "`The verifier skips coverage`, so this step reports no coverage."
    cites: ["context/test-strategy.md#gaps"]
  - id: C5
    text: "The existing appointment API tests live in `api/test/appointments.test.ts`; the new Stale tests sit next to it in their own file, as the HMS-3 and HMS-7 tests do."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/appointments.test.ts"]
  - id: C6
    text: "Each API test file gets its own database from `freshDatabase`, copied from the migrated template."
    cites: ["sample-system:db/testing/test-db.ts#L18"]
  - id: C7
    text: "The test fixture gives doctor 1 slots `Mon–Fri 09:00–12:00`, so 10:00 local on Wednesday 10 March and Friday 12 March 2027 are bookable slots."
    cites: ["sample-system:api/test/helpers.ts#L23"]
  - id: C8
    text: "`sweepStale` takes an optional now and computes the cutoff as now minus DAY_MS."
    cites: ["sample-system:api/src/services/appointmentService.ts#L139"]
  - id: C9
    text: "markStale changes only rows matching `status = 'SCHEDULED' AND starts_at <= $1`, so it keys on the start, not the end."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L173"]
  - id: C10
    text: "The sweep records changes as `SYSTEM_ACTOR = 'system'`."
    cites: ["sample-system:api/src/services/appointmentService.ts#L17"]
  - id: C11
    text: "The change guard lets an appointment through when `current.status !== 'STALE'` is false, so staff actions work on Stale rows."
    cites: ["sample-system:api/src/services/appointmentService.ts#L151"]
  - id: C12
    text: "`a moved Stale appointment is Scheduled again`: move sets the status SCHEDULED."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L155"]
  - id: C13
    text: "The event time column is `DEFAULT now()`, so the STALE event takes the database time when the sweep ran."
    cites: ["sample-system:db/migrations/20261016T090300__create_appointments.sql#L40"]
  - id: C14
    text: "The new migration widens the status CHECK to `'NO_SHOW', 'STALE'`."
    cites: ["sample-system:db/migrations/20261129T060000__appointment_stale_status.sql#L5"]
  - id: C15
    text: "The web status label for STALE is `STALE: 'Stale'`."
    cites: ["sample-system:web/src/lib/format.ts#L41"]
  - id: C16
    text: "The appointment page labels the STALE event `Marked stale`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L19"]
  - id: C17
    text: "The appointment page shows its actions when `a.status === 'STALE'` as well as for Scheduled."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L46"]
  - id: C18
    text: "The sweep runs once at start and then every `60 * MINUTE` from module-level code in server.ts, which exports nothing."
    cites: ["sample-system:api/src/server.ts#L8"]
  - id: C19
    text: "The user chose `24h after start` as the Stale moment."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: C20
    text: "The user decided a Stale appointment is `Fully changeable`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: C21
    text: "The user confirmed only Scheduled appointments become Stale (`Yes, confirm`)."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-03"]
  - id: C22
    text: "The Stale change is recorded with the actor `system`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
  - id: C23
    text: "The Stale history event value is `STALE`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-07"]
  - id: C24
    text: "The STALE event time is `When the sweep ran`, not the 24h deadline."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-08"]
  - id: C25
    text: "The sweep interval is `Every hour, fixed` as a constant in code."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-10"]
  - id: C26
    text: "The db workspace already has a test that `migrations are already applied and re-running them is a no-op`, which runs the new migration."
    cites: ["context/generated/test-layout.json#test:sample-system:db/test/seed.test.ts"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [TP-1, TP-2, TP-3, TP-4, TP-5]
assumed: [TP-6, TP-7]
unknown:
  - {id: U-1, blocking: false}
  - {id: U-2, blocking: false}
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: "The hourly Stale timer in api/src/server.ts runs at module load and exports nothing, so no unit test can check the interval, the start-up run or clearInterval on shutdown. Should a later change extract it into a small exported function (for example startStaleSweep(service, intervalMs)) so it can be tested with fake timers?"
    why: "A-10 fixed the interval at one hour; today only a code review checks that the constant is 60 * MINUTE."
    evidence: ["sample-system:api/src/server.ts#L8", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-10"]
    options: ["Extract and test in a follow-up ticket", "Leave as is; review covers it"]
    default: "Leave as is; review covers it"
code:
  - repo: sample-system
    base_sha: 547341735b363da8bc2006c83903dc40eb9c6e7c
    head_sha: 4106f5586cd5ccea820d06fe18cdac9a142d04e6
    diff_sha256: 9dafdeab32f1a7d94b88e1ec2ced057beec20d205c67a8df35258d67738d56f4
    files:
      - api/test/appointments-stale.test.ts
      - web/src/__tests__/AppointmentDetailPage.test.tsx
      - web/src/__tests__/format.test.ts
---
# Unit tests: HMS-34

## Summary
These tests check the Stale status. The API tests cover the 24h-after-start window (C8, C9, C19) and that only Scheduled appointments change (C21). They check the system actor and the STALE history event (C10, C22, C23), the event time (C13, C24), the staff actions on a Stale appointment (C11, C20) and the list filter. The web tests cover the Stale label, the actions and the history line (C15 to C17). The tests follow the strategy's layers and naming (C1, C2). Each API test file gets its own fresh database (C6), and the fixture slots come from C7.

One test file is new for the API and one for the web. One existing web test file is extended. Production code is unchanged. Local type-check and lint pass. I did not run the tests here. tsl records tests and coverage in checks.json when it runs the verifier (H3). The project reports no coverage (C4), and database tests are skipped where no PostgreSQL is present (C3).

## Tests
api/test/appointments-stale.test.ts (new, next to the existing appointment tests, C5). Block "Stale sweep window": one appointment from 01:00 to 02:00 local on 10 March 2027, plus 10:00 appointments that are Cancelled, No-show and Scheduled.
- HMS-34 REQ-2 edge: at 00:59 local on 11 March (19:29 UTC) the sweep marks nothing and the appointment is still Scheduled. REQ-2, S-1 AC2.
- HMS-34 REQ-1/REQ-2: at 01:01 local on 11 March (19:31 UTC) exactly one appointment becomes Stale. This is before 24h after its end, so code that used the end time or "end of next local day" would fail. The 10:00 appointments stay Scheduled. REQ-1, REQ-2, S-1 AC1.
- HMS-34 REQ-3/REQ-4: staff complete one appointment and reschedule another (to 10:00 local on 12 March) at 09:00 local on 11 March. At 11:00 neither is Stale, and the moved one shows the new start. Without the staff action, both would be past their cutoff at 11:00. REQ-3, REQ-4, S-2 AC1, S-2 AC2.
- HMS-34 REQ-5: at 11:00 local on 11 March, the Cancelled appointment is still Cancelled and the No-show is still No-show (A-03). REQ-5, S-1 AC3, S-1 AC4.
- HMS-34 REQ-7 edge: a second sweep changes nothing, and there is still only one STALE event. REQ-7.
- HMS-34 REQ-1: the list filter status=STALE returns exactly the Stale appointment, and an unknown status is still rejected with 400. REQ-1.

Same file, block "changing a Stale appointment": four Scheduled appointments on 10 March, all made Stale by one sweep at 12:00 local on 11 March.
- HMS-34 REQ-7/REQ-8: the sweep marks 4 appointments. The latest history event is STALE with actor `system`, and the appointment's updated_by is system (read from the table). REQ-7, REQ-8, S-4 AC1.
- HMS-34 REQ-7 (A-08): the STALE event time is the moment the sweep ran (between the wall-clock reads around the sweep, within 60 s), not start + 24h. This test fails if the code had used the other option, "The 24h deadline". REQ-7, S-4 AC1.
- HMS-34 REQ-6/REQ-8: staff mark a Stale appointment Completed. The last two history events are STALE by system, then COMPLETED by staff. REQ-6, REQ-8, S-3 AC1, S-4 AC2.
- HMS-34 REQ-6 error: once Completed, the former Stale appointment refuses a reschedule with 409. REQ-6.
- HMS-34 REQ-6: staff mark a Stale appointment No-show. REQ-6, S-3 AC2.
- HMS-34 REQ-6: cancelling a Stale appointment without a reason gets 400. With a reason it is Cancelled and the reason is stored. REQ-6, S-3 AC3.
- HMS-34 REQ-6: a reschedule of a Stale appointment to a past slot gets 400. A reschedule to the free slot at 10:00 local on 12 March is accepted, shows the new start, logs RESCHEDULED by staff and leaves the appointment Scheduled, so a new sweep marks nothing. REQ-6, S-3 AC4.

web/src/__tests__/AppointmentDetailPage.test.tsx (new; no web test covered this page before):
- HMS-34 REQ-1: a Stale appointment's badge reads "Stale". REQ-1.
- HMS-34 REQ-6: Reschedule, Cancel appointment, Mark completed and Mark no-show are all shown and enabled for a Stale appointment, with no "closed" notice. REQ-6, S-3 AC1, S-3 AC2, S-3 AC3, S-3 AC4.
- HMS-34 REQ-7/REQ-8: the last history line reads "Marked stale" and ends "by system". REQ-7, REQ-8, S-4 AC1.
- HMS-34 REQ-6 edge: a Completed appointment is still closed and shows no actions. REQ-6.

web/src/__tests__/format.test.ts (extended):
- HMS-34 REQ-1: STATUS_LABEL maps STALE to "Stale" and keeps the four other labels. REQ-1.

The existing db test for re-running migrations (C26) runs the new migration (C14). Every new API test that writes STALE also fails if that migration is wrong.

## Known
- TP-1: the sweep window tests use the times from S-1 AC1 and AC2, one minute either side of 24h after start (C8, C9, C19).
- TP-2: tests of only-Scheduled scope and of completed or rescheduled appointments cover S-1 AC3, S-1 AC4, S-2 AC1 and S-2 AC2 (C21).
- TP-3: tests of the staff actions on a Stale appointment cover S-3 AC1 to AC4, plus one error path for each action (C11, C20).
- TP-4: history and actor tests cover S-4 AC1 and AC2 with the actor `system`, the event STALE and the sweep-time timestamp (C10, C13, C22 to C24).
- TP-5: the web tests cover the label, the actions and the history line (C15 to C17).

## Assumed
- TP-6: the S-3 AC4 test checks that a rescheduled Stale appointment is Scheduled again. Basis: the code sets SCHEDULED on move (C12). The stories still list this status as open (stories U-2). If the product owner decides otherwise, this one check must change.
- TP-7: the A-08 test assumes the test database's clock is within 60 s of the test process's clock. Basis: the event time is the database's now() (C13), and the harness starts PostgreSQL on the same machine (C3).

## Unknown
- U-1 (non-blocking): the hourly timer in api/src/server.ts (start-up run, the fixed `60 * MINUTE` interval from A-10, clearInterval on shutdown) runs at module load and cannot be unit-tested without a production change (C18, C25). This step does not change production code. See Q-01.
- U-2 (non-blocking): the migration assumes Postgres's default CHECK names (impl CO-1). The verifier (H3) confirms this when it runs the migrations on the test template (C14, C26). No question is needed.

## Open questions
- Q-01 (non-blocking, tech lead): should a follow-up extract the Stale timer from api/src/server.ts into an exported function so its hourly interval and shutdown can be tested? Default: leave it as is; code review covers it.
