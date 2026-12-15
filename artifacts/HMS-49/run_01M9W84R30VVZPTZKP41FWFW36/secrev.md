---
schema: secure-review.v1
run_id: run_01M9W84R30VVZPTZKP41FWFW36
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - {path: artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/impl.md, sha256: da21d7c13ef0d4903c422f6ed747b5d5bafb7d8dead5af4d55be8aa8094fb992}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "Every changed file is in the `web` module; no API, database or auth file changed.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/impl.md#claim:C15"]}
  - {id: C2, text: "Authorisation stays on the API side, where routes call `requirePermission`; the change adds no route.", cites: ["context/architecture.md#identity"]}
  - {id: C3, text: "The web app reaches the API only through `web/src/api/client.ts`, which this change does not touch.", cites: ["context/architecture.md#components"]}
  - {id: C4, text: "API field errors arrive as `fields` in the error JSON; the new summary shows those same messages, already shown under each field.", cites: ["context/conventions.md#errors"]}
  - {id: C5, text: "Logs carry method, route and error message only, never `request bodies`; the change adds no logging.", cites: ["context/conventions.md#logging-and-data"]}
trace: [REQ-9, REQ-21, REQ-22]
known: [REQ-9, REQ-21, REQ-22]
assumed: []
unknown: []
questions: []
scans:
  - {kind: sast, report_sha256: 2d528a5c58b433129bba9f3f2eb6c1b763a01f803d0dcc2f27785d63508692dd}
  - {kind: secrets, report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131}
findings:
  - {id: SF-1, severity: minor, text: "ErrorSummary uses the `in` operator on the labels object, so an API field key that matches an inherited Object property name (for example 'constructor') is silently dropped from the summary; use an own-property check such as Object.hasOwn.", cites: ["sample-system:web/src/components/ErrorSummary.tsx#L24"]}
---
# Secure code review: HMS-49

## Summary
The risk is low. The change is presentational and stays inside the web app: no new route, endpoint, query, dependency, logging or storage (C1, C2, C3). The secrets scan reports no results. The SAST scan reports five hits, all in files outside this diff:
- two mutable action tags in `.github/workflows/ci.yml`
- a non-literal RegExp in `api/src/lib/codes.ts`
- a format string in `api/src/middleware/errorHandler.ts`
- a non-literal RegExp in the existing helper of `web/src/__tests__/styles.test.ts`

All five were there before this change, so none is a finding here.

My own reading of the diff found no injection paths:
- API and client messages render as React text, never as HTML.
- Summary links are in-page fragments (`#field-<key>`) built from field keys, focused with getElementById.
- No `dangerouslySetInnerHTML`, `eval`, storage or console output was added.

The new error summary shows only messages that the form already showed under each field (C4), and nothing is logged (C5). The one finding, SF-1, is minor: an API field key that matches an inherited property name is dropped from the summary.

## Findings
- SF-1 (minor): `ErrorSummary` filters API field keys with the `in` operator, which also matches inherited Object property names, so such a key would be dropped from the summary. Use an own-property check. — sample-system:web/src/components/ErrorSummary.tsx#L24

## Known
- REQ-9: the error summary renders messages as escaped React text and links only to in-page ids; error content is unchanged from what the fields already showed (C4).
- REQ-21: no route, API, data or auth code changed (C1, C2); the API client is untouched (C3).
- REQ-22: no package manifest or lock file changed, so the dependency graph is unchanged (C1).

## Assumed
None.

## Unknown
None. Pre-existing SAST hits outside this diff (ci.yml mutable action tags, codes.ts and styles.test.ts non-literal RegExp, errorHandler.ts format string) are left for the tech lead's backlog; they are not changed by HMS-49.

## Open questions
None new. The plan's non-blocking question about the availability editor's place (runs/run_01M9W84R30VVZPTZKP41FWFW36/open-questions.md#q-01) is not a security matter and is still open for the tech lead.
