---
schema: change.v1
run_id: run_01M9802KZ8Y67FVNRP1WH39GS4
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
- path: artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/plan.md
  sha256: 05f5de4562ece71e3228e0dbbbb1b95feccf1904173d22e2e3022bc4cee62d5a
- path: context/conventions.md
  sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
- path: context/generated/module-map.json
  sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
- repo: sample-system
  base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
  head_sha: 7a9c313c318ff4771221ac6d79922c2e69bcc7d1
  diff_sha256: 48b3eb70b421768365c86b2b32a2cb9159b4a15416f4dbc1413a06d89e613526
  files: [web/src/pages/PatientsPage.tsx]
claims:
- id: C1
  text: "The patient list page is the `PatientsPage` component, the only product file this change edits."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
- id: C2
  text: "The change implements plan component CO-1, the `PatientsPage Clear search control`."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/plan.md#item:CO-1"]
- id: C3
  text: "The page's filter helper drops `page` from the URL whenever another key changes, so clearing q also returns to the first page."
  cites: ["sample-system:web/src/pages/PatientsPage.tsx#L30"]
- id: C4
  text: "Without a page parameter the page falls back to its default `'1'`, so the next list request asks for the first page."
  cites: ["sample-system:web/src/pages/PatientsPage.tsx#L24"]
- id: C5
  text: "Lists answer with a `total`, so the count after clearing is the unfiltered response total."
  cites: ["context/conventions.md#lists"]
- id: C6
  text: "Neighbouring pages render link-styled actions as `className=\"link\"` buttons of type button, which the new control reuses."
  cites: ["sample-system:web/src/pages/AppointmentsPage.tsx#L39"]
- id: C7
  text: "Plan requirement REQ-7 says the `Status filter is kept`, so clearing touches only q and page."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/plan.md#item:REQ-7"]
- id: C8
  text: "The existing page tests in `web/src/__tests__/PatientsPage.test.tsx` were not changed."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
assumed: []
unknown: []
questions: []
summary: "Adds a Clear search button styled as a link inside the PatientsPage count line; it removes q and page from the URL, keeps status, empties the uncontrolled search input through a ref and focuses it. Web only, one file."
---
# Change: HMS-43

## Summary
Implements plan component CO-1 (PatientsPage Clear search control, C2) in `PatientsPage` (C1). A ref is attached to the uncontrolled search input. When the URL `q` is non-empty (spaces included, since any non-empty value is kept in the URL), a `button type="button" className="link"` with the text "Clear search" is rendered inside the count line (C6). The count line only exists once the list has data, so the control is hidden while the list first loads and on a failed request (REQ-8). Selecting it calls the existing filter helper with an empty `q`, which deletes `q` and `page` and keeps `status` (C3, C7). The list therefore re-fetches page 1 (C4) and the count shows the new total (C5). The handler then sets the input value to empty and moves focus to it (REQ-3, REQ-6). Nothing else on the page changes, and there is no API or database change (CO-2 and EP-1 are unchanged, REQ-11).

Tests: the plan names no regression tests, so none were added. The unit-test step covers AC-1 to AC-19. The existing tests were not changed (C8). Their count assertions still match because the button is a separate element and the count text stays the same.

Trade-off (default, not a question): putting the button inside the `aria-live` count paragraph follows the plan's "next to the patient count" placement. The cost is that screen readers also hear "Clear search" when the count updates.

## Changes
- `web/src/pages/PatientsPage.tsx` (CO-1): imports `useRef`; adds `searchRef` and `clearSearch`; attaches the ref to the search input; renders the Clear search button in the count line when `q` is non-empty.

## Known
- REQ-1: the button shows whenever URL `q` is non-empty, including spaces only.
- REQ-2: there is no button when `q` is absent, including after the text is deleted by hand.
- REQ-3: `clearSearch` empties the input through the ref and removes `q` from the URL.
- REQ-4: removing `q` also removes `page` (C3), and the default page is 1 (C4).
- REQ-5: the count re-renders from the new response `total` (C5).
- REQ-6: `clearSearch` focuses the search input.
- REQ-7: `status` is left in the URL (C7).
- REQ-8: the button sits inside the count line, which renders only when `list.data` exists.
- REQ-9: a `button` of type button, class `link`, with the text Clear search (C6).
- REQ-10: the columns, rows, count wording, empty message and pagination are unchanged.
- REQ-11: one web file changed; no API or database file changed.

## Assumed
None.

## Unknown
None. Local typecheck and lint passed.

## Open questions
None.
