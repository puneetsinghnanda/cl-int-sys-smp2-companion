---
schema: secure-review.v1
run_id: run_01M97YNGKR3ZGAV5SWBHY3KM2S
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/impl.md
    sha256: c351f499c9dc4f2f44cb4b1e40d1508a6114863eb4da49a1d2e5ad71d9c05e2f
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The change touches one production file, `web/src/pages/DoctorsPage.tsx`."
    cites: ["artifacts/HMS-45/run_01M97YNGKR3ZGAV5SWBHY3KM2S/impl.md#claim:C1"]
  - id: C2
    text: "The new count renders the numeric `list.data.total` as JSX text, which React escapes; no raw HTML is inserted."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L68"]
  - id: C3
    text: "The web app reaches the API only through `web/src/api/client.ts`; the change adds no new request."
    cites: ["context/architecture.md#components"]
  - id: C4
    text: "Every API request still passes through `identify`; no route is added, so authorisation is unchanged."
    cites: ["context/architecture.md#identity"]
  - id: C5
    text: "Logs carry method, route and error message only, `never request bodies`; the change adds no logging."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C6
    text: "The count paragraph is a polite live region, `aria-live=\"polite\"`, announcing only a number."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L67"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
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
# Secure code review: HMS-45

## Summary
Risk is low. The change adds one paragraph to the doctor list page (C1). It shows the numeric total that the existing `GET /api/doctors` response already returns, written as JSX text that React escapes (C2). It adds no request, route, input handling, logging or dependency (C3, C4, C5). The live region announces only the count, never names or contact details (C6). The SAST and secrets reports from the verifier are attached by hash. No finding was raised from reading the diff.

## Findings
None.

## Known
- REQ-1 to REQ-8: the count paragraph reads only `total` from an existing response and renders it as escaped text (C2, C6); no input reaches the DOM unescaped.
- REQ-9: no API file changed, so no new route needs authorisation (C1, C4).
- REQ-10: no database file changed, so no query or migration was added (C1).

## Assumed
None.

## Unknown
None. The run's open question Q-01 (runs/run_01M97YNGKR3ZGAV5SWBHY3KM2S/open-questions.md#q-01) is about test evidence and does not affect this review.

## Open questions
None.
