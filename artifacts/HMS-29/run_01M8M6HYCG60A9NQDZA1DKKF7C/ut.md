---
schema: ut-result.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
step: ut
attempt: 1
skill: unit-test@1.4.0
inputs:
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md
    sha256: db96251149f08f26eb46e84db811c01ed097f1b02174dd971b116cb13c4042ad
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/split.md
    sha256: 490a4a4869b22b24cf30048778ff26f321b7805bf549411ebec627234bc4ebe2
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Web tests use Vitest with `jsdom` and Testing Library."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Every requirement has a test whose name starts with its ID, for example `DOC-1`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C3
    text: "Existing page tests live next to `web/src/__tests__/DoctorsPage.test.tsx`, so the new Settings page test goes in the same folder."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]
  - id: C4
    text: "Before this step the Settings page had no web test: other pages `have no web tests`."
    cites: ["context/test-strategy.md#gaps"]
  - id: C5
    text: "The verifier `skips coverage`, so no coverage is reported."
    cites: ["context/test-strategy.md#gaps"]
  - id: C6
    text: "`DOCTOR_FILTER` maps departments to departmentId and specializations to specializationId."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#claim:C1"]
  - id: C7
    text: "`doctorsLinkLabel` builds the accessible name, with \"doctor\" when the count is 1."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#claim:C2"]
  - id: C8
    text: "A count above 0 renders a `Link` to /doctors with the entry's filter parameter."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#claim:C3"]
  - id: C9
    text: "A count of 0 renders `e.doctorCount` as plain text."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#claim:C4"]
  - id: C10
    text: "The doctor list reads its department filter from the URL parameter `departmentId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L21"]
  - id: C11
    text: "The doctor list reads its specialization filter from the URL parameter `specializationId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L22"]
  - id: C12
    text: "The doctor list's empty status option reads `Any status`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L56"]
  - id: C13
    text: "The doctor list pages through its results with the existing `Pagination` component."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]
  - id: C14
    text: "The shared web test setup restores stubbed fetch after each test with `unstubAllGlobals`."
    cites: ["sample-system:web/src/__tests__/setup.ts#L6"]
  - id: C15
    text: "Server-side doctor filtering is already covered by the API test `DOC-2: lists 20 per page by name, with search and filters`."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/doctors.test.ts"]
  - id: C16
    text: "The accessible-name pattern, singular for a count of 1, was confirmed as in `1 doctor in Cardiology`."
    cites: ["runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/ide-answers.md#a-02"]
  - id: C17
    text: "The linked list's count is its `total across all pages`, as confirmed."
    cites: ["runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/ide-answers.md#a-01"]
  - id: C18
    text: "Each Settings list shows `ErrorBanner` only for an action error, not for a failed list load."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L56"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: "When the departments or specializations list fails to load, the Settings page shows an empty table with no error message. Should a follow-up ticket add an error message for a failed list load?"
    why: "The HMS-29 error-path test shows no broken count links appear when a list fails, but the page also stays silent about the failure. Changing that is outside HMS-29, which keeps the rest of the page unchanged (REQ-8)."
    evidence: ["sample-system:web/src/pages/SettingsPage.tsx#L56", "sample-system:web/src/hooks/useAsync.ts#L19", "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/split.md#item:S-5"]
    options: ["Raise a follow-up ticket", "Keep as is"]
    default: "Keep as is for HMS-29; no change in this run."
code:
  - repo: sample-system
    base_sha: f3c3ad0c80684c36ad44f19c2f563b3c7ab82d6b
    head_sha: 6e9bcbd9afc532d73d2aefd2d1c561086e4da760
    diff_sha256: 2fc6aeae5858b66bba0add57ee42e94f530be25d82347cb7c5a9091ce8d06f01
    files: [web/src/__tests__/SettingsPage.test.tsx]
---
# Unit tests: HMS-29

## Summary
One new web test file, web/src/__tests__/SettingsPage.test.tsx, tests the Settings page Doctors count links. It uses Vitest, jsdom and Testing Library like the other web tests (C1). It sits next to the existing page tests (C3), because the Settings page had no web test before (C4). Every test name starts with `HMS-29 REQ-n` (C2).

What the tests cover:
- `DOCTOR_FILTER` (C6): a count above 0 renders a `Link` (C8) with `departmentId` or `specializationId`, and with no status parameter.
- `doctorsLinkLabel` (C7): the plural name and the singular name, using the confirmed pattern (C16).
- The 0 branch (C9): plain text, with no link.
- The rest of each row and table, which stays unchanged.

The tests then follow the link into the real doctor list. They check that it reads the filter (C10, C11), shows Any status (C12), lists the Inactive doctor and reaches page 2 through the existing paging with the filter kept (C13, C17). Changing a filter or adding a second filter behaves as before. Each test stubs `fetch` with invented data ("Test Department 001", "Test Doctor 001") and makes no network calls. The shared setup removes the stub after each test (C14). The API test DOC-2 already covers filtering on the server (C15).

No production code was changed. tsl runs the verifier (H3) and records the test results in checks.json. The verifier skips coverage (C5), so this artifact has no tests or coverage keys.

## Tests
- web/src/__tests__/SettingsPage.test.tsx, "SettingsPage Doctors count links (HMS-29)":
  - REQ-1: a department count of 3 links to `/doctors?departmentId=7`.
  - REQ-2: a specialization count of 3 links to `/doctors?specializationId=4`.
  - REQ-3 edge: every count link has exactly one parameter, the one for its own kind, and never `status`.
  - REQ-6: Inactive entries link the same way as Active ones.
  - REQ-5 edge: a count of 0 shows plain text "0" with no link, for Active and Inactive departments and for a specialization.
  - REQ-7: links are named "3 doctors in Test Department 001" and "3 doctors in Test Specialization 001".
  - REQ-7 edge: a count of 1 is named "1 doctor in ...", and no "1 doctors" name appears.
  - REQ-8: headers stay Name, Doctors, Status, Actions. Name and status cells have no link. The actions stay Rename, Deactivate or Activate, plus Delete only when the count is 0.
  - REQ-5 error: when the departments request fails, that table renders no count links. The specializations links still render.
- web/src/__tests__/SettingsPage.test.tsx, "SettingsPage Doctors count opens the doctor list (HMS-29)":
  - REQ-1, REQ-3: a department count opens the list with the Department filter set, no Specialization filter and Status at Any status. The API call has no status, and the Inactive doctor is listed.
  - REQ-2, REQ-3: the same check for a specialization count.
  - REQ-6: an Inactive department's count opens the list the same way.
  - REQ-4 edge: a count of 25 opens page 1 of 2 with 20 doctors. Next reaches page 2 with 5 doctors, and the department filter is kept.
  - REQ-9: after arriving from a department count, changing the department updates the list request.
  - REQ-9: after arriving from a specialization count, changing the specialization and then adding a department sends both filters.
  - REQ-9 edge: opening the doctor list directly sets no filter.

## Known
- S-1: department links, their filter, Any status, the Inactive doctor, paging past one page and Inactive departments are tested (C6, C8, C10, C12, C13).
- S-2: specialization links, their filter, Any status and Inactive specializations are tested (C6, C8, C11, C12).
- S-3: a count of 0 stays plain text for Active and Inactive entries (C9).
- S-4: the plural and singular accessible names are tested for both kinds (C7, C16).
- S-5: the name, status and actions cells and the table headers stay as they were (C9).
- S-6: the doctor list opened directly, filter changes and combined filters behave as before (C10, C11, C15).

## Assumed
None.

## Unknown
- U-1 (non-blocking): when a list fails to load, the Settings page shows an empty table with no error message. Only action errors show an `ErrorBanner` (C18). This behaviour is older than HMS-29 and HMS-29 did not change it. The error-path test confirms that no broken link appears. See Q-01.

## Open questions
- Q-01 (non-blocking, ask the tech lead): should a follow-up ticket add an error message to the Settings page for a failed list load? Default: keep it as it is for HMS-29.
