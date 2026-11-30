---
schema: secure-review.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/impl.md
    sha256: ebbf9ff12ccf1c2385c25a747eedfbd4cd52223b32d7c2da1c80614dfe28d763
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The change touches only the Settings list component `RefList`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/impl.md#claim:C1"]
  - id: C2
    text: "The link target is built with the existing `query` helper."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L66"]
  - id: C3
    text: "The `query` helper encodes values with `URLSearchParams`."
    cites: ["sample-system:web/src/api/client.ts#L41"]
  - id: C4
    text: "The filter parameter name is a fixed literal chosen from the list kind: `departmentId`."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L30"]
  - id: C5
    text: "The entry name reaches the page only as a React attribute value in `aria-label`."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L67"]
  - id: C6
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
  - id: C7
    text: "In the MVP every request is the actor `staff` and every permission is granted."
    cites: ["context/architecture.md#identity"]
  - id: C8
    text: "Logs carry method, route and error message only, never `request bodies`."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C10
    text: "The secrets scan reports no results: `\"results\": []`."
    cites: ["runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/verifier/impl/a1/secrets.sarif#L1185"]
trace: [REQ-1, REQ-2, REQ-3, REQ-5, REQ-6, REQ-7, REQ-8, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-5, REQ-6, REQ-7, REQ-8, REQ-11]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: fd411a6a9c197338bb401524e3e4f196f6d270cfcdfec7acc5bce25eb2405a2f
  - kind: secrets
    report_sha256: 5a1cea4400bf5f18180b6d2eff35db1be83f6e03aa19603fd628c0484b8d90a3
findings: []
---
# Secure code review: HMS-29

## Summary
Overall risk is low. There are no findings. The change is a web-only edit to the Settings list
component `RefList` (C1). Its Doctors cell becomes an in-app link to the doctor list. It adds no
route, endpoint, query, dependency or log line.

- **Link target:** built with the existing `query` helper (C2), which encodes values with
  `URLSearchParams` (C3). The parameter name is a fixed literal, `departmentId` or
  `specializationId` (C4). The value is the entry's numeric id from the API, and the path is the
  fixed internal route `/doctors`. So no user-typed text can change the destination, and there is
  no open redirect.
- **Output encoding:** the entry name reaches the page only inside the React-escaped `aria-label`
  attribute (C5). There is no raw HTML insertion.
- **Authorisation and data:** the doctor list is reached through the same API client as before
  (C6). Identity and permissions are unchanged (C7). The link sends no personal data, and nothing
  new is logged (C8).
- **Scans:** both are attached by hash. The SAST report lists four results, all in files this
  change does not touch (the CI workflow, a code helper and the error handler of the API), so none
  applies to the diff. The secrets scan reports no results (C10).

## Findings
None.

## Known
- REQ-1, REQ-2, REQ-3: the link target is a fixed internal path with an encoded numeric id and no status parameter (C2, C3, C4).
- REQ-5: a count of 0 renders plain text; no new surface.
- REQ-6: no status condition is added; nothing sensitive depends on it.
- REQ-7, REQ-8: the accessible name is rendered as an escaped attribute (C5).
- REQ-11: navigation stays in the same tab; there is no `target` attribute, so no new-window opener risk.

## Assumed
None.

## Unknown
None.

## Open questions
None.
