---
schema: secure-review.v1
run_id: run_01MA9GTVW8YTEPRPR1FNX83CKB
step: secrev
attempt: 2
skill: secure-code-review@1.4.0
inputs:
  - {path: artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/impl.md, sha256: f32bb8b2b3a0d24e818abef41c417418efd79c0f1b723b13b9c814d9649f6d45}
  - {path: context/conventions.md, sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8}
  - {path: context/architecture.md, sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d}
pack_sha: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
claims:
  - {id: C1, text: "The change lists three changed files, all in the web app, including `web/src/styles.css`; no API, database or package file is changed.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/impl.md#L44"]}
  - {id: C2, text: "The tag content is the fixed JSX text `New patient` (and \"New\"), rendered as React text with no raw HTML.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L104"]}
  - {id: C3, text: "Whether the tag shows depends only on the row's `registeredAt`, the settings zone and the clock.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L103"]}
  - {id: C4, text: "The patient list query selects `created_at` and no medical history columns.", cites: ["sample-system:api/src/repositories/patientRepo.ts#L35"]}
  - {id: C5, text: "The list query is documented as one that `never selects medical history`.", cites: ["sample-system:api/src/repositories/patientRepo.ts#L34"]}
  - {id: C6, text: "`hospitalDay` falls back to Asia/Kolkata when the settings zone is missing or invalid.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L23-L29"]}
  - {id: C7, text: "`todayIn` formats the instant with `Intl.DateTimeFormat`, which throws on an invalid Date.", cites: ["sample-system:web/src/lib/format.ts#L33"]}
  - {id: C8, text: "API routes declare their permission with `requirePermission`; the change adds or alters no route.", cites: ["context/architecture.md#identity"]}
  - {id: C9, text: "Logs must never carry request bodies, `contact details` or medical history; the change adds no logging.", cites: ["context/conventions.md#logging-and-data"]}
  - {id: C10, text: "The web app's runtime dependency react stays locked at `18.3.1`; no manifest is in the changed files.", cites: ["context/generated/dependency-graph.json#dep:sample-system:web/package.json:react"]}
  - {id: C11, text: "The new test fixture phone is in the unassigned `+91 00000` seed range, so it is not personal data.", cites: ["context/data-model.md#data-rules", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]}
  - {id: C12, text: "Today for the window comes from the `Browser clock` in the hospital zone, per the answer.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: C13, text: "Hospital-local days use the hospital time zone `HOSPITAL_TZ`, default Asia/Kolkata.", cites: ["context/architecture.md#time-and-slots"]}
  - {id: C14, text: "The style change is plain CSS: `.badge-new` sets colours and a margin only.", cites: ["sample-system:web/src/styles.css#L526"]}
  - {id: C15, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C16, text: "A new test checks the list request is made once and unchanged with `toHaveBeenCalledTimes(1)`.", cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L206"]}
  - {id: C17, text: "`isNewPatient` parses the row value with `new Date(registeredAt)` and has no guard for an unparseable value.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L34"]}
  - {id: C18, text: "The API fills each row's registration time with `registeredAt: r.created_at.toISOString()`.", cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]}
  - {id: C19, text: "The patient table's `created_at` column is `timestamptz NOT NULL` with a default of now().", cites: ["sample-system:db/migrations/20261016T090200__create_patients.sql#L18"]}
trace: [REQ-10, REQ-11]
known: [REQ-10, REQ-11, S-1, S-2, S-3, S-4, S-5, S-6, S-7, S-8, AS-1]
assumed: []
unknown: []
questions: []
scans:
  - {kind: sast, report_sha256: 82eafa06bf5be794c5fe2e3177c89173acbf6a86f13e8914e0042a5137279d5f}
  - {kind: secrets, report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131}
findings:
  - {id: SF-1, severity: minor, text: "`isNewPatient` does not guard an unparseable `new Date(registeredAt)`: the zone fallback calls todayIn again with the same invalid Date, so one bad row would throw during render and blank the whole patient list; return false when the parsed time is NaN.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L34"]}
resolves:
  - {id: F-1, how: "AS-1 moved to Known, citing the repository mapping and the created_at column definition."}
---
# Secure code review: HMS-50

## Summary
Overall risk is low. The change is display-only. It adds a "New" tag to the patient list using the
`registeredAt` value each list row already carries (C3). It adds no route, request, database change,
dependency or logging (C1, C8, C9, C10, C16). The tag text is fixed and rendered as React text, so
there is no output-encoding risk (C2). The only finding is SF-1, a minor robustness gap: an unparseable
registration time would throw during render instead of just hiding the tag (C17, C7). The value comes
from a non-null database timestamp (AS-1, C18, C19), so this does not happen in practice. The SAST and secrets scans
are attached unchanged by their report hashes. This review does not restate their results.

## Findings
- SF-1 (minor): `isNewPatient` parses `new Date(registeredAt)` with no validity check. If the value is invalid, `hospitalDay`'s catch calls `todayIn` again with the same invalid Date, which throws again (C6, C7), and the page fails to render. Fix direction: return false (no tag) when the parsed time is NaN, before calling `hospitalDay`. Cite: sample-system:web/src/pages/PatientsPage.tsx#L34.

## Known
- REQ-10: the diff touches only the three web files the plan names, and none of them is a manifest, migration or API file (C1).
- REQ-11: no API, database or extra request. The tag reads the existing `registeredAt` (C3), all requests go through the one API client (C15), and a test checks the list request is made once and unchanged (C16).
- S-1 (input validation): the only inputs are the row's `registeredAt`, the settings zone and the browser clock (C3). An invalid zone falls back to the default (C6). An invalid instant is not guarded, see SF-1 (C17).
- S-2 (authorisation): no route is added or changed, so the `requirePermission` model is untouched (C8).
- S-3 (output encoding): the tag shows fixed text through React, with no raw HTML (C2). The CSS adds colours and a margin only (C14).
- S-4 (error leakage): no new error path or message reaches the user or the API. The only failure mode is the render throw in SF-1, which shows no data.
- S-5 (logging and personal data): no logging is added, so the logging rule is kept (C9). The list query still selects no medical history columns (C4, C5), and the tag adds no new patient field to the screen.
- S-6 (dependencies): no package manifest changed, and react stays at the locked version (C10).
- S-7 (secrets and test data): the new tests reuse the existing fixture, whose phone is in the unassigned seed range, so it is not personal data. No credential appears in the diff (C11).
- S-8 (client clock): "today" comes from the browser clock in the hospital zone, as the answer chose (C12, C13). A wrong or changed client clock only moves a cosmetic tag. No access or data decision depends on it.
- AS-1 (source of `registeredAt`): the API sets `registeredAt` to `created_at.toISOString()` (C18), and `created_at` is a `timestamptz NOT NULL` column (C19). The value is therefore always a valid ISO instant, which is why SF-1 is minor. Resolves F-1: AS-1 moved to Known, citing the repository mapping and the created_at column definition.

## Assumed
None

## Unknown
None

## Open questions
None
