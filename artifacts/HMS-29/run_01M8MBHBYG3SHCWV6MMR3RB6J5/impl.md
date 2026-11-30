---
schema: change.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
step: impl
attempt: 1
skill: implement@1.4.0
inputs:
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/design.md
    sha256: f3645e31a3ecae729b7058d85cac1014c4bbcce2a2e8fd87b8b55a2814045c51
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/split.md
    sha256: cda3392ba2a60145c3d6c7105b3ffe2e73723a6b61e2ad8f2291b7b47984502a
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 21fe0609ec589a6b9465ecc783ff328b4a26146a
    diff_sha256: 4ec8c37436e30431cafda046954a1206604791aa6b6221604a142b4c55541a72
    files: ["web/src/pages/SettingsPage.tsx"]
claims:
  - id: C1
    text: "The design changes only the Doctors cell of `RefList`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/design.md#item:CO-1"]
  - id: C2
    text: "Before the change the Doctors cell rendered plain text `{e.doctorCount}`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/design.md#claim:C2"]
  - id: C3
    text: "The doctor list reads the department filter from `departmentId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L21"]
  - id: C4
    text: "The doctor list reads the specialization filter from `specializationId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L22"]
  - id: C5
    text: "The `query` helper leaves out empty and undefined values: `v !== ''`."
    cites: ["sample-system:web/src/api/client.ts#L42"]
  - id: C6
    text: "In-app links use `Link` from react-router-dom."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L1"]
  - id: C7
    text: "The doctor list is the route `/doctors`."
    cites: ["sample-system:web/src/App.tsx#L26"]
  - id: C8
    text: "For a count of 1 the accessible name is singular: `1 doctor in Cardiology`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-8", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-01"]
  - id: C9
    text: "The accessible name follows the example `3 doctors in Cardiology`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/split.md#item:S-4"]
  - id: C10
    text: "The `Kind` of a Settings list is departments or specializations."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L8"]
  - id: C11
    text: "The design asks for no API, type or doctor list change: the doctor list endpoint `/api/doctors` is existing."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/design.md#item:EP-3"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [CO-1]
assumed: []
unknown: []
questions: []
summary: "Settings page Doctors count is a same-tab link to the doctor list filtered by departmentId or specializationId (no status, so any status) when above 0, with an accessible name such as '3 doctors in Cardiology' or '1 doctor in Cardiology'; 0 stays plain text. One file changed: web/src/pages/SettingsPage.tsx (design CO-1)."
---
# Change: HMS-29

## Summary
This implements design component CO-1 and nothing else (C1). In `RefList` in
`web/src/pages/SettingsPage.tsx`, the Doctors cell used to render `{e.doctorCount}` as plain text (C2).
Now, when the count is above 0, it renders a react-router `Link` (C6) to `/doctors` (C7). The query
string is built with the existing `query` helper (C5) from one parameter: `departmentId` for the
departments list and `specializationId` for the specializations list (C3, C4), chosen from the
list's `Kind` (C10). No status parameter is sent, so the doctor list opens at "Any status" and its
total matches the Settings count. The link has no condition on the entry's status, so Active and
Inactive entries behave the same. Its `aria-label` reads "<n> doctors in <name>", or "1 doctor in
<name>" for a count of 1 (C8, C9). A count of 0 is rendered as plain text, as before. A `Link`
navigates in the same tab.

Nothing else changed: the other cells, the Rename/Activate/Deactivate/Delete actions, the Add form,
`DoctorsPage`, the API and the types are untouched, as the design marks them existing (C11).

## Changes
- `web/src/pages/SettingsPage.tsx` (CO-1):
  - imports `Link` from react-router-dom and `query` from `../api/client`;
  - adds `filterKey` in `RefList` (`departmentId` or `specializationId` by `kind`);
  - the Doctors cell renders the count link when `e.doctorCount > 0`, otherwise the plain count.
- Tests: none added. The design asks for no regression test and no existing test pins the Doctors
  cell; the unit-test step covers the acceptance criteria.

## Known
- CO-1: changed as the design says; the file, the URL parameters, the helper and the route are all proven (C1 to C7, C10).

## Assumed
None.

## Unknown
None.

## Open questions
None.
