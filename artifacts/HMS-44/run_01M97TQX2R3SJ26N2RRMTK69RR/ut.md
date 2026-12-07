---
schema: ut-result.v1
run_id: run_01M97TQX2R3SJ26N2RRMTK69RR
step: ut
attempt: 2
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/impl.md, sha256: 17dea6ca36f8abc758585a75a455b91bf0c4edb926b9a0ce8bed9b52b4d1a91f}
  - {path: artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/plan.md, sha256: 78ac5fa812b5faef60918ef25a88a6efceca912f0689e43625741042ffa7768b}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: 820f0fe4ed1d77a605fdbdad51587a69b797ec3a
    head_sha: 5e402d07173195c75e43da2c78ebc741381dc00d
    diff_sha256: f710315358ee617f4ef6859e843192aa6cac06ca5f238f946c2b7ce7736c4d12
    files: [web/src/__tests__/DoctorsPage.test.tsx]
claims:
  - {id: C1, text: "Web tests use Vitest with jsdom and `Testing Library`.", cites: ["context/test-strategy.md#layers"]}
  - {id: C2, text: "The existing doctor list tests live in `web/src/__tests__/DoctorsPage.test.tsx`, so the new tests extend that file.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]}
  - {id: C3, text: "Every requirement has a test whose name `starts with its ID`, so each new test name starts with HMS-44 and its REQ ids.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C4, text: "Lists answer items, page, page_size and total, `20 per page`, which the fake list API in the tests reproduces.", cites: ["context/conventions.md#lists"]}
  - {id: C5, text: "`doctorsWithToday` calls /api/doctors with the page filters plus with_today=true.", cites: ["sample-system:web/src/api/client.ts#L60"]}
  - {id: C6, text: "The pagination text is `Page {page} of {pages}`.", cites: ["sample-system:web/src/components/Pagination.tsx#L16"]}
  - {id: C7, text: "The patient list count is a paragraph with class muted and `aria-live=\"polite\"`, the markup the doctor count is compared against.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C8, text: "The count is written `Inline in DoctorsPage`, not as a shared component.", cites: ["runs/run_01M97TQX2R3SJ26N2RRMTK69RR/ide-answers.md#a-01"]}
  - {id: C9, text: "The change touched only `DoctorsPage`, a web file, so no api/ or db/ file changed.", cites: ["artifacts/HMS-44/run_01M97TQX2R3SJ26N2RRMTK69RR/impl.md#claim:C1"]}
  - {id: C10, text: "The verifier `skips coverage`, so this run reports no coverage.", cites: ["context/test-strategy.md#gaps"]}
  - {id: C11, text: "DoctorsPage reads the page as `params.get('page') ?? '1'`, so with no page in the URL the list request still sends page=1.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L25"]}
resolves:
  - {id: H3, how: "The AC-11 test now expects the last list request to send page=1 instead of no page parameter, because the page defaults a missing page to 1."}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown: []
questions: []
---
# Unit tests: HMS-44

## Summary
Fourteen tests were added to the existing doctor list test file `web/src/__tests__/DoctorsPage.test.tsx` (C2), in a new describe block "DoctorsPage result count (HMS-44)". They use Vitest, jsdom and Testing Library like the neighbouring tests (C1), and each test name starts with HMS-44 and its REQ ids (C3). Default chosen: extend the existing file rather than add a new one; trade-off: one longer file, but all DoctorsPage tests stay together as the test layout already has them.

The tests stub `fetch` with a small fake list API holding 25 invented doctors (Test Doctor 001 to 025). It filters by search, department, specialization and status, and pages 20 per page with the filtered total (C4), so a count taken from the page rows instead of `total` fails (20 or 5 rows against 25). Doctor 024 is the only Inactive one and doctor 025 the only one in Test Department 002, so every filter case has a distinct expected total. No network call and no real data are used.

The tests cover the normal path (25, 1 and 0 matches), page 2, changes of search and filters, the markup and placement, the unchanged table, empty message, filters and pagination, the unchanged request (C5), and the error path (a failed list request shows the error and no count line). The answer A-01 (C8) has a test that fails if the count markup moves out of DoctorsPage into a shared component: it reads the DoctorsPage source and checks it holds the paragraph markup itself. Trade-off: that test depends on the markup's exact spelling.

Retry of attempt 1 (H3): the verifier failed the AC-11 test because it expected the last list request to carry no page parameter, while DoctorsPage sends page=1 when the URL has none (C11). The test was wrong, not the code. H3: The AC-11 test now expects the last list request to send page=1 instead of no page parameter, because the page defaults a missing page to 1.

Local type-check and lint pass. tsl records tests and coverage in checks.json when it runs the verifier (H3); the verifier skips coverage in this project (C10).

## Tests
File `sample-system:web/src/__tests__/DoctorsPage.test.tsx`, describe "DoctorsPage result count (HMS-44)":
- Page 1 of 25 matches reads "25 doctors", shows 20 rows and never "20 doctors". REQ-1, REQ-3; AC-1.
- Page 2 lists Test Doctor 021 to 025 (5 rows) and still reads "25 doctors", not "5 doctors". REQ-1; AC-2.
- A search for D-0007 reads "1 doctor" and not "1 doctors". REQ-2; AC-3.
- Filters department 2 and Inactive match no doctor and read "0 doctors" with no rows. REQ-3; AC-4.
- On page 2 at "25 doctors", choosing Test Department 002 changes the text to "1 doctor" and "25 doctors" is gone. REQ-4; AC-5.
- At "25 doctors", typing a search that matches nothing changes the text to "0 doctors". REQ-4; AC-6.
- The count is a P with class muted and aria-live polite, after the search form and right before the table, with the same class and aria-live as the patient list count rendered next to it (C7). REQ-5; AC-7.
- The DoctorsPage source holds the count paragraph and both wordings itself, as decided in A-01 (C8). REQ-5; AC-7.
- Columns stay Code, Name, Specialization, Department, Fee, Status, Today; the row of Test Doctor 003 shows its code, a name link to /doctors/3, specialization, department, fee in rupees, a status badge and a Today count linking to /appointments for that doctor from today to today. REQ-6; AC-8.
- A search with no match shows "0 doctors" and "No doctors match." right after the table. REQ-6; AC-9.
- With q, department, specialization, status and page in the URL, the page makes exactly one call, `/api/doctors?q=Test&departmentId=1&specializationId=1&status=ACTIVE&page=2&with_today=true` (C5). REQ-7, REQ-8; AC-10. The other half of AC-10, no api/ or db/ file changed, is shown by the change's file list (C9).
- On page 2 with search, department and specialization set, choosing Inactive keeps the search text and the three select values, removes page from the URL, makes the last list request with status=INACTIVE and page=1 (not page=2, since a missing page defaults to 1, C11), and reads "1 doctor". REQ-6; AC-11.
- 25 matches show "Page 1 of 2" (C6) with Previous disabled and Next enabled; Next shows "Page 2 of 2", Test Doctor 021 and still "25 doctors". REQ-6; AC-12.
- Error path: a failed list request (status 500) shows its message and no "N doctor(s)" line. REQ-1.

Existing tests in the same file still check the Today column (HMS-6); they also support AC-8.

## Known
- REQ-1: the count reads the total across all pages; AC-1, AC-2 and the error test check it.
- REQ-2: "1 doctor" for one match; AC-3 and AC-5 check it.
- REQ-3: "<total> doctors" otherwise, including 0 and 25; AC-1 and AC-4 check it.
- REQ-4: the count follows search and filter changes; AC-5 and AC-6 check it.
- REQ-5: muted, aria-live polite paragraph between filters and table, inline per A-01 (C7, C8); AC-7 checks it.
- REQ-6: table, rows, empty message, filters and pagination unchanged; AC-8, AC-9, AC-11 and AC-12 check it.
- REQ-7: the request URL is unchanged; the AC-10 test checks it (C5).
- REQ-8: no database change; only a web file changed (C9).

## Assumed
None.

## Unknown
None.

## Open questions
None.
