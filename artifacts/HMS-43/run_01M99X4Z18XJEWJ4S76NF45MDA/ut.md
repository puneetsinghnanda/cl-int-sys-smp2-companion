---
schema: ut-result.v1
run_id: run_01M99X4Z18XJEWJ4S76NF45MDA
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md, sha256: 1f24c40df8165ebd884c75a63705d2cdb27f733a05bdf48d31521ed62e3e73fc}
  - {path: artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/plan.md, sha256: 5b62605a521e4e65baf597ee64d99d543dac1d3d12a02eb623843800461f0609}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "Existing patient list page tests live in `web/src/__tests__/PatientsPage.test.tsx`, so the new tests extend that file.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
  - {id: C2, text: "Web tests use Vitest with jsdom and `Testing Library`.", cites: ["context/test-strategy.md#layers"]}
  - {id: C3, text: "Every requirement has a test whose name `starts with its ID`, so each new test name starts with HMS-43 REQ-n.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C4, text: "The verifier `skips coverage`, so no coverage is reported for this run.", cites: ["context/test-strategy.md#gaps"]}
  - {id: C5, text: "List responses carry `total`, which the count line shows.", cites: ["context/conventions.md#lists"]}
  - {id: C6, text: "Clear search clears q through the page's `existing parameter helper`, which also drops page.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md#claim:C3"]}
  - {id: C7, text: "The control shows while the box holds any text, `spaces included`.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md#claim:C4"]}
  - {id: C8, text: "The user chose `Keep Status` when Clear search is selected with a Status filter set.", cites: ["runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-01"]}
  - {id: C9, text: "The user chose `Show it` for search text made only of spaces.", cites: ["runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-02"]}
  - {id: C10, text: "After clearing, `keyboard focus` moves to the search box.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md#claim:C6"]}
  - {id: C11, text: "The only production file the change touched is `web/src/pages/PatientsPage.tsx`.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md#claim:C2"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7]
assumed: [TP-1]
unknown:
  - {id: U-1, blocking: false}
questions: []
code:
  - repo: sample-system
    base_sha: b2ffc8e184a5f7412f78cbb53260a1febf91099e
    head_sha: 891280cbe147a48ba4df2a653ec00c6ec5e52f16
    diff_sha256: 6e44afd01cdde4bb03d7dfa239c7fbbf7098acfb2fda9c260c2901a8aeb5862c
    files: [web/src/__tests__/PatientsPage.test.tsx]
---
# Unit tests: HMS-43

## Summary
I added 15 tests to the existing patient list test file (C1) in a new describe block, `PatientsPage Clear search (HMS-43)`. They use Vitest, jsdom and Testing Library (C2), and each test name starts with its requirement ID (C3). The tests render `PatientsPage` in a `MemoryRouter` that starts at a given address. They stub `fetch` with obviously fake patients (Test Patient 001 and so on). A small location probe exposes the address.

The test data can tell right from wrong. The full list holds 45 patients over 3 pages and the search matches 25 over 2 pages, so every count, page and row shows whether a search response or a full-list response is on screen (C5). Each test that starts on page 2 checks that the next request carries page 1.

The two answers from this run each have a test that fails if the code followed the other option. Status is kept (C8, AC-7), and text made only of spaces shows the control (C9, AC-2). Clearing goes through the existing parameter helper (C6), shows the control while the box holds any text, spaces included (C7), and moves keyboard focus to the search box (C10).

The local type-check and lint pass. tsl records test results and coverage in checks.json when it runs the verifier (H3). The verifier skips coverage for this project (C4). No production code was changed.

## Tests
web/src/__tests__/PatientsPage.test.tsx, describe `PatientsPage Clear search (HMS-43)`:
- HMS-43 REQ-1 (AC-1): at `?q=Test` the count line reads exactly "25 patients Clear search", so the control sits in the count line right after the count text. It is a `type="button"` element. REQ-1, AC-1.
- HMS-43 REQ-1 edge (AC-2): at `?q=%20%20%20` (three spaces) the control shows, and the request sends q as the three spaces. The test fails if the code trims q, which is the option the user did not choose (C9). REQ-1, AC-2.
- HMS-43 REQ-2 (AC-3): at `/patients` with no q, the count is the full 45, the box is empty and no Clear search control shows. REQ-2, AC-3.
- HMS-43 REQ-2 (AC-4): the user types "Test", the control appears, and then the user deletes the text by hand. Once the list reloads (45 patients), the control is gone. REQ-2, AC-4.
- HMS-43 REQ-3 (AC-5): starting from page 2 of the search (Test Patient 121 shown, box holds "Test"), selecting Clear search empties the box and leaves no q in the address. REQ-3, AC-5.
- HMS-43 REQ-4 (AC-6): starting from page 2 with no Status set, selecting Clear search sends a request without q or status and with page=1. Page 1 of all patients shows (Test Patient 001 and 002, no 121), and the address has no page. REQ-4, AC-6.
- HMS-43 REQ-4 (AC-7): starting from page 2 with Status Inactive, selecting Clear search sends status=INACTIVE and page=1 without q. The Status select still reads INACTIVE, and so does the address. The test fails if Status is reset, which is the option the user did not choose (C8). REQ-4, AC-7.
- HMS-43 REQ-5 (AC-8): the search shows 25 of 45. After Clear search the count reads "45 patients", the total from the new response in the page's existing wording, and "25 patients" is gone. REQ-5, AC-8.
- HMS-43 REQ-6 (AC-9): the user focuses the control and clicks it with a pointer. Keyboard focus moves to the search box and stays there after the list reloads (C10). REQ-6, AC-9.
- HMS-43 REQ-6 (AC-10): the focused native button gets Enter, followed by the click a browser sends (TP-1). The box is empty and has keyboard focus. REQ-6, AC-10.
- HMS-43 REQ-7 (AC-11): the column headers are Code, Name, Age, Gender, Phone, Status, Next appointment, in that order, both with search text and without it. REQ-7, AC-11.
- HMS-43 REQ-7 (AC-12): with no search text, one patient reads "1 patient" and two patients read "2 patients". Neither shows Clear search. REQ-7, AC-12.
- HMS-43 REQ-7 edge (AC-13): a search that matches nothing shows "0 patients", the existing "No patients match." message and the Clear search control. REQ-7, AC-13.
- HMS-43 REQ-7 (AC-14): after Clear search, Next requests page=2 without q. Page 2 of all patients shows (Test Patient 021), the count stays "45 patients", and the address carries page=2 and no q. REQ-7, AC-14.
- HMS-43 REQ-3 error: the reload after Clear search fails with a 500. The error message shows, the box stays empty, and neither the count line nor the control shows. REQ-3.

Existing tests in the same file still check the count wording and the empty message without search text (`REQ-1: one match reads "1 patient"`, `REQ-3, REQ-4: no match shows "0 patients" and keeps the empty message`). They support AC-12 and AC-13.

AC-15 and AC-16 (REQ-8, REQ-9) are about the change's file list, not page behaviour. They are listed under Unknown (U-1).

## Known
- REQ-1: AC-1 and AC-2 tests (C7, C9).
- REQ-2: AC-3 and AC-4 tests.
- REQ-3: AC-5 test and the failed-reload error test.
- REQ-4: AC-6 and AC-7 tests (C6, C8).
- REQ-5: AC-8 test (C5).
- REQ-6: AC-9 and AC-10 tests (C10).
- REQ-7: AC-11 to AC-14 tests.

## Assumed
- TP-1: jsdom does not turn Enter on a focused button into a click, and no user-event package is installed, so the AC-10 test sends the keydown and then the click itself. Basis: the control is a native `<button type="button">`, and browsers activate a native button on Enter. The test asserts the element is a BUTTON so that this basis holds. A real-browser check of Enter would confirm it; the strategy notes that no page is tested end to end in a browser (context/test-strategy.md#gaps).

## Unknown
- U-1 (non-blocking): AC-15 (REQ-8, no API change) and AC-16 (REQ-9, no database change) cannot be checked by a unit test, because they are about which files the change touched. The implementation step reports only `web/src/pages/PatientsPage.tsx` as changed (C11). This step adds only `web/src/__tests__/PatientsPage.test.tsx`. The reviewer can confirm both from the code[] file lists. Question for the tech lead: is the file-list evidence enough for AC-15 and AC-16?

## Open questions
No open questions.
