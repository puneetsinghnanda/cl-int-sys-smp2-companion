---
schema: ut-result.v1
run_id: run_01M97YNGKR3ZGAV5SWBHY3KM2S
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - path: artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/impl.md
    sha256: c351f499c9dc4f2f44cb4b1e40d1508a6114863eb4da49a1d2e5ad71d9c05e2f
  - path: artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md
    sha256: 809bfe491b857a0b04c36200e552dbc5214c1c9329c03ce64d31940d2a65d345
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 406aa3a7ab880c216ea8e57436b72abb7afdb5d7
    head_sha: b793cc822509e7f569fc7719f02ea642db427b76
    diff_sha256: 5336f713d7f263d5b5743f664a8f7caf51856db9300be9a57f5a91f07c249051
    files: ["web/src/__tests__/DoctorsPage.test.tsx"]
claims:
  - id: C1
    text: "The doctor list already has a web test file, `web/src/__tests__/DoctorsPage.test.tsx`, which the new tests extend."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]
  - id: C2
    text: "Web tests use Vitest with jsdom and `Testing Library`."
    cites: ["context/test-strategy.md#layers"]
  - id: C3
    text: "Every requirement has a test whose name `starts with its ID`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C4
    text: "The verifier `skips coverage`, so no run reports coverage."
    cites: ["context/test-strategy.md#gaps"]
  - id: C5
    text: "The production change under test is `DoctorsPage` in web/src/pages/DoctorsPage.tsx."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/impl.md#claim:C1"]
  - id: C6
    text: "The plan keeps the doctor list API `existing`, so no API test is added."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-2"]
  - id: C7
    text: "The plan keeps the database `existing`, so no database test is added."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-3"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: "AC-10 and AC-11 (no API change, no database change) are checks on the diff, not unit tests. Is the run's code[] file list, which names only web files, enough evidence for them?"
    why: "A unit test cannot prove that a file was not changed; only the branch diff can."
    evidence: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/impl.md#claim:C1", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-2", "artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/plan.md#item:CO-3"]
    options: ["Yes: the code[] file lists of impl and ut are the evidence", "No: the PR reviewer confirms by reading the diff"]
    default: "Yes: the code[] file lists of impl and ut are the evidence"
---
# Unit tests: HMS-45

## Summary
Ten Vitest and Testing Library tests (C2) are added in a new `DoctorsPage match count (HMS-45)` block of the existing doctor list test file (C1). They cover the count paragraph added to `DoctorsPage` (C5). A fake list API filters 25 invented doctors (Test Doctor 001 to Test Doctor 025) by search and department, returns them 20 to a page, and reports the total over all pages. So a count built from the rows on the page fails AC-1 and AC-2. Each test name starts with HMS-45 and its REQ ids (C3). The normal paths (AC-1 to AC-9) and one error path (a failed list request shows no count) are covered. AC-10 and AC-11 are diff checks, not unit tests (U-1). No API or database tests are added (C6, C7). Local type-check and lint pass. tsl records the test results in checks.json when it runs the verifier (H3). The verifier skips coverage (C4), so this artifact reports none.

## Tests
web/src/__tests__/DoctorsPage.test.tsx:
- 25 matches with 20 rows on page 1 read "25 doctors", not "20 doctors", and the count sits before the table — REQ-1, REQ-2, REQ-4 — AC-1
- page 2, holding only the 21st to the 25th doctor, still reads "25 doctors", not "5 doctors" — REQ-2 — AC-2
- exactly one match reads "1 doctor", not "1 doctors" — REQ-3 — AC-3
- no match reads "0 doctors" and the "No doctors match." message stays — REQ-4, REQ-8 — AC-4
- picking a department that holds one doctor changes "25 doctors" to "1 doctor" and sends departmentId — REQ-5 — AC-5
- starting on page 2, a search that matches no doctor changes "25 doctors" to "0 doctors" — REQ-5 — AC-6
- the count is a paragraph with class muted — REQ-6 — AC-7
- the count has aria-live set to polite — REQ-7 — AC-8
- with 25 matches the columns, the four filter controls and "Page 1 of 2" with an enabled Next button are unchanged — REQ-8 — AC-9
- a failed list request shows the error banner and no count line (error path) — REQ-1
- existing HMS-6 test "adds a Today column after the existing columns" still pins the unchanged columns — REQ-8 — AC-9

## Known
- REQ-1: the count shows above the table (AC-1), and is absent when the request fails.
- REQ-2: the count reads the total over all pages on pages 1 and 2 (AC-1, AC-2).
- REQ-3: the singular "1 doctor" (AC-3).
- REQ-4: the plural, including "25 doctors" and "0 doctors" (AC-1, AC-4).
- REQ-5: the count follows a department filter and a search (AC-5, AC-6).
- REQ-6: class muted (AC-7).
- REQ-7: aria-live polite (AC-8).
- REQ-8: columns, filters, pagination and the empty message are unchanged (AC-4, AC-9).
- REQ-9: no API file is in the change (C6); see U-1 for AC-10.
- REQ-10: no database file is in the change (C7); see U-1 for AC-11.

## Assumed
None.

## Unknown
- U-1 (non-blocking): AC-10 and AC-11 cannot be unit-tested, because a test cannot show that a file was not changed. The evidence is the branch diff: the impl change lists only web/src/pages/DoctorsPage.tsx and this step lists only the test file. Q-01 asks whether that is enough.

## Open questions
- Q-01 (non-blocking, tech lead): is the run's code[] file list, which names only web files, enough evidence for AC-10 and AC-11? Default: yes.
