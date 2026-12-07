---
schema: ut-result.v1
run_id: run_01M97MH8MGT41M733JF9DQ3M85
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/impl.md, sha256: 1c058c80dbf6dfc396ea685b25a5a837c032703f92e4f6576acd46a1d031d0f4}
  - {path: artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/plan.md, sha256: ab23be1fef7fdec8ba19c8dd9fe372b41a9469bc3fe9bc2ce0cf8c186894c936}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - {repo: sample-system, base_sha: d51b1464f23f57f3d612c35ae5816b8af7d27084, head_sha: 4f15533c2cc869117ed8b6171164af31ac7cd4ff, diff_sha256: 2fbdf75709310dd765580bbe30b0c3b6f65202c35b7867d37fa5b765213892a5, files: [web/src/__tests__/DoctorsPage.test.tsx]}
claims:
  - {id: C1, text: "Web tests use `Vitest` with jsdom and Testing Library", cites: ["context/test-strategy.md#layers"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions: []
---
# Unit tests: HMS-43
## Summary
Five tests were added for the doctor list count. The existing column test also covers part of AC-6. tsl records the test results in checks.json when it runs the verifier (H3).

## Tests
`web/src/__tests__/DoctorsPage.test.tsx`:
- Page 2 shows the total of all pages above the table, with pagination present (REQ-1, REQ-5, AC-1, AC-6).
- One match reads "1 doctor" (REQ-2, AC-2).
- No match reads "0 doctors" and keeps the empty message (REQ-2, AC-3).
- A changed status filter shows the new total (REQ-3, AC-4).
- The count is a muted paragraph with a polite live region (REQ-4, AC-5).
- Existing test: the table columns are as before (REQ-5, AC-6).

## Known
- REQ-1: tested on page 2.
- REQ-2: tested for one and zero matches.
- REQ-3: tested with a filter change.
- REQ-4: tested on the element's tag and attributes.
- REQ-5: columns and pagination presence are tested.

## Assumed
None

## Unknown
- U-1: AC-7 (REQ-6, no API or database change) cannot be unit-tested; it is checked from the diff, whose product change is one web page file.

## Open questions
None
