---
schema: ut-result.v1
run_id: run_01M8VCF14RW016D4BGFNMFWNYP
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/impl.md
    sha256: 92a9707bb3d3a40a1904824ba1729fdc2daa6e7d5002331661000ad83564e7e4
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/split.md
    sha256: c330b70a6209ff9d414f6a9ae94c1fd7c158cb738586dddda1b8591d07994f6a
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: ea554e6d56e4beb4506153b650c923c11c3e83c2
    head_sha: 0db618b7d85b35618927c2b731923be878fbc5e3
    diff_sha256: ee79a82ca21cfcbbfef877edceeb4f7e178b521d6a4ba7088c70f742f1791ddf
    files:
      - api/test/doctors-weekdays.test.ts
      - web/src/__tests__/DoctorsPage.test.tsx
      - web/src/__tests__/format.test.ts
claims:
  - id: C1
    text: "API tests use Vitest and `Supertest` against a throwaway PostgreSQL with a fixed clock."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Database tests are skipped without a PostgreSQL harness or `HMS_TEST_DATABASE_URL`."
    cites: ["context/test-strategy.md#database-for-tests"]
  - id: C3
    text: "API tests build their data with `loadFixture` (doctors One Mon–Fri and Two Mon)."
    cites: ["sample-system:api/test/helpers.ts#L26"]
  - id: C4
    text: "The doctor list's existing list tests live in `api/test/doctors-today.test.ts`; the new API tests sit beside them."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/doctors-today.test.ts"]
  - id: C5
    text: "The doctor list page's web tests live in `web/src/__tests__/DoctorsPage.test.tsx`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]
  - id: C6
    text: "The verifier skips `coverage`, so no run reports it."
    cites: ["context/test-strategy.md#gaps"]
  - id: C7
    text: "The change makes GET /api/doctors take the `weekday=1..7` filter and return weekdays per item."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/impl.md#claim:C11"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-19, REQ-20, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26]
known: [S-1, S-2, S-3, S-5, S-6, S-7]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions: []
---
# Unit tests: HMS-28

## Summary
The tests cover the `weekday` filter and the `weekdays` field of GET /api/doctors (C7):
- **API tests** go in a new file, `api/test/doctors-weekdays.test.ts`, written like the HMS-6 list
  tests (C1, C3, C4). They use their own fresh database and fixed clock, and are skipped without
  PostgreSQL, as the strategy says (C2).
- **Doctor list page:** `web/src/__tests__/DoctorsPage.test.tsx` gets a "Works on (HMS-28)" block (C5).
- **Short weekday helper:** `web/src/__tests__/format.test.ts` gets two `weekdayShort` tests.

Each changed function and endpoint has a normal-path test and an error or edge test. The local
type-check and lint passed. No production code changed.

Test counts and coverage are left out: no verifier result is in this step's data. tsl records the
test counts in checks.json when it runs the verifier (H3), and the verifier skips coverage (C6).

## Tests
api/test/doctors-weekdays.test.ts (fixture One and Two, plus doctors Three to Seven; a second fresh
database holds 25 Saturday doctors with two Saturday blocks each and 20 Monday-only doctors):
- HMS-28 REQ-1, REQ-3: Three's blocks were entered Sat, Mon, Wed, Mon and come back as `[1, 3, 6]`. One and Two come back as `[1..5]` and `[1]`. REQ-1, REQ-3; S-1 AC1.
- HMS-28 REQ-3 edge: Four (Sun and Mon) comes back as `[1, 7]`, Sunday after Monday. REQ-3; S-1 AC2.
- HMS-28 REQ-5: Five, with no blocks, has `[]`. REQ-5; S-1 AC3.
- HMS-28 REQ-22: the Inactive Six carries `[2, 4, 6]`. REQ-22; S-1 AC4.
- HMS-28 REQ-10, REQ-15: weekday=6 lists Seven, Six, Three by name (the reverse of creation order) with total 3. REQ-10, REQ-15; S-2 AC3, S-4 AC1.
- HMS-28 REQ-10 edge: Seven has two Saturday blocks and is listed once, with total 1. REQ-10; S-2 AC4.
- HMS-28 REQ-10 edge: weekday=7 lists only Four. REQ-10; S-2 AC5.
- HMS-28 REQ-7 edge: an empty weekday means Any day, total 7. REQ-7; S-2 AC1.
- HMS-28 REQ-11: weekday with search. REQ-11; S-3 AC1.
- HMS-28 REQ-12: weekday with department. REQ-12; S-3 AC2.
- HMS-28 REQ-13: weekday with specialization. REQ-13; S-3 AC3.
- HMS-28 REQ-14: weekday with status, INACTIVE and ACTIVE. REQ-14; S-3 AC4.
- HMS-28 REQ-23: status=ACTIVE without a weekday lists the six Active doctors and not Six. REQ-23; S-3 AC5.
- HMS-28 REQ-24: search by code is unchanged. REQ-24; S-7 AC4.
- HMS-28 REQ-24: with_today rows carry both weekdays and today_count. REQ-24; S-7 AC2.
- HMS-28 REQ-24: the doctor detail gains no weekdays. REQ-24; S-7 AC1.
- HMS-28 REQ-25 error: Funday, 0, 8 and SATURDAY are each a 400 whose only field error is `weekday`, with no items. REQ-25; S-6 AC1.
- HMS-28 REQ-15, REQ-16: page 1 lists Saturday doctors 001 to 020 in name order, each once, with page_size 20 and total 25. REQ-15, REQ-16; S-4 AC2.
- HMS-28 REQ-16, REQ-17: page 2 lists 021 to 025, and the total is 25 doctors, not 50 blocks, so the pager stops at page 2. REQ-16, REQ-17; S-4 AC3.
- HMS-28 REQ-17 edge: without the weekday the total is 47. REQ-17; S-4 AC3.

web/src/__tests__/DoctorsPage.test.tsx:
- HMS-6 REQ-1, REQ-11, HMS-28 REQ-6 (updated in impl): the headers end Status, Works on, Today. REQ-6; S-1 AC5.
- HMS-28 REQ-1..REQ-4: [1, 3, 6] shows "Mon, Wed, Sat". REQ-1, REQ-2, REQ-3, REQ-4; S-1 AC1.
- HMS-28 REQ-3 edge: [1, 7] shows "Mon, Sun". REQ-3; S-1 AC2.
- HMS-28 REQ-5: [] shows "No availability". REQ-5; S-1 AC3.
- HMS-28 REQ-22: an Inactive doctor shows "Tue, Thu". REQ-22; S-1 AC4.
- HMS-28 REQ-7, REQ-8, REQ-9: the filter defaults to Any day, offers Any day and Monday to Sunday (values 1 to 7), and the first request has no weekday. REQ-7, REQ-8, REQ-9; S-2 AC1, S-2 AC2.
- HMS-28 REQ-10, REQ-19: choosing Saturday from page 2 requests weekday=6 and page=1 and keeps Saturday selected. REQ-10, REQ-19; S-5 AC1, S-5 AC4.
- HMS-28 REQ-21: opening ?departmentId=1&weekday=6 requests both filters and selects Saturday. REQ-21; S-5 AC3.
- HMS-28 REQ-20: going back from a doctor's page restores weekday=6. REQ-20; S-5 AC2.
- HMS-28 REQ-26 error: a 400 for weekday=Funday shows the error banner and no table. REQ-26; S-6 AC2.
- HMS-28 REQ-24: with Saturday chosen, a row still shows code, name, specialization, department, ₹1,500.00 and Active, and Today still shows 2 and links to doctorId=3. REQ-24; S-7 AC1, S-7 AC2.
- HMS-28 REQ-24 edge: weekday=7 with no matches shows "No doctors match." and only the header row. REQ-24; S-7 AC5.
- HMS-6 REQ-6, REQ-7 (existing): with no weekday chosen, Today shows 3 and links to that doctor's appointments today. REQ-24; S-7 AC3.

web/src/__tests__/format.test.ts:
- HMS-28 REQ-2: weekdayShort maps 1 to 7 to Mon to Sun. REQ-2; S-1 AC1.
- HMS-28 REQ-2 edge: 0 and 8 give no weekday name ("Day"). REQ-2; S-1 AC2.

## Known
- S-1: covered by the API weekdays tests and the web column tests.
- S-2: covered by the API filter tests and the web filter test.
- S-3: covered by the API tests that combine the weekday with each filter.
- S-5: covered by the web tests for the address, going back and the copied link.
- S-6: covered by the API 400 test and the web error test.
- S-7: covered by the web cell, Today and empty-list tests and the API search and detail tests.

## Assumed
None.

## Unknown
- U-1 (non-blocking): S-4 AC4 and REQ-18 (the HMS-41 "N doctors" count line) cannot be tested here.
  That count line is not in this code; the change says so under S-4. The API total it would read is
  tested: 25, not 50 or 45 (S-4 AC3). A test belongs with HMS-41 once it is on main. S-4 AC1 to AC3
  are covered above.

Note on S-5 AC4 (its "45 doctors" value): the web test starts on page=2 and checks that choosing
Saturday requests page=1. How many doctors exist does not change whether the page number resets, so
the test does not seed 45 doctors.

## Open questions
None.
