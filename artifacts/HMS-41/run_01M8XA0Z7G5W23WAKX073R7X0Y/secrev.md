---
schema: secure-review.v1
run_id: run_01M8XA0Z7G5W23WAKX073R7X0Y
step: secrev
attempt: 2
skill: secure-code-review@1.4.0
inputs:
  - {path: artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.md, sha256: 01dfca3e144ca41a6152b86b91f7d0c50cda4884dfa17c732f8e02be31963c54}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
resolves:
  - {id: F-1, how: "The missing scans are recorded as non-blocking unknown U-1 with question Q-01 asking the tech lead to run SAST and secrets scans before merge."}
claims:
  - {id: C1, text: "The only product code change is a count paragraph in `DoctorsPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The new paragraph renders the count from `list.data.total` as JSX text, so React escapes it and no raw HTML is injected.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L67"]}
  - {id: C3, text: "The list page `total` is typed as a number in the web API types.", cites: ["sample-system:web/src/api/types.ts#L9"]}
  - {id: C4, text: "The count sits inside the loaded-data block `list.data &&`, so it is not shown on a failed request.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L63"]}
  - {id: C5, text: "A failed request shows only the existing `ErrorBanner`; the change adds no new error output.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]}
  - {id: C6, text: "The list data still comes from the existing client call `doctorsWithToday`; no new request or route is added.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C7, text: "API routes call `requirePermission`; this change adds no API route, so authorisation is unchanged.", cites: ["context/architecture.md#identity"]}
  - {id: C8, text: "Logs must never carry `contact details` or medical history; the change adds no logging.", cites: ["context/conventions.md#logging-and-data"]}
  - {id: C9, text: "The regression tests use synthetic fixtures such as `Test Doctor 001`, not real personal data.", cites: ["sample-system:web/src/__tests__/DoctorsPage.test.tsx#L16"]}
  - {id: C10, text: "The engineer chose an `Inline copy in DoctorsPage` over a shared component, so no new shared module or dependency was added.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-01"]}
  - {id: C11, text: "The engineer chose `No count on error` for a failed doctor list request.", cites: ["runs/run_01M8XA0Z7G5W23WAKX073R7X0Y/ide-answers.md#a-02"]}
  - {id: C12, text: "The implement step's check record lists the `sast` check as skipped with no report, so no SAST report exists to attach.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.checks.json#L121-L123"]}
  - {id: C13, text: "The implement step's check record lists the `secrets` check as skipped with no report, so no secrets report exists to attach.", cites: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.checks.json#L128-L130"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: "No SAST or secrets scan ran for HMS-41 (both checks were skipped in the implement step). Should a SAST and secrets scan be run on the change before merge, or is the code-reading review accepted for this two-file web change?"
    why: "The security sign-off rests only on reading the code; the rubric counts a missing scan as a major gap."
    evidence: ["artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.checks.json#L121-L123", "artifacts/HMS-41/run_01M8XA0Z7G5W23WAKX073R7X0Y/impl.checks.json#L128-L130"]
    options: ["Run SAST and secrets scans on the branch before merge and attach the reports", "Accept the code-reading review for this change"]
    default: "Run SAST and secrets scans on the branch before merge and attach the reports"
scans: []
findings: []
---
# Secure code review: HMS-41

## Summary
Overall risk: low. No SAST or secrets scan ran for this change (no scan reports were passed to this step), so the review rests on reading the code alone. The implement step skipped both the `sast` check (C12) and the `secrets` check (C13), so there is no report to attach and `scans` is empty. The missing scans are recorded as non-blocking unknown U-1 with question Q-01 asking the tech lead to run SAST and secrets scans before merge.

The change adds one read-only count paragraph to `DoctorsPage` (C1) and regression tests; it renders a numeric total as escaped JSX text (C2, C3), adds no route, request, logging or dependency (C6, C7, C8, C10), and keeps the existing error banner as the only output on failure (C4, C5, C11). No security finding was raised from reading the code.

## Findings
None. No blocker, major or minor weakness was found in the changed lines. This covers code reading only; scan coverage is open under U-1 and Q-01.

## Known
- S-1 (output encoding): the count is a number (C3) rendered as JSX text, which React escapes (C2).
- S-2 (input validation): no new user input is read; search and filters are unchanged and the count only reads the existing response (C6).
- S-3 (authorisation): no new API route; existing routes keep `requirePermission` (C7).
- S-4 (error leakage): on failure only the existing `ErrorBanner` shows and no count is rendered (C4, C5, C11).
- S-5 (logging of personal data): the change adds no logging, in line with the logging rule (C8); test fixtures are synthetic (C9).
- S-6 (dependency changes): no new module or package; the count is an inline copy (C10) and only two web files changed (C1).

## Assumed
None.

## Unknown
- U-1 (non-blocking): no SAST or secrets scan result exists for this change, because both checks were skipped (C12, C13). Question: should the scans be run on the branch before merge? See Q-01.

## Open questions
- Q-01 (non-blocking, ask the tech lead): No SAST or secrets scan ran for HMS-41. Should a SAST and secrets scan be run on the change before merge, or is the code-reading review accepted for this two-file web change? Default: run SAST and secrets scans on the branch before merge and attach the reports.

## Resolves
- F-1: The missing scans are recorded as non-blocking unknown U-1 with question Q-01 asking the tech lead to run SAST and secrets scans before merge.
