---
schema: ut-result.v1
run_id: run_01M8NZ74V8E66NN70SMKSBDNPJ
step: ut
attempt: 2
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/impl.md
    sha256: ee67c9415a048d75084412d4dd41c9a1ee34d88bc8edc034b4f9620eebb85f0e
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/split.md
    sha256: 1452d00be19811f158a5b0c8387393ab8a31fdd643e0200b2921ae91bf990921
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: b059ede9cf977453fb86180c16d63ffaa837902f
    head_sha: c5ea1a383057f87ec45de0b48d74d3dfbf19e6a5
    diff_sha256: 4bab3738a44d60238e66edcc73aa4d7b4f0bd171d147fa9016aaa4311f9aabb5
    files:
      - api/test/doctors-works-on.test.ts
      - web/src/__tests__/DoctorsPage.test.tsx
      - web/src/__tests__/format.test.ts
claims:
  - id: C1
    text: "API tests use `Vitest` and Supertest against a throwaway PostgreSQL; web tests use Vitest with jsdom and Testing Library."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Without PostgreSQL binaries or `HMS_TEST_DATABASE_URL` the database tests are skipped."
    cites: ["context/test-strategy.md#database-for-tests"]
  - id: C3
    text: "The verifier skips `coverage`, so no run reports it."
    cites: ["context/test-strategy.md#gaps"]
  - id: C4
    text: "Every requirement has a test whose name starts with its ID (`DOC-1`, APT-4, ...)."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C5
    text: "The new API tests follow the existing list tests, which use `freshDatabase` and pgAvailable."
    cites: ["sample-system:api/test/doctors-today.test.ts#L4"]
  - id: C6
    text: "The doctor list page already has a web test file, `web/src/__tests__/DoctorsPage.test.tsx`."
    cites: ["context/generated/test-layout.json#L366"]
  - id: C7
    text: "The web formatting helpers already have a test file, `web/src/__tests__/format.test.ts`."
    cites: ["context/generated/test-layout.json#L417"]
  - id: C8
    text: "The change takes the `weekday` filter as ISO 1..7 and returns weekdays on with_today rows."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/impl.md#claim:C1"]
  - id: C9
    text: "The label helper under test is `worksOnLabel`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/impl.md#claim:C4"]
  - id: C10
    text: "The today count stays covered by the existing HMS-6 tests, such as `HMS-6 REQ-2` (count by the hospital-zone date)."
    cites: ["sample-system:api/test/doctors-today.test.ts#L35"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [S-1, S-2, S-3, S-4, S-5]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "The S-5 AC2 API test now books Asha (Monday and Saturday) today and asserts her Today count is 1 under weekday=6 while the others stay 0."
  - id: F-2
    how: "A new web test asserts the Code to Status cell values and the name link of a row after the Works on column was added."
---
# Unit tests: HMS-28

## Summary
The tests cover the HMS-28 change at both layers the test strategy names (C1).
- **API** (Vitest and Supertest against a throwaway PostgreSQL): a new file,
  api/test/doctors-works-on.test.ts. It has an invented nine-doctor fixture for the column data and
  the filter, and a 42-doctor fixture for the page-2 boundary.
- **Web** (Vitest and Testing Library): new cases in the existing DoctorsPage and format test files
  (C6, C7).

Every test name starts with its requirement id (C4). Each changed function gets a normal path and an
error or edge path:
- `DoctorRepo.list` and `weekdaysByDoctor`: matching, excluded and empty cases.
- `DoctorService.list`: valid and invalid `weekday` values.
- `worksOnLabel`: ordered, duplicate, empty and out-of-range input.
- DoctorsPage: the filter, the column, the address, and both kinds of error banner.

Typecheck and lint pass locally. The tests have not been run here: tsl runs them in the verifier
(H3) and records the results in checks.json. No coverage is reported, because the verifier skips it
(C3). The API tests skip where no PostgreSQL is available (C2).

## Tests
api/test/doctors-works-on.test.ts (new):
- HMS-28 REQ-1, REQ-2, REQ-4: with_today rows carry distinct ascending weekdays: Asha, entered Sat, Mon, Wed, gives [1, 3, 6]; two Tuesday blocks and a Sunday give [2, 7]; no blocks give []. Covers S-1 AC1, S-1 AC2, S-1 AC3.
- HMS-28 REQ-19: Inactive doctors carry their weekdays (Dev [5], Friday). Covers S-1 AC4.
- HMS-28 REQ-8: weekday=6 lists exactly Asha, Farah, Lata and Meera. Farah, with two Saturday blocks, appears once and total is 4; Gopal (Friday and Sunday) and Chetan (no blocks) are excluded. Covers S-2 AC3.
- HMS-28 REQ-9: the Monday 00:30 block (Sunday 19:00 UTC) is listed under weekday=1 and not under weekday=7. Covers S-2 AC4.
- HMS-28 REQ-6: an empty weekday means Any day and lists all nine, including Chetan. Covers S-2 AC1, S-2 AC5.
- HMS-28 REQ-10: q=ar matches Farah and Hari; with weekday=6 only Farah is listed. Covers S-3 AC1.
- HMS-28 REQ-11: department X, specialization P and weekday=6 list Asha and Farah, not Lata. Covers S-3 AC2.
- HMS-28 REQ-20: weekday=6 with status ACTIVE lists three doctors; with INACTIVE only Meera. Covers S-3 AC3.
- HMS-28 REQ-18: weekday values 0, 8, Sat, 1.5 and 6,7 each get a 400 VALIDATION with fields.weekday "must be one of 1, 2, 3, 4, 5, 6, 7". Covers S-4 AC4.
- HMS-28 REQ-21: without with_today the rows have no weekdays or today_count, and the doctor detail has no weekdays. Covers S-5 AC3.
- HMS-28 REQ-21: at Any day, search by code (D-nnnn) and by part of the name finds Chetan, who has no availability. Covers S-5 AC4.
- HMS-28 REQ-21: at Any day, the department, specialization and status filters list the same doctors as before (Chetan included, Meera only under Inactive). Covers S-5 AC5.
- HMS-28 REQ-21: Asha works Monday and Saturday; with a Scheduled appointment today (Monday 09:00 on the fixed clock), weekday=6 shows her today_count as 1 while Farah, Lata and Meera show 0. Covers S-5 AC2.
- HMS-28 REQ-12, REQ-13, REQ-14 (42-doctor fixture, created in reverse name order): 21 Saturday doctors and 21 Monday-only doctors, unfiltered total 42. weekday=6 gives page 1 with 20 doctors in name order and total 21, page 2 with only the 21st (041), and page 3 empty. Doctor 001 has two Saturday blocks and is counted once. Covers S-3 AC4, S-3 AC5.

web/src/__tests__/format.test.ts (extended):
- HMS-28 REQ-2, REQ-3: [6, 1, 3] gives "Mon, Wed, Sat"; all seven days give Mon to Sun. Covers S-1 AC1.
- HMS-28 REQ-2: [7, 2, 2] gives "Tue, Sun"; [5] gives "Fri". Covers S-1 AC2, S-1 AC4.
- HMS-28 REQ-4: [] gives "No availability". Covers S-1 AC3.
- HMS-28 REQ-2: numbers outside 1..7 are ignored. Edge path of worksOnLabel.

web/src/__tests__/DoctorsPage.test.tsx (extended):
- HMS-6 REQ-1, REQ-11, HMS-28 REQ-5 (existing test, updated in impl): the headers read Code, Name, Specialization, Department, Fee, Status, Works on, Today. Covers S-1 AC5, S-5 AC3.
- HMS-28 REQ-1, REQ-3: the Works on cell shows "Mon, Wed". Covers S-1 AC1.
- HMS-28 REQ-4: a doctor without availability shows "No availability". Covers S-1 AC3.
- HMS-28 REQ-6, REQ-7: the select defaults to Any day, offers Monday to Sunday (values 1 to 7), and the first request has no weekday. Covers S-2 AC1, S-2 AC2.
- HMS-28 REQ-8, REQ-15: choosing Saturday requests weekday=6 and puts it in the address. Covers S-4 AC1.
- HMS-28 REQ-15: choosing Any day again removes the weekday from the address and the request. Covers S-2 AC5, S-4 AC1.
- HMS-28 REQ-15: changing the weekday drops page=2. Edge path of the filter.
- HMS-28 REQ-16: Back returns to ?departmentId=1 with Any day, and Forward restores Saturday. Covers S-4 AC2.
- HMS-28 REQ-17: a copied link with weekday=6 and status ACTIVE restores both selects and the request. Covers S-4 AC3.
- HMS-28 REQ-18: a 400 with a weekday field message shows the banner "Some fields are not valid: weekday must be one of 1, 2, 3, 4, 5, 6, 7" and no table. Covers S-4 AC4.
- HMS-28 REQ-21: a row's cells read D-0001, Test Doctor 001, its specialization, its department, the fee in rupees, Active, "Mon, Wed" and 3, and the name links to /doctors/1. Covers S-5 AC3.
- HMS-28 REQ-21: an error without field messages keeps its message unchanged. Edge path of the error banner.
- HMS-6 tests (existing, unchanged): the Today count links to that doctor's appointments today, and 0 is still linked. Covers S-5 AC1. The hospital-zone day boundary of the count is covered by the existing API test HMS-6 REQ-2 (C10), whose code HMS-28 does not change.

## Resolved findings
- F-1: The S-5 AC2 API test now books Asha (Monday and Saturday) today and asserts her Today count is 1 under weekday=6 while the others stay 0.
- F-2: A new web test asserts the Code to Status cell values and the name link of a row after the Works on column was added.

## Known
- S-1: covered by the API weekdays tests, the worksOnLabel tests and the page column tests.
- S-2: covered by the API weekday filter tests (including the double-block and 00:30 cases) and the page filter tests.
- S-3: covered by the API tests for combining filters and the 42-doctor paging fixture.
- S-4: covered by the page tests for the address, Back/Forward and copied links, the error banner, and the API 400 test.
- S-5: covered by the API Any day regression tests, the unchanged HMS-6 tests and the updated header test.

## Assumed
None.

## Unknown
None open. Notes on the self-check hint `unit-test.ac-values-in-tests`:
- S-5 AC1 "00:15 / 18:45": HMS-28 does not change the today count. It is computed by the unchanged `countTodayByDoctor` path, and the existing HMS-6 REQ-2 API test covers its hospital-zone date rule (C10). A new 00:15 case would retest unchanged code, so none was added.

## Open questions
None.
