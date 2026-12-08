---
schema: secure-review.v1
run_id: run_01M99X4Z18XJEWJ4S76NF45MDA
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - {path: artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md, sha256: 1f24c40df8165ebd884c75a63705d2cdb27f733a05bdf48d31521ed62e3e73fc}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The only changed file is `web/src/pages/PatientsPage.tsx`.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/impl.md#claim:C2"]}
  - {id: C2, text: "The new `clearSearch` handler only empties q through the existing helper, empties the input and focuses it.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L36-L42"]}
  - {id: C3, text: "The new control is a static-text `type=\"button\"` element rendered through JSX, with no raw HTML.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L69"]}
  - {id: C4, text: "The client builds the list query string with `URLSearchParams`, so q is encoded before it is sent.", cites: ["sample-system:web/src/api/client.ts#L41"]}
  - {id: C5, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C6, text: "The list route stays in `api/src/routes/patients.ts`; the change adds no route.", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: C7, text: "Every API request passes through `identify` and routes call requirePermission; the change does not touch either.", cites: ["context/architecture.md#identity"]}
  - {id: C8, text: "Logs may carry `method, route and error message only`; the change adds no logging.", cites: ["context/conventions.md#logging-and-data"]}
  - {id: C9, text: "List errors still render through the existing `ErrorBanner`, unchanged by this change.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L59"]}
trace: [REQ-1, REQ-3, REQ-8, REQ-9]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-7, REQ-8, REQ-9]
assumed: [S-8]
unknown: []
questions: []
scans:
  - {kind: sast, report_sha256: 7f71ce1f118e13a0b09697b08f6098499b618621c310d81c72cbd66394fc9132}
  - {kind: secrets, report_sha256: 061f356508b0bdcc7a359363b0b4f91b479e67d65be794451aea4b55d8ed62fa}
findings: []
---
# Secure code review: HMS-43

## Summary
Overall risk: low. No security findings. The change touches only `web/src/pages/PatientsPage.tsx` (C1). It adds a client-side "Clear search" button and a `clearSearch` handler that removes q from the address, empties the input and focuses it (C2, C3). It adds no route, no API or database code, no logging and no dependency. The secrets scan reports no results. The SAST scan's hits are all in files outside this change, so none of them applies to the diff.

## Findings
None. The review found no weakness in the changed lines, and no scan hit falls in the changed file.

## Known
- S-1 (input validation): the change adds no new input. q still goes to the list endpoint through the client, which encodes it with `URLSearchParams` (C4, C5).
- S-2 (authorisation): no new route. The list route is unchanged (C6), and identity and permission checks are not touched (C7).
- S-3 (output encoding): the new button has static text rendered through JSX, with no raw HTML. The q value is only placed back into the input's default value, as before (C3).
- S-4 (error leakage): no new error path. List errors still render through the existing banner (C9).
- S-5 (logging of personal data): the change adds no logging, so the logging rule is unaffected (C8).
- S-6 (dependency changes): none. The only changed file is the page component, with no manifest or lockfile change (C1).
- S-7 (scans): both scans are attached unchanged. The secrets report has no results. The SAST report's hits are in files this change does not touch (C1).
- REQ-8: no API file changed (C1, C6).
- REQ-9: no database file or migration changed (C1).

## Assumed
- S-8: the product checkout's `web/src/pages/PatientsPage.tsx`, as read for this review, matches head 7a9c313c318ff4771221ac6d79922c2e69bcc7d1. Basis: the implement artifact names this file as the only change (C1), and the file content matches its summary of the change (C2, C3). This step's tools cannot run git to compare SHAs.

## Unknown
None.

## Open questions
No open questions.
