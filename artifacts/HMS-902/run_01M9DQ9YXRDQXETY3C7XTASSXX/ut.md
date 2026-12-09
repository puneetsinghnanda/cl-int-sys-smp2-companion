---
schema: ut-result.v1
run_id: run_01M9DQ9YXRDQXETY3C7XTASSXX
step: ut
attempt: 2
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/impl.md, sha256: 3eb948f32f6befb09224d9c2394bfe7fa8991006e579e9b6f8fe337f6d7b3407}
  - {path: artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/plan.md, sha256: 6d97049ab88e66527dedbad1581d9f1bce385a07a602ed345ddddacb5c1feeaa}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The changed component is the `DoctorsPage` component of the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "Web tests use Vitest with jsdom and `Testing Library`.", cites: ["context/test-strategy.md#layers"]}
  - {id: C3, text: "The doctor page tests live in the existing file `web/src/__tests__/DoctorsPage.test.tsx`, which the new tests extend.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]}
  - {id: C4, text: "That file already has the `renderPage` helper with a stubbed fetch.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C5, text: "The count copies the patient list count, a `muted` paragraph that is a polite live region.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/impl.md#claim:C3"]}
  - {id: C6, text: "A change of search or filter clears the page parameter with `next.delete('page')`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32-L33"]}
  - {id: C7, text: "Pagination prints `Page {page} of {pages}`, so the tests read the total pagination receives from that text.", cites: ["sample-system:web/src/components/Pagination.tsx#L16"]}
  - {id: C8, text: "The client call adds `with_today: 'true'` to the doctor list request.", cites: ["sample-system:web/src/api/client.ts#L61"]}
  - {id: C9, text: "The verifier `skips coverage` because the project has no coverage script.", cites: ["context/test-strategy.md#gaps"]}
  - {id: C10, text: "The impl step changed only `web/src/pages/DoctorsPage.tsx` and its test file, no file under api/ or db/.", cites: ["artifacts/HMS-902/run_01M9DQ9YXRDQXETY3C7XTASSXX/impl.md#L17"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions: []
code:
  - repo: sample-system
    base_sha: b802d949a313482dae8cf258f278e189c17fbc91
    head_sha: d43ed9656aefd1408558bf5cb6e0df25db41ab2b
    diff_sha256: f3e82175d09b6d1ee18ce232fe4b521ffcbd7cf86841fd8e232c2d9d6e7d970b
    files: [web/src/__tests__/DoctorsPage.test.tsx]
---
# Unit tests: HMS-902

## Summary
HMS-902 adds a count line to `DoctorsPage` (C1). It shows "1 doctor" or "<total> doctors" above the table. The tests use Vitest, jsdom and Testing Library (C2) and live in the existing DoctorsPage test file (C3, C4). The impl step had already added seven HMS-902 tests there. This step adds three tests whose data can tell right from wrong:
- page 2 holds exactly the 21st to the 25th doctor (5 rows, total 25), so a count of the rows shown ("5 doctors") fails;
- a search with no match must read "0 doctors" and not "0 doctor";
- a search change takes "25 doctors" on page 2 to "1 doctor", checks that the page parameter is cleared (C6), and so covers the search half of REQ-4 next to the existing status-filter test.

No production code changed. Local type-check and lint passed. Test counts and coverage are not reported here: tsl records them in checks.json when it runs the verifier (H3). The project has no coverage script (C9).

## Tests
web/src/__tests__/DoctorsPage.test.tsx, describe "DoctorsPage match count (HMS-902)":
- Existing: "HMS-902 REQ-1, REQ-3: on page 2 shows the total of every match, not the rows on this page". Total 25 on page 2 shows "25 doctors" and not the 2 rows shown. REQ-1, REQ-3, AC-1.
- Existing: "HMS-902 REQ-2: one match reads "1 doctor"". Search D-0001 with total 1 shows "1 doctor" and never "1 doctors". REQ-2, AC-2.
- Existing: "HMS-902 REQ-3, REQ-7: no match shows "0 doctors" and keeps the empty message and pagination". Total 0 shows "0 doctors", "No doctors match." and the Pagination nav. REQ-3, REQ-7, AC-3, AC-8.
- Existing: "HMS-902 REQ-4: the count follows a filter change and the page parameter is cleared". "25 doctors" on page 2, then Status Inactive with total 1 shows "1 doctor". The new request has status=INACTIVE and page=1. REQ-4, AC-4.
- Existing: "HMS-902 REQ-5, REQ-6: the count is a muted polite live region between the filters and the table". The count is a P with class muted (C5) and aria-live polite, after the search form and before the table. REQ-5, REQ-6, AC-5, AC-6.
- Existing: "HMS-902 REQ-7, REQ-8: columns, Today links and pagination are unchanged and the page still asks for today counts". It checks:
  - the column headers Code to Today, in order;
  - the Today link to doctorId=1;
  - "Page 1 of 3" for total 45, so pagination receives the response total (C7);
  - the request carries with_today=true (C8).
  REQ-7, REQ-8, AC-7, AC-10.
- Existing: "HMS-902 REQ-7: a failed list request shows the error and no count line". A 500 response shows the error banner and no "<n> doctor(s)" text. REQ-7, AC-9.
- New: "HMS-902 REQ-1, REQ-3 edge: page 2 holding the 21st to the 25th doctor reads "25 doctors", not the 5 rows shown". Rows Test Doctor 021 to 025 on page 2 with total 25 show "25 doctors", never "5 doctors", and "Page 2 of 2". The request asks for page=2. REQ-1, REQ-3, AC-1.
- New: "HMS-902 REQ-3 edge: a search with no match reads "0 doctors", not "0 doctor"". The search "Test No Match" with total 0 shows "0 doctors". The request carries the search text. REQ-3, AC-3.
- New: "HMS-902 REQ-4, REQ-2: the count follows a search change from "25 doctors" to "1 doctor" and the page parameter is cleared". Typing D-0001 on page 2 changes "25 doctors" to "1 doctor" without a reload. The last request has q=D-0001 and page=1, not page=2. REQ-4, REQ-2, AC-4, AC-2.

AC-11 (REQ-9) is not covered by a unit test; see U-1.

## Known
- REQ-1: the count reads the response total across pages (AC-1 tests, including the 21st to 25th doctor case).
- REQ-2: a total of 1 reads "1 doctor" (AC-2, AC-4 tests).
- REQ-3: totals other than 1, including 0 and 25, read "<total> doctors" (AC-1, AC-3 tests).
- REQ-4: the count follows both a status filter change and a search change, and the page parameter is cleared (C6).
- REQ-5: the count is a muted paragraph between the filter form and the table (C5).
- REQ-6: the count has aria-live polite (C5).
- REQ-7: columns, Today links, empty message, pagination and the error banner are unchanged (C7).
- REQ-8: the page still calls the existing client with with_today=true (C8). No file under api/ changed (C10).

## Assumed
None.

## Unknown
- U-1 (non-blocking): AC-11 (REQ-9, no database change) and the "no file under api/" half of AC-10 are facts about the diff, not about runtime behaviour, so a unit test cannot check them. The measured diff of this step and of the impl step names only web files (C10). The H5 diff check confirms this, not a test. Question for the tech lead: is the diff check enough evidence for AC-11?

## Open questions
None.
