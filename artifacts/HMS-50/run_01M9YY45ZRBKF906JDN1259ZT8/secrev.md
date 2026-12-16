---
schema: secure-review.v1
run_id: run_01M9YY45ZRBKF906JDN1259ZT8
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/impl.md
    sha256: b0f09bc4282aa281dfebd0373665e6ce15afb91c38d2b0f9f7c21afd35d1c8bb
  - path: context/conventions.md
    sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8
  - path: context/architecture.md
    sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
  - id: C1
    text: "The patient name is rendered as React text inside the Link (`{p.fullName}`), so it is escaped; the change adds no raw HTML."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L103"]
  - id: C2
    text: "The tag's screen-reader text is a fixed string, `New patient`, with no user data in it."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L107"]
  - id: C3
    text: "An unparsable registeredAt is rejected before formatting (`Number.isNaN`), so bad data cannot throw during render."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L34"]
  - id: C4
    text: "An invalid settings zone falls back to `Asia/Kolkata` instead of throwing."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L27"]
  - id: C5
    text: "The web app talks to the API only through `web/src/api/client.ts`; the change adds no request."
    cites: ["context/architecture.md#components"]
  - id: C6
    text: "Logs carry method, route and error message only, never request bodies or contact details (`never request bodies`); the change adds no logging."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C7
    text: "The change touches only the page, the test file and `web/src/styles.css`; no dependency or lock file changes."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/impl.md#changes"]
  - id: C8
    text: "The only endpoint involved, GET /api/patients, stays `existing`; no route or permission is added."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md#item:EP-1"]
  - id: C9
    text: "The verifier's `sast` step passed for the implement step's head."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/impl.checks.json#L121-L124"]
  - id: C10
    text: "The verifier's `secrets` step passed for the implement step's head."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/impl.checks.json#L128-L131"]
trace: [REQ-1, REQ-2, REQ-8, REQ-11]
known: [REQ-1, REQ-2, REQ-8, REQ-11]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: 82eafa06bf5be794c5fe2e3177c89173acbf6a86f13e8914e0042a5137279d5f
  - kind: secrets
    report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings: []
---
# Secure code review: HMS-50

## Summary
Overall risk is low. HMS-50 is a client-side display change on the patient list: a fixed-text New tag after the name link, decided from the registeredAt value the list already receives. Neither the SAST scan nor the secrets scan reported anything (C9, C10). Reading the diff:
- **Output encoding:** the name stays React-escaped text and the tag text is fixed (C1, C2).
- **Input handling:** an unparsable date or an invalid zone is handled without throwing (C3, C4).
- **Attack surface:** no route, request, permission or log line is added (C5, C6, C8).
- **Dependencies:** no dependency or lock file changes (C7).

There are no findings.

## Findings
None. Scans attached: sast (82eafa06…) and secrets (44db21a7…), both passing in the verifier.

## Known
- REQ-1: the tag is fixed markup after the escaped name and adds no injection path (C1, C2).
- REQ-2: the patient link and its target are unchanged (C1).
- REQ-8: the accessible text is a constant string (C2).
- REQ-11: no API, route or permission change; the only endpoint stays existing (C8).

## Assumed
None.

## Unknown
None.

## Open questions
None.
