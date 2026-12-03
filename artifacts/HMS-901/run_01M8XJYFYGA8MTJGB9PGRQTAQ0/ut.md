---
schema: ut-result.v1
run_id: run_01M8XJYFYGA8MTJGB9PGRQTAQ0
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/impl.md, sha256: 028a5898fa175490e51fcae2eed1de6f980d8f2fb1b84bdc12b9bb041e124c35}
  - {path: artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/plan.md, sha256: 35727ed099e329c919fed709c60ebe3132c1248b1dbead95daa315dd0687ddda}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor count is a paragraph with `aria-live=\"polite\"` and class muted, rendered before the table.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L66"]}
  - {id: C2, text: "The count text is `'1 doctor'` for a total of 1, otherwise the total followed by doctors.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L67"]}
  - {id: C3, text: "A search or filter change drops the page parameter with `next.delete('page')`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C4, text: "The empty message `No doctors match.` is shown after the table when the page has no rows.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L95"]}
  - {id: C5, text: "The list reloads whenever the URL parameters change, keyed on `params.toString()`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C6, text: "The doctor list request goes to /api/doctors with `with_today` set, so the tests answer it by path and query.", cites: ["sample-system:web/src/api/client.ts#L61"]}
  - {id: C7, text: "Departments and specializations are loaded from `/api/${kind}`, so the tests answer /api/departments with an invented department.", cites: ["sample-system:web/src/api/client.ts#L51"]}
  - {id: C8, text: "Pagination prints `Page {page} of {pages}`, which the page-number assertions read.", cites: ["sample-system:web/src/components/Pagination.tsx#L16"]}
  - {id: C9, text: "The patient list count, the model for the doctor count, is a paragraph with `aria-live=\"polite\"`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C10, text: "Lists hold `20 per page`, so 25 matches make 20 rows on page 1 and 5 on page 2.", cites: ["artifacts/HMS-901/run_01M8XJYFYGA8MTJGB9PGRQTAQ0/plan.md#claim:C5"]}
  - {id: C11, text: "Web tests use Vitest with jsdom and `Testing Library`.", cites: ["context/test-strategy.md#layers"]}
  - {id: C12, text: "Every requirement has a test whose name `starts with its ID`, so each new test name starts with HMS-901 and a REQ id.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C13, text: "The existing doctor list tests live in `web/src/__tests__/DoctorsPage.test.tsx`, which this step extends.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]}
  - {id: C14, text: "The shared test setup restores fetch after each test with `vi.unstubAllGlobals`.", cites: ["sample-system:web/src/__tests__/setup.ts#L6"]}
  - {id: C15, text: "The project has `no coverage script`, so no coverage is reported.", cites: ["context/test-strategy.md#gaps"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions: []
code:
  - repo: sample-system
    base_sha: 6b7586a0fdb35b8b55670c6ebe2445d5ea6e6e65
    head_sha: 1828e3475326ec5156e57b9b6000ef927f92e388
    diff_sha256: ea55dee0640a3bb7401be55e076686edfb2ceed4e710caba4d1b4005ceb8ece6
    files: [web/src/__tests__/DoctorsPage.test.tsx]
---
# Unit tests: HMS-901

## Summary
This step adds ten Vitest and Testing Library tests (C11) to the existing doctor list test file (C13),
in a new `describe` block. The tests cover the HMS-901 doctor count line in `DoctorsPage`: the count
paragraph (C1) and its singular/plural text (C2), the page reset when search or filters change (C3),
the reload when the URL changes (C5), the empty message (C4), and pagination (C8).
The fetch mock answers by path and query (C6, C7), so each test returns different data for page 1,
page 2, a search or a department. A wrong pick then fails the test: 25 matches give 20 rows on
page 1 and 5 rows on page 2 (C10), and the count must still read 25 doctors, not 20 or 5.
Every test name starts with HMS-901 and its REQ ids (C12). Fetch is restored after each test (C14).
All data is invented (Test Doctor 001 to 025, Test Department 007). Nothing makes a network call.
No production code was changed. The local type-check and lint pass. tsl records tests and coverage in
checks.json when it runs the verifier (H3). Coverage is not reported because the project has no
coverage script (C15).

## Tests
`web/src/__tests__/DoctorsPage.test.tsx`, new block "DoctorsPage count across pages, search and filters (HMS-901)":
- Page 1 of 25 matches: the count reads "25 doctors" (not "20 doctors") above a table of exactly 20 rows, Test Doctor 001 to 020, with no 021. The request asks for page 1. REQ-1, REQ-2; `AC-1`.
- Opened at ?page=2: the count still reads "25 doctors" (not "5 doctors"), the table has exactly 5 rows ending with Test Doctor 025, no Test Doctor 001, and the pagination shows "Page 2 of 2". REQ-1; `AC-2`.
- A search with 1 match: the count reads exactly "1 doctor", "1 doctors" is absent, and the request carries the search text. REQ-2; `AC-3`.
- A search with no match: the count reads "0 doctors" above an empty table, and "No doctors match." comes after the table. REQ-2, REQ-5; `AC-4`.
- Choosing department Test Department 007: the count changes from "25 doctors" to "1 doctor", and the last request carries departmentId 7. REQ-3; `AC-5`.
- On page 2, typing a search with no match: the count changes to "0 doctors", the last request asks for page 1 (not 2), the pagination shows "Page 1 of 1" and the empty message is shown. REQ-3, REQ-1; `AC-6`.
- The patient list and the doctor list are rendered together: the doctor count has the same tag, class and aria-live ("polite") as the patient count, and each count sits directly before its table. REQ-4; `AC-7`.
- With the count added, the search box and the Department, Specialization and Status filters still exist, the columns are Code, Name, Specialization, Department, Fee, Status and Today, the name links to /doctors/1, and Next moves to page 2 with the count still at "25 doctors". REQ-5; `AC-8`.
- The page calls only /api/departments, /api/doctors and /api/specializations, so the count needs no new endpoint. REQ-6; `AC-9` (partly, see U-1).
- Error path: a failed doctor list request (500) shows its error message, no count line and no table. REQ-1.

Existing tests from the impl step in the same file still apply. "HMS-901 REQ-1, REQ-4" checks the muted, polite paragraph above the table (`AC-7`). "HMS-901 REQ-2" checks "1 doctor" (`AC-3`). "HMS-901 REQ-2, REQ-5" checks "0 doctors" and the empty message (`AC-4`). The HMS-6 tests still check the columns and the Today links (`AC-8`).

## Known
- REQ-1: the count shows the total of all pages, checked on page 1 and page 2 of 25 matches and on failure (C2, C10).
- REQ-2: "1 doctor", "0 doctors" and "25 doctors" are each checked (C2).
- REQ-3: the count follows a department change and a search on page 2, and the page resets to 1 (C3, C5).
- REQ-4: same tag, class, aria-live and place as the patient count (C1, C9).
- REQ-5: filters, columns, row links, empty message and pagination still work (C4, C8).
- REQ-6: the page calls only the endpoints it called before (C6, C7). The diff part of AC-9 is U-1.

## Assumed
None.

## Unknown
- U-1 (non-blocking): a unit test cannot check the diff part of AC-9 (no file under api/ or db/ changes and no migration is added). The test above only shows that the page calls no new endpoint. The change records only web files, and tsl's diff check (H5) and the review confirm the rest. Is the review the accepted check for that part?

## Open questions
None. U-1 is left to the review step, so no question is raised.
