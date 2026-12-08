---
schema: change.v1
run_id: run_01M99X4Z18XJEWJ4S76NF45MDA
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/plan.md, sha256: 5b62605a521e4e65baf597ee64d99d543dac1d3d12a02eb623843800461f0609}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The patient list page is the `PatientsPage` component.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C2, text: "The only changed file is `web/src/pages/PatientsPage.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C3, text: "CO-1 clears only q through the page's `existing parameter helper`, which also drops page.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/plan.md#item:CO-1"]}
  - {id: C4, text: "The control shows while the box holds any text, `spaces included`.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/plan.md#item:REQ-1", "runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-02"]}
  - {id: C5, text: "Clearing shows the `full patient list` from the first page and keeps a set Status filter.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/plan.md#item:REQ-4", "runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-01"]}
  - {id: C6, text: "After clearing, `keyboard focus` moves to the search box.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/plan.md#item:REQ-6"]}
  - {id: C7, text: "The count comes from the list response's `total`, so no API change is needed.", cites: ["context/conventions.md#lists"]}
  - {id: C8, text: "Inline actions in the web app are buttons with `className=\"link\"`.", cites: ["sample-system:web/src/pages/AppointmentsPage.tsx#L39"]}
  - {id: C9, text: "Existing page tests live in `web/src/__tests__/PatientsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
questions: []
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 7a9c313c318ff4771221ac6d79922c2e69bcc7d1
    diff_sha256: 48b3eb70b421768365c86b2b32a2cb9159b4a15416f4dbc1413a06d89e613526
    files: [web/src/pages/PatientsPage.tsx]
summary: "PatientsPage shows a Clear search link-styled button next to the patient count while q holds any text; selecting it clears q and page through the existing helper (Status kept), empties the uncontrolled input through a ref and focuses it. One web file; no API or database change."
---
# Change: HMS-43

## Summary
CO-1 (PatientsPage Clear search control) is built in `PatientsPage` (C1), in one file (C2). The run branch holds the change at head 7a9c313; I checked it against CO-1 line by line, and the local type-check and lint pass.
- Next to the patient count, a "Clear search" button shows whenever the q parameter is non-empty. Text made only of spaces counts (C4, A-02). It is hidden when q is empty (REQ-2).
- Selecting it calls the page's existing parameter helper with an empty q (C3). That deletes q and page and keeps status, so the list reloads from page 1 within the chosen Status (C5, A-01).
- The search input is uncontrolled, so the handler also empties it through a ref (REQ-3) and focuses it (C6, REQ-6).
- The count, columns, empty message and pagination are unchanged. The count still comes from the response `total` (C7).
- CO-2 (API) and CO-3 (database) are untouched (REQ-8, REQ-9).

Trade-off: the control is a `<button type="button" className="link">`, the pattern the app already uses for inline actions (C8). It looks like a link and works with Enter.

## Changes
- web/src/pages/PatientsPage.tsx (CO-1): added a `useRef` for the search input, a `clearSearch` handler (set q to empty, empty the input, focus it), `ref` on the input, and the conditional "Clear search" button inside the count paragraph.
- Tests: none added. The plan names no regression test, and broad tests belong to the unit-test step. Existing tests are in `web/src/__tests__/PatientsPage.test.tsx` (C9).

## Known
- REQ-1: the button renders when `filters.q` is truthy, so text made only of spaces shows it (C4, A-02).
- REQ-2: the button does not render when q is empty.
- REQ-3: `clearSearch` sets the input value to empty and drops q from the address.
- REQ-4: the helper deletes page and keeps status (C3, C5, A-01).
- REQ-5: the count re-renders from the new response's total (C7).
- REQ-6: `clearSearch` focuses the search input (C6).
- REQ-7: columns, count wording, empty message and pagination are untouched.
- REQ-8: no file under api/ changed (C2).
- REQ-9: no file under db/ changed and no migration was added (C2).

## Assumed
None.

## Unknown
None.

## Open questions
No open questions.
