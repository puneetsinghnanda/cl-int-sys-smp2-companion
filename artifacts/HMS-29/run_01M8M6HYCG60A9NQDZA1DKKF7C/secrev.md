---
schema: secure-review.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md
    sha256: db96251149f08f26eb46e84db811c01ed097f1b02174dd971b116cb13c4042ad
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The only changed product file is the Settings page, which adds `DOCTOR_FILTER`, a label helper and a link."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/impl.md#claim:C1"]
  - id: C2
    text: "The link's accessible name is passed as a JSX `aria-label` attribute, which React escapes, so an entry name cannot inject markup."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L72"]
  - id: C3
    text: "The link target is an in-app route built from the constant path `/doctors` and the entry id, so it cannot point off-site."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L72"]
  - id: C4
    text: "The query string is built with `URLSearchParams`, which encodes each value."
    cites: ["sample-system:web/src/api/client.ts#L40-L45"]
  - id: C5
    text: "The doctor list query binds the department filter as a parameter: `department_id` is compared to a placeholder, not a string-built value."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L88"]
  - id: C6
    text: "The specialization filter is bound the same way, through `specialization_id` and a placeholder."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L89"]
  - id: C7
    text: "Every API route declares its permission through `requirePermission`; the change adds no route, so no new authorisation point exists."
    cites: ["context/architecture.md#identity"]
  - id: C8
    text: "The web app talks to the API only through `web/src/api/client.ts`; the change uses only the existing client."
    cites: ["context/architecture.md#components"]
  - id: C9
    text: "Logs carry method, route and error message only, never `request bodies`; the change adds no logging."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C10
    text: "Two SAST hits (mutable action tags) are on `actions/checkout@v4` and the next step in .github/workflows/ci.yml, a file the change does not touch."
    cites: ["sample-system:.github/workflows/ci.yml#L27-L28"]
  - id: C11
    text: "A SAST hit (non-literal regexp) is on the `new RegExp` in api/src/lib/codes.ts, a file the change does not touch."
    cites: ["sample-system:api/src/lib/codes.ts#L13"]
  - id: C12
    text: "A SAST hit (format string) is on the `console.error` in api/src/middleware/errorHandler.ts, a file the change does not touch."
    cites: ["sample-system:api/src/middleware/errorHandler.ts#L20"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [CO-1, CO-2, CO-3]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: 90b2c7ddf0c8e93eeac43b47e9d94340120a395b0a055da842edf779d4b42292
  - kind: secrets
    report_sha256: 5a1cea4400bf5f18180b6d2eff35db1be83f6e03aa19603fd628c0484b8d90a3
findings: []
---
# Secure code review: HMS-29

## Summary
Overall risk: low. The change adds a client-side link on the Settings page and touches only web/src/pages/SettingsPage.tsx (C1). It adds no API route, no permission, no data access, no logging and no dependency (C7, C8, C9).
- Untrusted text: the entry name reaches the page only as a React-escaped `aria-label` (C2).
- Link target: an in-app route built from a constant path and an encoded id (C3, C4), so the link cannot point to another site.
- Filters: the doctor list binds both filters as SQL parameters (C5, C6).

The secrets scan reports no results. The SAST scan reports 4 hits, all in files this change does not touch (C10, C11, C12), so they are not findings of this review. The most important point is therefore that no new weakness was found.

## Findings
None. SAST hits in files the change does not touch are noted under Known and are left to their owners:
- 2 in `.github/workflows/ci.yml` (C10);
- 1 in `api/src/lib/codes.ts` (C11);
- 1 in `api/src/middleware/errorHandler.ts` (C12).

## Known
- CO-1: the RefList Doctors cell. Its link target is an in-app route with an encoded id (C3, C4), and the filter it drives is parameterised (C5, C6).
- CO-2: doctorsLinkLabel. Its output is used only as an escaped attribute (C2).
- CO-3: DOCTOR_FILTER. It is a constant map of two parameter names, with no input from the user (C1).

## Assumed
None.

## Unknown
None.

## Open questions
None.
