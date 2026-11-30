---
schema: change.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
step: impl
attempt: 1
skill: implement@1.5.0
inputs:
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/design.md
  sha256: cf7b9917aa0325a78c3b50cc63d3ed637d77e58c51504d1801c980e19f3db53e
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/split.md
  sha256: be06086fbee785ad065e91dfd1640b36eeaeb92e89d6f9535ccc1924cedd9147
- path: context/conventions.md
  sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
- path: context/generated/module-map.json
  sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
- repo: sample-system
  base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
  head_sha: f20caa8002f6085e68fd6fc0f86a071dc3aa0595
  diff_sha256: 64fe6b1090a6d6894b257842de629f54ca96f6c8b9fa70703fe8bf74f9c304e9
  files:
  - web/src/pages/PatientDetailPage.tsx
claims:
- id: C1
  text: "The design changes only CO-1 `PatientDetailPage`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/design.md#item:CO-1"]
- id: C2
  text: "The patient page is rendered by `PatientDetailPage`."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientDetailPage.tsx:PatientDetailPage"]
- id: C3
  text: "The Registered on value uses the existing `dateTime` helper."
  cites: ["sample-system:web/src/lib/format.ts#L21"]
- id: C4
  text: "The time zone comes from the existing `useSettings` hook."
  cites: ["sample-system:web/src/hooks/useSettings.tsx#L12"]
- id: C5
  text: "The value is the patient's existing `registeredAt` field."
  cites: ["sample-system:web/src/api/types.ts#L86"]
- id: C6
  text: "The new row follows the existing `Date of birth` row."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L49"]
- id: C7
  text: "Logs never carry `contact details` or medical history; this change adds no logging."
  cites: ["context/conventions.md#logging-and-data"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [CO-1]
assumed: []
unknown: []
questions: []
summary: "PatientDetailPage (CO-1) now shows a Registered on row after Date of birth, formatted with dateTime in the hospital time zone from useSettings; no other file changes."
---
# Change: HMS-41

## Summary
CO-1 `PatientDetailPage` now shows a "Registered on" row directly after the Date of birth row. The
value is `dateTime(p.registeredAt, timeZone)`: the existing `registeredAt` field (record creation
time, A-01) formatted by the existing `dateTime` helper (CO-2) in the hospital time zone from
`useSettings()` (CO-3), so it reads like appointment times and shows the hospital's day near
midnight. `useSettings()` is called with the other hooks, before the page's early returns, to keep
React's hook order stable. No API, type, list, form, other page or test changes (design EP-1, EP-2,
CO-4, CO-5 are used as they are). The design asks for no regression tests; the unit-test step
covers the stories. Local typecheck and lint pass.

## Changes
- web/src/pages/PatientDetailPage.tsx (CO-1): import `useSettings` and `dateTime`; read `timeZone`
  from `useSettings()`; add `<dt>Registered on</dt><dd>{dateTime(p.registeredAt, timeZone)}</dd>`
  after the Date of birth pair. 4 lines added, 1 changed.

## Known
- CO-1: changed exactly as the design says (C1, C2), using the existing helper, hook and field
  (C3, C4, C5) and placed after Date of birth (C6); no logging added (C7).

## Assumed
None.

## Unknown
None.

## Open questions
None.
