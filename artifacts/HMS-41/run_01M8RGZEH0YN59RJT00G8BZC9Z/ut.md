---
schema: ut-result.v1
run_id: run_01M8RGZEH0YN59RJT00G8BZC9Z
step: ut
attempt: 2
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/impl.md
    sha256: cf7b546ab5d9712030ea2d423abdbaff0682aec9c09e02ba0769675ad6886edd
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/split.md
    sha256: 1f38d402c4412bf033b45a421061313542e5bf7db7d2e48c4bb9a003f1fa41c7
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: b5a8c12f8b8258ad6790b9ff5022b54fe14a7f8e
    head_sha: 5e45101cb0a866e060234eface7c8b0e48ea8894
    diff_sha256: 11d9ac4399a75978a30d3a0eff2527706f649061721b56208e5cfe1b1086b561
    files: [web/src/__tests__/DoctorsPage.test.tsx]
claims:
  - id: C1
    text: "Web tests use Vitest with jsdom and `Testing Library`."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "The existing doctor list tests live in `web/src/__tests__/DoctorsPage.test.tsx`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]
  - id: C3
    text: "Test names start with their requirement ID, as in `DOC-1`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C4
    text: "The verifier skips `coverage`, so no run reports it."
    cites: ["context/test-strategy.md#gaps"]
  - id: C5
    text: "The change adds the count only to `web/src/pages/DoctorsPage.tsx`."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/impl.md#L23"]
  - id: C6
    text: "The patient list match count tests follow the `LIVE-1` pattern the new tests mirror."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]
  - id: C7
    text: "The user confirmed the count appears only once the list has loaded: `Yes, confirm`."
    cites: ["runs/run_01M8RGZEH0YN59RJT00G8BZC9Z/ide-answers.md#a-01"]
  - id: C8
    text: "The shared loading indicator prints `Loading…`."
    cites: ["sample-system:web/src/components/Loading.tsx#L2"]
  - id: C9
    text: "Pagination prints `Page {page} of {pages}`."
    cites: ["sample-system:web/src/components/Pagination.tsx#L16"]
  - id: C10
    text: "With no page in the URL the doctor list requests `params.get('page') ?? '1'`, so the first page is sent as page 1."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L24"]
resolves:
  - id: H3
    how: "The page-reset test now expects page 1, which the doctor list sends when no page is set."
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-10]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions: []
---
# Unit tests: HMS-41

## Summary
Thirteen web tests were added in a new `DoctorsPage match count (HMS-41)` block of the existing doctor list test file (C2), using Vitest, jsdom and Testing Library (C1) and named with their requirement ids (C3). They cover the count's wording (1, 0 and many), the total over all pages on the second page, no count while loading or after a failed load (the user's answer, C7), every filter (search, department, specialization, Inactive status), the reset to the first page on a new search, the same class and live region as the patient count, and the rest of the list staying unchanged. Data is invented (Test Doctor 001, Test Department 007) and fetch is stubbed; no network. Typecheck and lint pass locally. Tests run and coverage are not reported here: tsl records them in checks.json when it runs the verifier (H3), and the verifier skips coverage for this project (C4).

Retry (attempt 2), H3: The page-reset test now expects page 1, which the doctor list sends when no page is set. In attempt 1 it expected no page parameter at all and failed in the verifier; the production code was right (C10), so only the test assertion changed.

## Tests
File `web/src/__tests__/DoctorsPage.test.tsx`, block `DoctorsPage match count (HMS-41)`:
- `HMS-41 REQ-1: on the second page the count is the total over all pages, not the rows on that page`: page 2 holds 5 rows of 25; asserts 25 doctors and not 5 doctors. REQ-1. Covers S-1 AC1.
- `HMS-41 REQ-2: one match reads "1 doctor"`: asserts 1 doctor and not 1 doctors. REQ-2. Covers S-1 AC2.
- `HMS-41 REQ-3, REQ-7: no match reads "0 doctors" and keeps the empty message`: REQ-3, REQ-7. Covers S-1 AC3.
- `HMS-41 REQ-10: no count while the first response is pending`: the doctors request never resolves; `Loading…` shows (C8) and no count line. REQ-10. Covers S-1 AC4.
- `HMS-41 REQ-10 error: a failed list request shows the error and no count`: a 500 response; the error shows and no count line. Fails if the count were kept or shown as a placeholder (the option A-01 rejected). REQ-10. Covers S-1 AC5.
- `HMS-41 REQ-4: picking a department shows that filter's total`: 25 doctors, then department 007 gives 1 doctor. REQ-4. Covers S-2 AC1.
- `HMS-41 REQ-4: a name search with no match changes the count to "0 doctors"`: 25 doctors, then 0 doctors. REQ-4. Covers S-2 AC2.
- `HMS-41 REQ-4, REQ-7: the Inactive status filter counts Inactive doctors only, rows keep their badge`: 25 doctors, then 3 doctors with status=INACTIVE; the Inactive row keeps `badge badge-inactive`. REQ-4, REQ-7. Covers S-2 AC3 and S-4 AC2.
- `HMS-41 REQ-4: department plus specialization counts doctors matching both filters`: department only gives 4 doctors, both filters give 2 doctors. REQ-4. Covers S-2 AC4.
- `HMS-41 REQ-4 edge: changing the search on the second page returns to the first page with the new total`: starts on page 2; after a search the last request asks for page 1 (C10) and the count is 2 doctors. REQ-4. Covers S-2 AC5.
- `HMS-41 REQ-5, REQ-6: the count has the same class and live region as the patient count, above the table`: renders both pages; tag, class and `aria-live` of the doctor count equal the patient count's, and the count precedes the doctor table. REQ-5, REQ-6. Covers S-3 AC1 and S-3 AC2.
- `HMS-41 REQ-6 edge: the updated count is announced from the same live region, without moving focus`: after a department change the same polite live-region element shows 1 doctor and focus stays on the select. REQ-6. Covers S-3 AC2.
- `HMS-41 REQ-7: the columns, Today link and pagination stay as before with the count present`: the seven headers, the Today link value and `Page 1 of 1` (C9) are unchanged. REQ-7. Covers S-4 AC1.

Existing tests in the same file that still check S-4 AC1 against the changed page: `HMS-6 REQ-1, REQ-11: adds a Today column after the existing columns`, `HMS-6 REQ-6, REQ-7: the count links to that doctor's appointments today`.

## Known
- S-1: all five ACs have a test with data that tells right from wrong (5 rows vs a total of 25; 1 and 0; pending and failed loads).
- S-2: each filter (search, department, specialization, status) and the page reset have their own test.
- S-3: style and live region compared directly with the patient count; focus and element identity checked on update.
- S-4: columns, Today link, pagination and the Inactive badge checked with the count present.

## Assumed
None.

## Unknown
- U-1 (non-blocking): S-4 AC3 (no API route, response field or database migration changed) and REQ-8, REQ-9 cannot be unit-tested in the web tests; they are shown by the change diff, which touches only `web/src/pages/DoctorsPage.tsx` (C5). Question: none for the user; the reviewer confirms from code[] of the change that no api/ or db/ file changed.

## Open questions
None.
