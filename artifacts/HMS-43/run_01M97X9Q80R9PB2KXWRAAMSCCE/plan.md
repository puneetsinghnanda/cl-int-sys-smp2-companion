---
schema: change-plan.v1
run_id: run_01M97X9Q80R9PB2KXWRAAMSCCE
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md, sha256: 380d0011107b2140da57562872ce7743402810be945c49b600d3814db3ea85bf}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The patient list is the `PatientsPage` component.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C2, text: "The search box is uncontrolled: it takes its first value from the URL through `defaultValue`, so emptying the URL alone does not empty the box.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L41"]}
  - {id: C3, text: "Changing a filter through the page's set helper drops the page parameter with `next.delete('page')`, so the list returns to its first page.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L30"]}
  - {id: C4, text: "The patient count is a paragraph marked `aria-live=\"polite\"`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C5, text: "The patient list has a `Status` filter beside the search box.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L43"]}
  - {id: C6, text: "The web app styles a button as a link with the `button.link` rule.", cites: ["sample-system:web/src/styles.css#L44"]}
  - {id: C7, text: "The patient list loads through `api.patients` whenever the URL search parameters change.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L25"]}
  - {id: C8, text: "Every list response carries a `total` of all matches.", cites: ["context/conventions.md#lists"]}
  - {id: C9, text: "The patient list shows `No patients match.` when a search finds nothing.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L89"]}
  - {id: C10, text: "The patient list page already has a test file, `web/src/__tests__/PatientsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]}
  - {id: C11, text: "The patients list endpoint is served from `api/src/routes/patients.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Clear search shows when the box has text, type: functional, status: known, statement: "When the patient search box has text in it, a `Clear search` link shows next to the patient count.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L19-L20"]}
  - {id: REQ-2, title: Clear search hidden when the box is empty, type: functional, status: known, statement: "When the search box is empty, the link is `not shown`.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L21"]}
  - {id: REQ-3, title: Clear search empties the search box, type: functional, status: known, statement: "Selecting Clear search `empties the search box`.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L22"]}
  - {id: REQ-4, title: List without the search from the first page, type: functional, status: known, statement: "Selecting Clear search shows the patient list without the search text from the `first` page, keeping any Status filter.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L22-L23", "runs/run_01M97X9Q80R9PB2KXWRAAMSCCE/ide-answers.md#a-02"]}
  - {id: REQ-5, title: Count follows the cleared search, type: functional, status: known, statement: "Selecting Clear search `updates the count`.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L23"]}
  - {id: REQ-6, title: Focus returns to the search box, type: non-functional, status: known, statement: "After the search is cleared, `keyboard focus` moves to the search box.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L24"]}
  - {id: REQ-7, title: Rest of the patient list unchanged, type: constraint, status: known, statement: "The `rest of the patient list is unchanged`.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L25"]}
  - {id: REQ-8, title: No API or database change, type: constraint, status: known, statement: "The change makes `no API or database change`.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L25"]}
unknowns: []
questions: []
glossary:
  - {term: Front-desk staff, found: true}
  - {term: patient list, found: false, definition: "The Patients page (`PatientsPage`): patients newest first, 20 per page, searched by name, code or phone and filtered by status (PRD PAT-2)."}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1], text: "Given the patient list is open with an empty search box, when the user types a search text, then a `Clear search` link shows next to the patient count.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L19-L20"]}
  - {id: AC-2, reqs: [REQ-2], text: "Given the patient list is opened with no search in the URL, when the list loads, then the Clear search link is `not shown` anywhere on the page.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L21"]}
  - {id: AC-3, reqs: [REQ-2], text: "Given the search box has text and the Clear search link shows, when the user deletes the text by hand until the box is empty, then the Clear search link is `not shown`.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L21"]}
  - {id: AC-4, reqs: [REQ-3, REQ-4], text: "Given a search text whose results are on their second page, when the user selects Clear search, then the search box is empty, the URL has neither the search nor the page parameter, and the list shows its `first` page.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L22-L23", "sample-system:web/src/pages/PatientsPage.tsx#L30"]}
  - {id: AC-5, reqs: [REQ-4], text: "Given the Status filter is Inactive and a search text is entered, when the user selects Clear search, then the Status filter still reads Inactive and the list shows every Inactive patient from the first page, not only the search matches.", cites: ["runs/run_01M97X9Q80R9PB2KXWRAAMSCCE/ide-answers.md#a-02"]}
  - {id: AC-6, reqs: [REQ-5], text: "Given a search whose count reads `1 patient` while the list without the search has a larger total, when the user selects Clear search, then the count shows the total from the new list response.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: AC-7, reqs: [REQ-6], text: "Given a search text and keyboard focus on the Clear search link, when the user presses Enter, then the search is cleared and `keyboard focus` is on the search box.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L24"]}
  - {id: AC-8, reqs: [REQ-7], text: "Given a search with matches, when the list shows its results, then the table keeps its columns (Code, Name, Age, Gender, Phone, Status, Next appointment), the pagination is unchanged, and the `aria-live=\"polite\"` count paragraph holds only the count text.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-9, reqs: [REQ-7, REQ-1], text: "Given a search text that matches no patient, when the list loads, then `No patients match.` still shows below the table and the Clear search link shows next to the count.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L89"]}
  - {id: AC-10, reqs: [REQ-8], text: "Given the change is built, when the user clears a search, then the page makes one list request through `api.patients` as for any filter change, and no file under api/ or db/ changes.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L25"]}
components:
  - {id: CO-1, name: PatientsPage Clear search, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10], trade_off: "Keep the search box uncontrolled and empty it through a ref, instead of making it controlled: typing behaves exactly as today, at the cost of one ref.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "runs/run_01M97X9Q80R9PB2KXWRAAMSCCE/ide-answers.md#a-02"]}
  - {id: CO-2, name: PatientsPage Clear search tests, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9], trade_off: "Extend the existing page test file rather than add a new one: keeps the patient list tests in one place.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/patients, change: existing, component: CO-1, serves: [REQ-5, REQ-8, AC-6, AC-10], trade_off: "Reuse the existing list request without the search parameter: no API change.", fields: [], cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
answers:
  - {id: A-02, kind: question, about: Q-01, answer: "Search text only (proposed default)", decides: [REQ-4, AC-5, CO-1], mismatch: {text: "The ticket says Clear search shows the full patient list; the user decided it clears only the search text and keeps any Status filter.", cites: ["artifacts/HMS-43/run_01M97X9Q80R9PB2KXWRAAMSCCE/ticket.md#L22"]}}
---
# Change plan: HMS-43

## Summary
HMS-43 asks the patient list to offer a "Clear search" link next to the patient count while the search box has text. Selecting it empties the box, returns the list to its first page without the search, updates the count and puts keyboard focus back in the search box. The API, the database and the rest of the list stay as they are. The main risk is that the search box is uncontrolled (C2): emptying the URL alone would leave the old text in the box, so the box must be emptied directly. The ticket's "full patient list" was narrowed by A-02: any Status filter stays.

## Requirements
- REQ-1 Clear search shows when the box has text (known): when the search box has text, a "Clear search" link shows next to the patient count.
- REQ-2 Clear search hidden when the box is empty (known): when the search box is empty, the link is not shown.
- REQ-3 Clear search empties the search box (known): selecting Clear search empties the search box.
- REQ-4 List without the search from the first page (known): selecting Clear search shows the list without the search text from the first page, keeping any Status filter.
- REQ-5 Count follows the cleared search (known): selecting Clear search updates the count.
- REQ-6 Focus returns to the search box (known): after the search is cleared, keyboard focus moves to the search box.
- REQ-7 Rest of the patient list unchanged (known): nothing else on the patient list changes.
- REQ-8 No API or database change (known): the change touches neither the API nor the database.

## Known
- REQ-1: ticket acceptance criterion 1 (ticket L19-L20).
- REQ-2: ticket acceptance criterion 2 (ticket L21).
- REQ-3: ticket acceptance criterion 3, first part (ticket L22).
- REQ-4: ticket acceptance criterion 3, second part (ticket L22-L23), narrowed by A-02 to keep the Status filter.
- REQ-5: ticket acceptance criterion 3, last part (ticket L23); the count comes from the list response's `total` (C8).
- REQ-6: ticket acceptance criterion 4 (ticket L24).
- REQ-7: ticket acceptance criterion 5, first half (ticket L25).
- REQ-8: ticket acceptance criterion 5, second half (ticket L25).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-02 (Q-01, answered by the engineer): should Clear search reset only the search text, or the Status filter too? Answer: "Search text only (proposed default)". Decides REQ-4, AC-5 and CO-1. Mismatch: the ticket says Clear search shows the full patient list (ticket L22); the user decided it clears only the search text and keeps any Status filter.

Glossary follow-ups:
- patient list (not in glossary): the Patients page (`PatientsPage`): patients newest first, 20 per page, searched by name, code or phone and filtered by status (PRD PAT-2).

## Out of scope
- Resetting the Status filter: per A-02, Clear search leaves it as it is.
- A clear control on the doctor or appointment lists: not asked for.
- Changing how typing in the search box works (it stays uncontrolled, C2).

## Acceptance criteria
- AC-1 (REQ-1): Given the patient list is open with an empty search box, when the user types a search text, then a "Clear search" link shows next to the patient count.
- AC-2 (REQ-2): Given the patient list is opened with no search in the URL, when the list loads, then no Clear search link is shown anywhere on the page.
- AC-3 (REQ-2): Given the search box has text and the Clear search link shows, when the user deletes the text by hand until the box is empty, then the Clear search link is not shown.
- AC-4 (REQ-3, REQ-4): Given a search text whose results are on their second page, when the user selects Clear search, then the search box is empty, the URL has neither the search nor the page parameter, and the list shows its first page.
- AC-5 (REQ-4): Given the Status filter is Inactive and a search text is entered, when the user selects Clear search, then the Status filter still reads Inactive and the list shows every Inactive patient from the first page, not only the search matches.
- AC-6 (REQ-5): Given a search whose count reads "1 patient" while the list without the search has a larger total, when the user selects Clear search, then the count shows the total from the new list response.
- AC-7 (REQ-6): Given a search text and keyboard focus on the Clear search link, when the user presses Enter, then the search is cleared and keyboard focus is on the search box.
- AC-8 (REQ-7): Given a search with matches, when the list shows its results, then the table keeps its columns (Code, Name, Age, Gender, Phone, Status, Next appointment), the pagination is unchanged, and the `aria-live="polite"` count paragraph holds only the count text.
- AC-9 (REQ-7, REQ-1): Given a search text that matches no patient, when the list loads, then "No patients match." still shows below the table and the Clear search link shows next to the count.
- AC-10 (REQ-8): Given the change is built, when the user clears a search, then the page makes one list request through `api.patients` as for any filter change, and no file under api/ or db/ changes.

## Overview
`PatientsPage` (C1) gets a ref on its search box and a "Clear search" control rendered beside the count paragraph, outside its `aria-live` region (C4), so screen readers keep announcing only the count. The control is a `<button type="button" className="link">`, the app's existing link-styled button (C6). It shows while the search box holds text. Selecting it empties the box through the ref (the box is uncontrolled, C2), calls the page's existing set helper to drop the search, which also drops the page parameter (C3) and keeps Status (C5, A-02), and then focuses the box. The list reloads through `api.patients` on the URL change (C7), and the count follows from the response `total` (C8). Trade-offs: a ref instead of a controlled input keeps typing behaviour unchanged; a link-styled button instead of an anchor follows the app's convention for in-page actions, so assistive technology announces it as a button. Tests extend the existing page test file (C10).

## Components
- CO-1 PatientsPage Clear search — changed (module:sample-system:web, `web/src/pages/PatientsPage.tsx`); serves REQ-1 to REQ-8, AC-1 to AC-10.
- CO-2 PatientsPage Clear search tests — changed (module:sample-system:web, `web/src/__tests__/PatientsPage.test.tsx`); serves REQ-1 to REQ-7, AC-1 to AC-9.

Endpoints:
- EP-1 GET /api/patients — existing (component CO-1; serves REQ-5, REQ-8, AC-6, AC-10). No new or changed fields.
