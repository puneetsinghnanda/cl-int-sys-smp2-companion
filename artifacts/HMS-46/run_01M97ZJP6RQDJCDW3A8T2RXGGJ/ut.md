---
schema: ut-result.v1
run_id: run_01M97ZJP6RQDJCDW3A8T2RXGGJ
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - path: artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/impl.md
    sha256: 7198047b398b4d9d6851b648bf56908daf70bcdef74a89f641b12726d698a876
  - path: artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/plan.md
    sha256: e2f90935d78b1dbfdf9fe2e09c0dd64b4d8cbeec232cebfef7374229e5cf2c3f
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The doctor count renders `'1 doctor'` when the total is 1 and the total followed by doctors otherwise."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L67"]
  - id: C2
    text: "The doctor count paragraph carries `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L66"]
  - id: C3
    text: "The patient list count paragraph is styled with `className=\"muted\"`, the markup the doctor count copies."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C4
    text: "The doctor list reloads when the URL params change, because its list call is keyed on `params.toString()`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]
  - id: C5
    text: "The doctor list call adds `with_today` to GET /api/doctors."
    cites: ["sample-system:web/src/api/client.ts#L61"]
  - id: C6
    text: "Lists answer with a total and show `20 per page`."
    cites: ["context/conventions.md#lists"]
  - id: C7
    text: "The pagination prints `Page {page} of {pages}`."
    cites: ["sample-system:web/src/components/Pagination.tsx#L16"]
  - id: C8
    text: "The empty-list message `No doctors match.` follows the table."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L95"]
  - id: C9
    text: "Web tests use Vitest with jsdom and `Testing Library`."
    cites: ["context/test-strategy.md#layers"]
  - id: C10
    text: "Existing doctor list web tests live in `web/src/__tests__/DoctorsPage.test.tsx`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]
  - id: C11
    text: "The patient list count is already tested under `PatientsPage match count (LIVE-1)`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]
  - id: C12
    text: "Every requirement has a test whose name `starts with its ID`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C13
    text: "The web test setup calls `vi.unstubAllGlobals()` after each test, so each test's fetch stub is removed."
    cites: ["sample-system:web/src/__tests__/setup.ts#L6"]
  - id: C14
    text: "The verifier skips coverage because the project has `no coverage script`."
    cites: ["context/test-strategy.md#gaps"]
  - id: C15
    text: "The implementation step changed only `web/src/pages/DoctorsPage.tsx`."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/impl.md#L22"]
  - id: C16
    text: "The engineer chose to `Plan on main as written`, so the count is expected on this branch built from main."
    cites: ["runs/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ide-answers.md#a-01"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions: []
code:
  - repo: sample-system
    base_sha: 307b4fd4a5818a828b6009daf4f9d2956cba55f2
    head_sha: 062cf6ef7a0e1d1ad01bc4f11931170be04c578f
    diff_sha256: 6afbe890a4e1ed60ed1da8e1d0a81321a2612b35dd7a5aa33935bec1c4a7d7a2
    files:
      - web/src/__tests__/DoctorsPage.test.tsx
---
# Unit tests: HMS-46

## Summary
The HMS-46 doctor count on `DoctorsPage` is tested in the existing doctor list web test file (C10), in a new block `DoctorsPage doctor count (HMS-46)`. The tests use Vitest, jsdom and Testing Library (C9), and each test name starts with its requirement ID (C12). The block covers AC-1 to AC-11 of the plan, plus an error path: a failed list request. The fetch stub is a fake API. It holds 25 invented doctors (Test Doctor 001 to 025, D-0001 to D-0025), filters them by search and department, and pages them at `20 per page` (C6). Only Test Doctor 007 is in Test Department 002. With this data a wrong count fails the test: page 1 has 20 rows and page 2 has 5, but both must read "25 doctors". A one-doctor search must read "1 doctor" and never "1 doctors" (C1). The tests also check that the count is a `muted` paragraph (C3) with `aria-live="polite"` (C2). For AC-5 and AC-6, the count must update in the same element when a filter or the search changes (C4). That covers "without a page reload" and is what a polite live region needs to announce the new total.

A-01 chose `Plan on main as written` (C16). If the other option had been followed (pause as a duplicate), this branch would have no count, and every HMS-46 test would fail.

No production code was changed. The local type-check and lint passed. The step's diff holds only the test file. Test counts and coverage are not reported here: tsl records them in checks.json when it runs the verifier (H3). The project has `no coverage script` (C14), so no coverage is expected.

Trade-off (default, no question): I extended the existing `DoctorsPage.test.tsx` instead of adding a new file. This keeps all doctor list web tests in one place, as the test layout shows, but makes that file longer.

## Tests
File `sample-system:web/src/__tests__/DoctorsPage.test.tsx`, block `DoctorsPage doctor count (HMS-46)`:
- With 25 matches on page 1, the count reads "25 doctors", there are 20 rows, and "20 doctors" is absent. REQ-1, REQ-3; AC-1.
- After Next, page 2 shows Test Doctor 021 to 025 (5 rows), and the count still reads "25 doctors", not "5 doctors". The last list request asks for page=2. REQ-1; AC-2.
- A search for D-0007 shows exactly "1 doctor", never "1 doctors", with the code in the search box and one row. REQ-2; AC-3.
- A search with no match reads "0 doctors". REQ-3; AC-4.
- Choosing Test Department 002 changes "25 doctors" to "1 doctor" in the same element (no remount). REQ-4; AC-5.
- Clearing a search with no match changes "0 doctors" back to "25 doctors" in the same element. REQ-4; AC-6.
- With the doctor list and patient list both rendered, each count is a `P` with class `muted`, and the next element is the `TABLE`. REQ-5; AC-7.
- The doctor count has `aria-live="polite"`, the same value as the patient list count. REQ-6; AC-8.
- With 25 matches: the search box (label, placeholder, empty value), the Department, Specialization and Status options, the 7 column headers, the 20 rows in name order (001 to 020), "Page 1 of 2" (C7), Previous disabled and Next enabled are all unchanged. REQ-7; AC-9.
- With no match: no body rows, the order is count, table, "No doctors match." (C8), pagination, and the pagination reads "Page 1 of 1". REQ-7; AC-10.
- One GET /api/doctors on load, with `with_today` (C5). One more after a search change. The only paths called are /api/departments, /api/doctors and /api/specializations, so the count makes no extra request. REQ-8; AC-11 (request half; the no-`api/` diff half is in U-1).
- Error path: a 500 from the list shows "Test failure 001", no count line and no table. REQ-1.

Existing test that also checks an AC:
- `HMS-6 REQ-1, REQ-11: adds a Today column after the existing columns`: the column headers are unchanged. REQ-7; AC-9.

AC-12 (REQ-9) cannot be unit-tested; see U-1.

## Known
- REQ-1: total over all pages, tested on page 1 and page 2 and on the error path (C1, C6).
- REQ-2: "1 doctor" for one match (C1).
- REQ-3: "<total> doctors" for 25 and for 0 (C1).
- REQ-4: the count follows department and search changes in place (C4).
- REQ-5: a muted paragraph directly before the table, like the patient list (C3).
- REQ-6: a polite live region, like the patient list (C2).
- REQ-7: search, filters, columns, row order, empty message and pagination are unchanged (C7, C8).
- REQ-8: no extra request for the count; one GET /api/doctors per load or change (C5).

## Assumed
None.

## Unknown
- U-1 (non-blocking): AC-12 (REQ-9, no file under `db/` and no new migration) and the no-file-under-`api/` half of AC-11 are about the diff, not about runtime behaviour, so a unit test cannot check them. Evidence: the implementation step changed only `web/src/pages/DoctorsPage.tsx` (C15), and this step's diff holds only `web/src/__tests__/DoctorsPage.test.tsx`. Question for the reviewer at the PR gate: does the final diff have no file under `api/` or `db/`?

## Open questions
No open questions. U-1 is for the PR reviewer to confirm when looking at the diff; it does not block.
