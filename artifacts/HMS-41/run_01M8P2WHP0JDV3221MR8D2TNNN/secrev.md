---
schema: secure-review.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/impl.md
  sha256: e10a5a7133d9b70d425608535143962e01b7dce434b0c13f73c04c5a5837a9d6
- path: context/conventions.md
  sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
- path: context/architecture.md
  sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
- id: C1
  text: "The change touches only the web page `PatientDetailPage`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/impl.md#claim:C1"]
- id: C2
  text: "The new row renders `dateTime(p.registeredAt, timeZone)` as a JSX text child, so React escapes it."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L54"]
- id: C3
  text: "The time zone is read from the hospital settings via `useSettings`."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L20"]
- id: C4
  text: "The web app talks to the API only through `web/src/api/client.ts`; the change adds no request."
  cites: ["context/architecture.md#components"]
- id: C5
  text: "Logs never carry request bodies, `contact details` or medical history; the change adds no logging."
  cites: ["context/conventions.md#logging-and-data"]
- id: C6
  text: "In the MVP every request is the actor `staff`; the change adds no route and no permission."
  cites: ["context/architecture.md#identity"]
trace: [REQ-1, REQ-3, REQ-5, REQ-8, REQ-12, REQ-13]
known: [REQ-1, REQ-3, REQ-5, REQ-8, REQ-12, REQ-13]
assumed: []
unknown: []
questions: []
scans:
- kind: sast
  report_sha256: 6c2fb09e87b4b30480c58fca70729c18b149e4b220a17e3b8414a97965c58f42
- kind: secrets
  report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings: []
---
# Secure code review: HMS-41

## Summary
Risk is low. The change adds one display row to the patient page: two imports, one `useSettings()`
call and a `<dt>`/`<dd>` pair that shows `dateTime(p.registeredAt, timeZone)`. The value is the
record's creation time, already sent to this page by the existing patient API; it is not personal
data beyond what the page already shows, and it is not added to any list, log or other page. It is
rendered as a JSX text child, so React escapes it (no `dangerouslySetInnerHTML`, no URL or attribute
built from it). No new route, request, permission check, dependency, configuration or logging is
added. The SAST and secrets scans from the verifier are attached by hash; this review found nothing
to add to them.

## Findings
None.

## Known
- REQ-1, REQ-3: the new row shows only `registeredAt`, escaped as text (C2).
- REQ-5: the zone comes from the existing settings hook; no new input path (C3).
- REQ-8: no request, route or permission is added (C4, C6).
- REQ-12, REQ-13: no medical history or contact details are added anywhere, and nothing is logged (C5).

## Assumed
None.

## Unknown
None.

## Open questions
None.
