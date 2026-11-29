---
schema: change.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
step: impl
attempt: 4
skill: implement@1.4.0
inputs:
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/design.md
    sha256: 3f3f33d9945735e793d04c7b1d79ba686700ce56dcdee71f6f8566e08928873c
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/split.md
    sha256: 490a4a4869b22b24cf30048778ff26f321b7805bf549411ebec627234bc4ebe2
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 8cef2a28b6b1d21c2eba943b7db48c48fb39b5ba
    diff_sha256: 5b75a00f27fa44bc5c6d9474a73ed8b82a8f65f0957198f934d2c7b70b78b688
    files: [web/src/pages/SettingsPage.tsx]
claims:
  - id: C1
    text: "`DOCTOR_FILTER` maps departments to departmentId and specializations to specializationId."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L12"]
  - id: C2
    text: "`doctorsLinkLabel` returns \"<count> doctors in <name>\", with \"doctor\" when the count is 1."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L15-L17"]
  - id: C3
    text: "A count above 0 renders a `Link` to /doctors with the entry's filter parameter and the label as its accessible name."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L71-L74"]
  - id: C4
    text: "A count of 0 renders `e.doctorCount` as plain text."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L75-L77"]
  - id: C5
    text: "The page imports the existing `query` helper from the API client."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L3"]
  - id: C6
    text: "The doctor list reads its department filter from the URL parameter `departmentId`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/design.md#claim:C12"]
  - id: C7
    text: "With no status parameter, the doctor list's status filter shows `Any status`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/design.md#claim:C14"]
  - id: C8
    text: "The design changes only the `RefList` Doctors cell on the Settings page."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/design.md#item:CO-1"]
  - id: C9
    text: "The tech lead decided to build on the `pinned SHA` 7681f87, with the run branch clean and SettingsPage.tsx identical to it."
    cites: ["runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01"]
  - id: C10
    text: "The tech lead decided to build from scratch on the run branch and to treat the attempt-2 security-scan timeout as a `fluke`."
    cites: ["runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-02"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [CO-1, CO-2, CO-3]
assumed: []
unknown: []
questions: []
summary: "Settings page Doctors counts above 0 now link to the doctor list filtered by departmentId or specializationId, with no status filter and an accessible name such as \"3 doctors in Cardiology\"; a count of 0 stays plain text. One file changed: web/src/pages/SettingsPage.tsx (CO-1 to CO-3), built from scratch on the run branch at 7681f87 as decided in runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01 and #q-02."
---
# Change: HMS-29

## Summary
The change is built from scratch on the run branch at base 7681f87. The tech lead recorded this decision in runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01 (C9) and runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-02 (C10). Everything is in web/src/pages/SettingsPage.tsx:
- CO-3: a new `DOCTOR_FILTER` map from list kind to the doctor list's URL parameter (C1). These are the parameters the doctor list already reads (C6).
- CO-2: a new `doctorsLinkLabel` helper that builds the accessible name, "3 doctors in Cardiology" or "1 doctor in Cardiology" (C2).
- CO-1: in `RefList` (C8), the Doctors cell renders a react-router `Link` to `/doctors` plus `query({ [DOCTOR_FILTER[kind]]: e.id })` when the count is above 0 (C3, C5). Otherwise it renders the number as plain text (C4).

No `status` parameter is set, so the doctor list opens at "Any status" (C7). No API, type, test or other file changed. The name, status and actions cells are untouched, and so is the doctor list (REQ-8, REQ-9).

Verifier: in attempt 2 the security scan (H3) timed out on the unchanged base, after reporting 4 findings. The tech lead recorded the timeout as a fluke (C10). H3 passed when it was rerun on this change in attempt 3. The code is the same in this attempt.

## Changes
- web/src/pages/SettingsPage.tsx: imports `Link` and `query`; adds `DOCTOR_FILTER` (CO-3) and `doctorsLinkLabel` (CO-2); renders the Doctors count as a link (CO-1).

No tests were added. The design asks for no regression tests, and broad unit tests belong to the unit-test step. The run branch has no existing SettingsPage test to update.

## Known
- CO-1: the `RefList` Doctors cell now links counts above 0 and keeps 0 as plain text (C3, C4).
- CO-2: `doctorsLinkLabel` gives the confirmed wording (C2).
- CO-3: `DOCTOR_FILTER` uses the doctor list's own parameters (C1, C6).

## Assumed
None.

## Unknown
None.

## Open questions
None. The base questions are answered in runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01 and runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-02.
