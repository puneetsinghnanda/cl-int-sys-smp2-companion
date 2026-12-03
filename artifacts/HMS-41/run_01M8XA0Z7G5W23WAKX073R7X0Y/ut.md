---
schema: ut-result.v1
run_id: run_01M8XA0Z7G5W23WAKX073R7X0Y
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.md, sha256: 01dfca3e144ca41a6152b86b91f7d0c50cda4884dfa17c732f8e02be31963c54}
  - {path: artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/plan.md, sha256: 32bb7159e5e3c43bb3df46f4c3cfaf1bbe171b709f901e24369c63336edcbe02}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The changed component under test is `DoctorsPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The doctor list page tests live in `web/src/__tests__/DoctorsPage.test.tsx`, which this step extends.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]}
  - {id: C3, text: "Web tests use Vitest with jsdom and `Testing Library`.", cites: ["context/test-strategy.md#layers"]}
  - {id: C4, text: "Every requirement has a test whose name `starts with its ID`, so each new test name starts with HMS-41 and its REQ ids.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C5, text: "The new tests follow the patient list tests `PatientsPage match count (LIVE-1)`.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
  - {id: C6, text: "The search box the REQ-4 search test types into is labelled `Search by name or code`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L45"]}
  - {id: C7, text: "The Status filter offers the value `INACTIVE`, which the REQ-4 filter test selects.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L58"]}
  - {id: C8, text: "A failed list request is shown through `ErrorBanner`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]}
  - {id: C9, text: "The page renders list content only inside `list.data &&`, so a failed request has no count line.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L63"]}
  - {id: C10, text: "The API client takes the banner text from the error body's `error.message`, so the fake 500 body carries a message.", cites: ["sample-system:web/src/api/client.ts#L31"]}
  - {id: C11, text: "Pagination computes its page count with `Math.ceil(total / pageSize)`, so total 25 and page size 20 show page 1 of 2.", cites: ["sample-system:web/src/components/Pagination.tsx#L9"]}
  - {id: C12, text: "Each test starts clean because the setup file calls `vi.unstubAllGlobals` after each test.", cites: ["sample-system:web/src/__tests__/setup.ts#L6"]}
  - {id: C13, text: "The engineer chose `No count on error`; the REQ-9 test fails if any count, including 0 doctors, is shown on error.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-02"]}
  - {id: C14, text: "The engineer chose an `Inline copy in DoctorsPage`, so the tests render DoctorsPage directly and no shared count component is tested.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-01"]}
  - {id: C15, text: "The verifier skips coverage, so `no run reports coverage`.", cites: ["context/test-strategy.md#gaps"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown:
  - {id: U-1, blocking: false}
  - {id: U-2, blocking: false}
questions: []
code:
  - repo: sample-system
    base_sha: 817cbbc414a6caa5bbc53fa26676bf84398b6297
    head_sha: 6b7d31cbe4a2a9885b535b0a5aa837798ed60955
    diff_sha256: f9d13e67bfc50173b3e9fc4a997899c0d98b7d37ba639b5d85daa824300ae22a
    files: [web/src/__tests__/DoctorsPage.test.tsx]
---
# Unit tests: HMS-41

## Summary
The doctor list count line in `DoctorsPage` (C1) is covered by Vitest and Testing Library tests (C3) in `web/src/__tests__/DoctorsPage.test.tsx` (C2), next to the five HMS-41 tests the implement step added. They follow the patient list's LIVE-1 tests (C5), and every test name starts with HMS-41 and its REQ ids (C4). This step adds four tests to close gaps in the implement step's tests: a full page of 20 rows with total 25 (AC-1), the Status filter set to Inactive (AC-5), the count placed before the table (AC-6), and unchanged columns, row links and pagination (AC-8). Only the test file changed. No production code was edited. Local typecheck and lint pass. Test and coverage results are left out here: tsl records them in checks.json when it runs the verifier (H3), and the project reports no coverage (C15).

## Tests
`web/src/__tests__/DoctorsPage.test.tsx`, describe "DoctorsPage match count (HMS-41)":
- HMS-41 REQ-1, REQ-3, REQ-5: shows every match from total, not only the rows on this page. With 2 rows and total 25 it shows "25 doctors" in a muted polite paragraph and no "2 doctors" (REQ-1, REQ-3, REQ-5; AC-1, AC-6; added by implement).
- HMS-41 REQ-2: one match reads "1 doctor". With total 1 it shows "1 doctor" and never "1 doctors" (REQ-2; AC-2; added by implement).
- HMS-41 REQ-3, REQ-6: no match shows "0 doctors" and keeps the empty message "No doctors match." (REQ-3, REQ-6; AC-3; added by implement).
- HMS-41 REQ-4: the count follows a change of the search text. Typing in "Search by name or code" (C6) changes "25 doctors" to "1 doctor" (REQ-4; AC-4; added by implement).
- HMS-41 REQ-1, REQ-3: a full page of 20 rows with total 25 reads "25 doctors" and never "20 doctors". It checks that 20 data rows render and the row count is not shown (REQ-1, REQ-3; AC-1; new).
- HMS-41 REQ-5: the count paragraph is placed before the table, with class muted and aria-live polite (REQ-5; AC-6; new).
- HMS-41 REQ-4: the count follows the Status filter set to Inactive. Choosing `INACTIVE` (C7) gets total 0 from the fake API, and "25 doctors" changes to "0 doctors" (REQ-4; AC-5; new).
- HMS-41 REQ-6: columns, row links and pagination are unchanged with the count shown. It checks the seven column headers Code to Today, that each of the 20 name links goes to /doctors/<id>, and that pagination shows "Page 1 of 2" (C11) (REQ-6; AC-8; new).
- HMS-41 REQ-9: a failed list request shows the error and no count line. A fake 500 with message "Test failure 001" (C10) shows that message in the banner (C8). No text matches "<n> doctor(s)" (C9), so the test fails if the page took the option the user did not choose, "0 doctors" on error (C13) (REQ-9; AC-7; added by implement).

Existing HMS-6 tests in the same file (column order, with_today, Today links) are unchanged and still cover REQ-6 for the Today column.

All test data is invented: Test Doctor 001 to 020, D-0001 to D-0020 and Test failure 001. There are no network calls, because fetch is stubbed and reset after each test (C12). AC-9 and AC-10 cannot be unit-tested; see U-1 and U-2.

## Known
- REQ-1: the count shows the response total, not the row count (AC-1, two tests).
- REQ-2: total 1 reads "1 doctor" (AC-2).
- REQ-3: totals 25 and 0 read "<total> doctors" (AC-1, AC-3).
- REQ-4: the count follows a search change (AC-4) and a Status filter change (AC-5).
- REQ-5: muted, polite paragraph before the table (AC-6).
- REQ-6: empty message, columns, row links and pagination unchanged (AC-3, AC-8).
- REQ-7: no API file is in the change's file list. This is checked on the diff, not by a unit test (U-1).
- REQ-8: no database file is in the change's file list. This is checked on the diff, not by a unit test (U-2).
- REQ-9: a failed request shows the banner and no count, per A-02 (C13) (AC-7).

## Assumed
None.

## Unknown
- U-1 (non-blocking): AC-9 (no file under api/ changes, GET /api/doctors response unchanged) is a property of the diff, not of runtime behaviour, so no unit test can check it. The change lists only web files. Question: none for the user; the reviewer confirms it on the PR diff.
- U-2 (non-blocking): AC-10 (no file under db/ added or changed) is also a property of the diff and cannot be unit-tested. Question: none for the user; the reviewer confirms it on the PR diff.

## Open questions
None.
