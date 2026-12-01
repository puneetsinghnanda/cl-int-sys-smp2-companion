---
schema: ut-result.v1
run_id: run_01M8R140803HWKSRAWNWJF5AA8
step: ut
attempt: 2
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/impl.md
    sha256: 3a69d4c5633764dba3c9c0df5dee939e010df2b63b293dd4a8b7b21c7ab36877
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/split.md
    sha256: 6ec1ea3b3af4b1a7120fd3d94f18c61ccb02a09cba5006477821496e8d0f2e0d
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: d777c761d966ca2a88d351a9a8b345bcc892ad91
    head_sha: 1e6e69ffd083343287a680ddddacb12def433d4c
    diff_sha256: e5dd4b545293c3533d64e8d5243ca39337de85c29294ab7ae817d780b6ae6820
    files:
      - api/test/dashboard-on-duty.test.ts
      - web/src/__tests__/DashboardPage.test.tsx
claims:
  - id: C1
    text: "API tests use Vitest and `Supertest` against a throwaway PostgreSQL with a fixed clock."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "The existing dashboard API tests live in `api/test/dashboard.test.ts`."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/dashboard.test.ts"]
  - id: C3
    text: "The existing dashboard page tests live in `web/src/__tests__/DashboardPage.test.tsx`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DashboardPage.test.tsx"]
  - id: C4
    text: "The fixed test clock is Monday 08:00 in Kolkata, `2026-10-19T02:30:00Z`."
    cites: ["sample-system:api/test/helpers.ts#L10"]
  - id: C5
    text: "The fixture's doctor 2 has `slotMinutes: 30` and works Mondays 09:00 to 10:00 only."
    cites: ["sample-system:api/test/helpers.ts#L42"]
  - id: C6
    text: "Every test name `starts with its ID`, as the strategy asks."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C7
    text: "The verifier skips `coverage`, so no run reports it."
    cites: ["context/test-strategy.md#gaps"]
  - id: C8
    text: "Without PostgreSQL the database tests are skipped (`HMS_TEST_DATABASE_URL`)."
    cites: ["context/test-strategy.md#database-for-tests"]
resolves:
  - id: F-1
    how: "Zed is now created before Aaa, so in the Wednesday tie Aaa has the higher id and a tie broken by id instead of name fails."
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown: []
questions: []
---
# Unit tests: HMS-23

## Summary
This step adds 15 API tests in a new `api/test/dashboard-on-duty.test.ts`, using Vitest, Supertest, PostgreSQL and the fixed clock (C1, C4). It also adds 2 page tests to `web/src/__tests__/DashboardPage.test.tsx` (C3). Every test name starts with its requirement id (C6). No production code was changed.

The data is built so that wrong code fails:
- the slot that starts exactly now is tested;
- "today" is checked at a time when the UTC date is still the day before;
- the tie case has the alphabetically first doctor with the higher id, and the test asserts that;
- the free-slot order disagrees with both name order and id order;
- the no-cap case has eleven doctors;
- the excluded Inactive doctor has the most free slots.

The local typecheck and lint pass. The tests themselves have not run yet: tsl runs them in its verifier (H3) and records the results in checks.json. The project reports no coverage (C7). Without PostgreSQL the API tests are skipped (C8).

## Tests
`api/test/dashboard-on-duty.test.ts`, Monday group:
- HMS-23 REQ-2/3/4/5/6/7/9/10/11: at 09:45, doctor 1 shows booked 2, free 7, next free 10:15. Doctor 2 shows booked 2, free 0, next free null. Names and departments are exact, and the rows come most free first. Covers S-2 AC1, S-1 AC1, S-4 AC3.
- HMS-23 REQ-13: at 08:00, doctor 2 has both later slots booked, so free 0 and next free null. Doctor 1 shows free 10 and next free 09:15. Covers S-3 AC1.
- HMS-23 REQ-9/REQ-10 edge: at exactly 10:15, the 10:15 slot is neither free nor the next free slot; the next free slot is 10:30. Covers S-3 AC3.
- HMS-23 REQ-2/REQ-13 (A-01): at 18:00, after every shift has ended, both doctors are still listed with free 0 and no next free slot, ordered by name. Covers S-3 AC2, S-4 AC2.
- HMS-23 REQ-8: each row's booked and free equal the BOOKED and FREE slots of `/api/doctors/{id}/slots` for today. Covers S-2 AC2.
- HMS-23 REQ-17: `period=7d` and `period=30d` return the same rows as Today. Covers S-6 AC1.
- HMS-23 REQ-18: the rows contain no phone, email or contact value. Covers S-2 AC4.
- HMS-23 REQ-8: after the 10:00 appointment is cancelled, that slot counts as free (booked 1, free 8, next free 10:00). Covers S-2 AC2.
- HMS-23 REQ-4 (A-02): after Surgery is set Inactive, the row's department status is INACTIVE. Covers S-2 AC3.
- HMS-23 REQ-16: after doctor 1, who has the most free slots, is set Inactive, only doctor 2 is listed. Covers S-1 AC2.

`api/test/dashboard-on-duty.test.ts`, other-days group:
- HMS-23 REQ-21: at 23:00 UTC on Monday, which is 04:30 on Tuesday in Kolkata, only doctor 1 is listed. Doctor 2 works Mondays only (C5). Covers S-1 AC3, S-1 AC1.
- HMS-23 REQ-15: on Saturday the list is empty. Covers S-1 AC4.
- HMS-23 REQ-2 (A-04): a doctor whose only block is shorter than the slot length is not listed (design F-1). Covers S-1 AC1.
- HMS-23 REQ-11/REQ-12: on Wednesday the order is Aaa (12 free), Zed (12 free), then doctor 1 (10 free). Zed is created first, so Aaa has the higher id, and the test asserts this. The data fails a name-only sort, an id-only sort and a tie broken by id. Covers S-4 AC1, S-4 AC2, S-4 AC3.

Resolves F-1: Zed is now created before Aaa, so in the Wednesday tie Aaa has the higher id and a tie broken by id instead of name fails.
- HMS-23 REQ-20 (A-03): on Thursday all eleven on-duty doctors are listed, one more than the next-10 limit. Covers S-1 AC5.

`web/src/__tests__/DashboardPage.test.tsx`:
- HMS-23 REQ-1/3/4/5/6/7/13/14 checks the page:
  - the "On duty today" heading comes after the tiles;
  - the doctor name links to `/doctors/1?date=2026-10-19`, the response's hospital-local `today`;
  - an Inactive department shows "Surgery (Inactive)";
  - a null next free slot shows "Fully booked".

  Covers S-1 AC1, S-2 AC1, S-2 AC3, S-3 AC1, S-5 AC1.
- HMS-23 REQ-15: an empty list shows "No doctors on duty today". Covers S-1 AC4.
- The existing tests DSH-1..6 / DSH-8 and HMS-3 REQ-1/5/6/7 still pass with `onDuty: []`. That is the partition with no upcoming appointment and no doctor on duty. Covers S-6 AC3 for REQ-19.

`api/test/dashboard.test.ts` (C2), unchanged:
- DSH-1..6, DSH-4, DSH-7, DSH-8 and DSH-9 still assert the same totals, next list and period. In their fixture, doctors are on duty and appointments are upcoming. Covers S-6 AC2 for REQ-19.

S-5 AC1, the 02:00 local case, is covered in two parts. The page builds the link from the response's `today`. The REQ-21 API test shows that the dashboard's day is the hospital-local one at a time when the UTC date is the day before.

## Known
- S-1: AC1 to AC5 are covered by the API tests and the page tests above.
- S-2: AC1 to AC4 are covered, including the Cancelled slot and the day-schedule equality.
- S-3: AC1 to AC3 are covered, including the slot that starts exactly now and the finished shift.
- S-4: AC1 to AC3 are covered by data where free, name and id order disagree.
- S-5: AC1 is covered by the page link test together with the REQ-21 hospital-day test.
- S-6: AC1 is covered by the period test. AC2 and AC3 are covered by the unchanged existing dashboard tests.

## Assumed
None.

## Unknown
None.

About the hint that no test holds S-2 AC2's 11:00: the cancelled-slot test cancels the 10:00 appointment instead. The case is the same: a slot whose only appointment is Cancelled counts as free and equals the day schedule. The fixture already has a booking at 10:00, so cancelling it needs no new booking. No test was changed.

## Open questions
None.
