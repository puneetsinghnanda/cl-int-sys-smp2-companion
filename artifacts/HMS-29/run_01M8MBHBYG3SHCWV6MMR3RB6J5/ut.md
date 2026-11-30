---
schema: ut-result.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
step: ut
attempt: 1
skill: unit-test@1.4.0
inputs:
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/impl.md
    sha256: ebbf9ff12ccf1c2385c25a747eedfbd4cd52223b32d7c2da1c80614dfe28d763
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/split.md
    sha256: cda3392ba2a60145c3d6c7105b3ffe2e73723a6b61e2ad8f2291b7b47984502a
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: bae919b9de73c09366233b342091d1606a165b3f
    head_sha: 235d2fbf494f3231e73b6825775ed3c34dcd1083
    diff_sha256: b5bc7c96138a19201af2866c795fcde8808ca7340e7eba2a5811379e6515a019
    files: ["web/src/__tests__/SettingsPage.test.tsx"]
claims:
  - id: C1
    text: "Web tests use Vitest with jsdom and `Testing Library`."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Every requirement has a test whose name starts with its `ID`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C3
    text: "The code change is in the Settings list component `RefList`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/impl.md#claim:C1"]
  - id: C4
    text: "Neighbouring page tests render inside a `MemoryRouter` and stub fetch."
    cites: ["sample-system:web/src/__tests__/DoctorsPage.test.tsx#L29"]
  - id: C5
    text: "The Settings lists are loaded from `/api/${kind}`."
    cites: ["sample-system:web/src/api/client.ts#L51"]
  - id: C6
    text: "The test setup cleans up and calls `vi.unstubAllGlobals()` after each test."
    cites: ["sample-system:web/src/__tests__/setup.ts#L6"]
  - id: C7
    text: "The verifier skips coverage, so no run reports `coverage`."
    cites: ["context/test-strategy.md#gaps"]
  - id: C8
    text: "The Settings page had no web tests before this change: other pages have `no web tests`."
    cites: ["context/test-strategy.md#gaps"]
trace: [REQ-1, REQ-2, REQ-3, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-11]
assumed: []
unknown: []
questions: []
---
# Unit tests: HMS-29

## Summary
I added one web test file for the changed `RefList` Doctors cell (C3), in the style the strategy
names: Vitest, jsdom and `Testing Library` (C1), rendered in a `MemoryRouter` with fetch stubbed as
the neighbouring page tests do (C4, C5). Every test name starts with `HMS-29` and the requirement ID
it covers (C2). The tests check the normal path (department and specialization links with the
right filter and no status) and the edge paths: a count of 0 stays plain text, a count of 1 links
with a singular name, and Inactive entries link the same way. They also check that the other cells,
actions, headers and Add forms are unchanged.

Test results and coverage come only from the verifier: tsl records them in checks.json when it runs
the verifier (H3). Coverage is not measured for this project (C7).

REQ-4 (the linked list shows the same number as the count) and REQ-10 (the doctor list is
unchanged) are not unit tests of this change: no API or doctor list code changed, and the existing
`DoctorsPage` tests still run against that page. REQ-4 holds because the link sends no status
filter, which the REQ-1/REQ-2/REQ-3 tests assert.

## Tests
- `web/src/__tests__/SettingsPage.test.tsx` (new; the Settings page had no web tests, C8):
  - HMS-29 REQ-1, REQ-3: a department count links to `/doctors?departmentId=<id>`, with no status.
  - HMS-29 REQ-2, REQ-3: a specialization count links to `/doctors?specializationId=<id>`, with no department or status.
  - HMS-29 REQ-6: Inactive departments and specializations link the same way.
  - HMS-29 REQ-5: a count of 0 is plain text for a department, an Inactive department and a specialization.
  - HMS-29 REQ-5: a count of 1, the first count above 0, is a link.
  - HMS-29 REQ-7: accessible names "3 doctors in Cardiology" and "3 doctors in Test Specialization 001".
  - HMS-29 REQ-8: a count of 1 gives "1 doctor in Test Department 003".
  - HMS-29 REQ-11: the link has no target and selecting it navigates in the same router to the filtered doctor list.
  - HMS-29 REQ-9: Rename, Activate/Deactivate and Delete are shown as before for used, unused and Inactive rows.
  - HMS-29 REQ-9: the column headers and both Add forms are unchanged.

## Known
- REQ-1, REQ-2, REQ-3: the link targets and the absence of a status parameter are asserted.
- REQ-5: plain text for 0, and a link for 1 as the boundary.
- REQ-6: Inactive entries are asserted to link the same way.
- REQ-7, REQ-8: the exact accessible names are asserted.
- REQ-9: the other cells, actions, headers and Add forms are asserted.
- REQ-11: navigation in the same tab is asserted.

## Assumed
None.

## Unknown
None.

## Open questions
None.
