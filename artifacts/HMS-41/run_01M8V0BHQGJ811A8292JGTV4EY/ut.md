---
schema: ut-result.v1
run_id: run_01M8V0BHQGJ811A8292JGTV4EY
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/impl.md, sha256: e6916739225ca665d13928e2a83b835d1c81d4b11d70ddbcbb0fd87d6ba69fb9}
  - {path: artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md, sha256: af11f2e1284181526436b3a789908f379dfbc25a44eddd8c1f7d9e25b037fca3}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: 'Web tests use Vitest with jsdom and `Testing Library`.', cites: ['context/test-strategy.md#layers']}
  - {id: C2, text: 'The existing doctor list web tests live in `web/src/__tests__/DoctorsPage.test.tsx`, which the new tests extend.', cites: ['context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx']}
  - {id: C3, text: 'Test names start with the requirement ID, as the strategy asks: every requirement has a test whose name `starts with its ID`.', cites: ['context/test-strategy.md#requirement-ids']}
  - {id: C4, text: 'The doctor count copies the patient count, which uses `aria-live="polite"`.', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: C5, text: 'The count paragraph has the class `muted`, as the patient count does.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/impl.md#claim:C4']}
  - {id: C6, text: 'Lists answer `20 per page`, so 25 doctors put the 21st to 25th on page 2.', cites: ['context/conventions.md#lists']}
  - {id: C7, text: 'The page loads the list through `doctorsWithToday`, which adds with_today to the query.', cites: ['sample-system:web/src/api/client.ts#L60-L61']}
  - {id: C8, text: 'The empty message `No doctors match.` stays in place below the table.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md#claim:C12']}
  - {id: C9, text: 'The doctor table columns end with `Today`.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md#claim:C13']}
  - {id: C10, text: 'The pagination is a nav labelled `Pagination` with Previous and Next buttons.', cites: ['sample-system:web/src/components/Pagination.tsx#L11']}
  - {id: C11, text: 'The web test setup runs `vi.unstubAllGlobals` after each test, so each test stubs its own fetch.', cites: ['sample-system:web/src/__tests__/setup.ts#L6']}
  - {id: C12, text: 'The verifier `skips coverage`, so no coverage is reported.', cites: ['context/test-strategy.md#gaps']}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions: []
code:
  - repo: sample-system
    base_sha: de17548e9bb573961ab11cf643fa41d331c07c4c
    head_sha: 74950c3044224d0076a7b32a84d7d65012792261
    diff_sha256: 044cdacc84b6c9192d59f201c727f9bac58dd93cc43bd737eee0d53cf50260e6
    files: [web/src/__tests__/DoctorsPage.test.tsx]
---
# Unit tests: HMS-41

## Summary
The HMS-41 doctor count is tested in the existing doctor list test file (C2). The new tests use Vitest, jsdom and Testing Library like the other web tests (C1), and each test name starts with its requirement ID (C3). A new describe block, "DoctorsPage doctor count (HMS-41)", adds 11 tests. The fetch stub answers like GET /api/doctors with invented doctors "Test Doctor 001" to "Test Doctor 025". The 25 doctors are split 20 and 5 across two pages (C6), so a count taken from the rows on the page fails the test instead of the total. The tests cover:
- the total on page 1 and on page 2,
- the singular "1 doctor" and "0 doctors",
- the count changing after a search and after a department filter,
- the muted, aria-live paragraph above the table (C4, C5),
- the unchanged filters, columns, pagination and empty message (C8, C9, C10),
- the unchanged list request (C7),
- the error path, where a failed request shows the error and no count.

Each test stubs its own fetch, and the setup removes the stubs after each test (C11). No production code was changed. Local typecheck and lint passed. tsl records the test results and coverage in checks.json when it runs the verifier (H3). Coverage is not reported for this project (C12). The run's open question Q-01 (runs/run_01M8V0BHQGJ811A8292JGTV4EY/open-questions.md#q-01) is not raised again.

## Tests
web/src/__tests__/DoctorsPage.test.tsx, describe "DoctorsPage doctor count (HMS-41)":
- Page 1 reads "25 doctors" while the table holds only 20 rows, and not "20 doctors": REQ-1, REQ-3, `AC-1`.
- Clicking Next to page 2 (Test Doctor 021 to 025, 5 rows) still reads "25 doctors" and not "5 doctors", and the request carries page=2: REQ-1, `AC-2`.
- Opening ?page=2 directly reads "25 doctors": REQ-1, `AC-2`.
- A total of 1 reads "1 doctor" and never "1 doctors" (edge): REQ-2, `AC-3`.
- A total of 0 reads "0 doctors", sits above the table, and "No doctors match." stays below the table (edge): REQ-3, REQ-7, `AC-4`, `AC-10`.
- A search for one doctor changes "25 doctors" to "1 doctor", and the request carries the search text: REQ-4, REQ-2, `AC-5`.
- Picking a department with no doctors changes "25 doctors" to "0 doctors" in a paragraph that still carries aria-live="polite": REQ-4, REQ-3, REQ-6, `AC-6`, `AC-8`.
- The count is a `p` with class muted and aria-live="polite", placed before the table: REQ-5, REQ-6, `AC-7`, `AC-8`.
- With 25 doctors, the search box and the Department, Specialization and Status filters are present. The columns are Code, Name, Specialization, Department, Fee, Status, Today. Pagination shows "Page 1 of 2" with Previous disabled and Next enabled: REQ-7, `AC-9`.
- The list is still requested as /api/doctors?page=1&with_today=true through doctorsWithToday: REQ-8, `AC-11` (the request part).
- A failed list request (500) shows the error and no count line (error path): REQ-1.

Existing tests that still check the unchanged list: "HMS-6 REQ-1, REQ-11: adds a Today column after the existing columns" (columns, `AC-9`).

`AC-12` and the diff part of `AC-11` are listed under Unknown (U-1).

## Known
- REQ-1: the count comes from total on both pages and is not shown on error (AC-1, AC-2 tests).
- REQ-2: "1 doctor" on a total of 1, on load and after a search (AC-3, AC-5 tests).
- REQ-3: "25 doctors" and "0 doctors" (AC-1, AC-4, AC-6 tests).
- REQ-4: the count follows a search and a department filter (AC-5, AC-6 tests).
- REQ-5: muted paragraph above the table (AC-7 test).
- REQ-6: aria-live="polite" on load and after a filter change (AC-7, AC-8 tests).
- REQ-7: filters, columns, pagination and empty message unchanged (AC-9, AC-10 tests).
- REQ-8: the page still calls GET /api/doctors through doctorsWithToday with the same query (AC-11 test).

## Assumed
None.

## Unknown
- U-1 (non-blocking): REQ-9 (`AC-12`, no file under db/ changes and no migration is added) and the diff part of `AC-11` (no file under api/ changes) are facts about the diff, not behaviour a unit test can check. The measured code[] of this step lists only web/src/__tests__/DoctorsPage.test.tsx. The impl step's code[] lists only web/src/pages/DoctorsPage.tsx. Should the review step confirm these on the full run diff? Default: yes, the review checks the run diff.

## Open questions
None new. Q-01 of this run is still open with the tech lead and is not raised again.
