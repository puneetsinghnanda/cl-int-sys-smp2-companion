---
schema: change-plan.v1
run_id: run_01M9Z100F00T6DGR61H4B03PGB
step: plan
attempt: 1
skill: change-plan@1.1.0
inputs:
  - {path: artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md, sha256: 4ca518b6ece9e0e83ad11ebde0b2e2351bfd2b28dc0f0ac34ef578b80612964a}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: d37506fa79f3bbd7b3c58bc8fb65d64e13316e9b8b94b42a899f679176c8eb09}
  - {path: context/architecture.md, sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d}
  - {path: context/conventions.md, sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8}
  - {path: context/generated/module-map.json, sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d}
  - {path: context/generated/api-inventory.json, sha256: 0a3635e6f8ac48b970653af93229d711a2d0a5f0988348880c231d64c9224960}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The patient list screen is the component `PatientsPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C2, text: "The web app is the module `web`.", cites: ["context/generated/module-map.json#module:sample-system:web"]}
  - {id: C3, text: "The patient list is loaded from the existing route in `api/src/routes/patients.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: C4, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C5, text: "List pages page through results with the shared `Pagination` component.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Pagination.tsx:Pagination"]}
  - {id: C6, text: "List responses carry a `total` of all matching items, not only the current page.", cites: ["context/conventions.md#lists"]}
  - {id: C7, text: "Existing tests for the patient list live in `web/src/__tests__/PatientsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]}
  - {id: C8, text: "Clear search leaves the Status filter as chosen: `Keep Status filter`.", cites: ["runs/run_01M9Z100F00T6DGR61H4B03PGB/ide-answers.md#a-01"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Link shown while searching, type: functional, status: known, statement: "When the patient search box has text in it, a `Clear search` link shows next to the patient count.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L19-L20"]}
  - {id: REQ-2, title: Link hidden when search is empty, type: functional, status: known, statement: "When the search box is empty, the `Clear search` link is not shown.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L21"]}
  - {id: REQ-3, title: Clear empties the search box, type: functional, status: known, statement: "Selecting `Clear search` empties the search box.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L22"]}
  - {id: REQ-4, title: Full list from the first page, type: functional, status: known, statement: "Selecting `Clear search` shows the full patient list from the first page; the Status filter stays as chosen, so the full list is every patient for that status.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L22-L23", "runs/run_01M9Z100F00T6DGR61H4B03PGB/ide-answers.md#a-01"]}
  - {id: REQ-5, title: Count updates, type: functional, status: known, statement: "After `Clear search`, the patient count updates to the list without the search.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L23"]}
  - {id: REQ-6, title: Focus returns to the search box, type: functional, status: known, statement: "After the search is cleared, keyboard `focus` moves to the search box.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L24"]}
  - {id: REQ-7, title: Rest of the list unchanged, type: constraint, status: known, statement: "The rest of the patient list is `unchanged`: table columns, count wording, no-match message, pagination and the Status filter behave as before the change.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25"]}
  - {id: REQ-8, title: No API change, type: constraint, status: known, statement: "No `API` change is made.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25"]}
  - {id: REQ-9, title: No database change, type: constraint, status: known, statement: "No `database` change is made.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25"]}
unknowns: []
questions: []
glossary:
  - {term: front-desk staff, found: true}
  - {term: patient count, found: false, definition: "The line above the patient table that shows how many patients match the current search and filters, across all pages."}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1], text: "Given the patient list with an empty search box, when staff type a name into the search box, then a `Clear search` link appears next to the patient count.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L19-L20"]}
  - {id: AC-2, reqs: [REQ-2], text: "Given staff open the patient list with no search text, when the list has loaded, then no `Clear search` link is shown next to the patient count.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L21"]}
  - {id: AC-3, reqs: [REQ-2], text: "Given staff typed text and the `Clear search` link is shown, when they delete the text by hand until the box is empty, then the link is no longer shown.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L21"]}
  - {id: AC-4, reqs: [REQ-3], text: "Given the search box holds text and the list shows only matching patients, when staff select `Clear search`, then the search box is empty.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L22"]}
  - {id: AC-5, reqs: [REQ-4], text: "Given a search whose matches span several pages and staff are on its second page, when they select `Clear search`, then the list requests and shows the first page of patients with no search text.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L22-L23"]}
  - {id: AC-6, reqs: [REQ-4], text: "Given search text and the Status filter set to Inactive, when staff select `Clear search`, then the Status filter still shows Inactive and the list shows every Inactive patient from the first page.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L22-L23", "runs/run_01M9Z100F00T6DGR61H4B03PGB/ide-answers.md#a-01"]}
  - {id: AC-7, reqs: [REQ-5], text: "Given a search that matches fewer patients than the full list, when staff select `Clear search`, then the patient count shows the `total` of the new list response, not the search's total.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L23", "context/conventions.md#lists"]}
  - {id: AC-8, reqs: [REQ-6], text: "Given keyboard focus is on the `Clear search` link, when staff activate it with the keyboard, then focus is on the search box and the next typed character goes into it.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L24"]}
  - {id: AC-9, reqs: [REQ-7], text: "Given a search with text, when staff select `Clear search`, then the patient table shows the same columns, in the same order, as the page before the change.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25", "context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: AC-10, reqs: [REQ-7], text: "Given no search text, when the patient list has loaded, then the patient count reads the same as on the page before the change, for one patient and for many.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25", "context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: AC-11, reqs: [REQ-1, REQ-7], text: "Given a search that matches no patient, when the list has loaded, then the same no-match message as before the change shows, the `Clear search` link still shows, and selecting it brings the patient rows back.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L19-L25", "context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: AC-12, reqs: [REQ-7], text: "Given the full patient list with no search text, when staff move to the next page with the pagination control, then the page changes as before the change and no `Clear search` link shows.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25", "context/generated/module-map.json#sym:sample-system:web/src/components/Pagination.tsx:Pagination"]}
  - {id: AC-13, reqs: [REQ-7], text: "Given no search text, when staff change the Status filter, then the list is filtered by status as before the change and no `Clear search` link shows.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25", "context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: AC-14, reqs: [REQ-8, REQ-9], text: "Given the finished change, when its diff is reviewed, then it changes no file in the `api` or `db` modules, adds no migration, and the list still loads from the existing patients route.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L25", "context/generated/api-inventory.json#http:GET:/api/patients"]}
components:
  - {id: CO-1, name: PatientsPage Clear search link, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14], trade_off: "Rendered as a button styled as a link because it acts in place and does not navigate; screen readers announce it as a button, not a link.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "context/generated/module-map.json#module:sample-system:web", "runs/run_01M9Z100F00T6DGR61H4B03PGB/ide-answers.md#a-01"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/patients, change: existing, component: CO-1, serves: [REQ-4, REQ-5, REQ-8, AC-5, AC-6, AC-7, AC-14], trade_off: "Reusing the existing list call without the search text keeps the change web-only, as the ticket requires.", fields: [], cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Keep Status filter (proposed default)", decides: [REQ-4, AC-6, CO-1, C8], mismatch: {text: "Ticket says Clear search shows the full patient list; user decided the Status filter stays, so the full list is every patient for the chosen status.", cites: ["artifacts/HMS-43/run_01M9Z100F00T6DGR61H4B03PGB/ticket.md#L22-L23"]}}
---
# Change plan: HMS-43

## Summary
Front-desk staff want a one-step way to clear the patient list search. A "Clear search" link shows next to the patient count while the search box holds text. Selecting it empties the box, reloads the list from the first page with the new count, and puts keyboard focus back in the box. The main risks are leaving the old page number in place after clearing, the count still showing the search's total, and side effects on the rest of the page (columns, pagination, Status filter). The change stays in the web app: no API or database change.

## Requirements
- REQ-1 Link shown while searching (known): with text in the search box, a Clear search link shows next to the patient count.
- REQ-2 Link hidden when search is empty (known): with an empty search box, the link is not shown.
- REQ-3 Clear empties the search box (known): selecting Clear search empties the search box.
- REQ-4 Full list from the first page (known): selecting Clear search shows the full patient list from the first page; the Status filter stays as chosen.
- REQ-5 Count updates (known): the patient count updates to the list without the search.
- REQ-6 Focus returns to the search box (known): keyboard focus moves to the search box.
- REQ-7 Rest of the list unchanged (known): columns, count wording, no-match message, pagination and Status filter behave as before.
- REQ-8 No API change (known).
- REQ-9 No database change (known).

## Known
- REQ-1: ticket acceptance criterion 1 (ticket L19-L20).
- REQ-2: ticket acceptance criterion 2 (ticket L21).
- REQ-3: ticket acceptance criterion 3, first part (ticket L22).
- REQ-4: ticket acceptance criterion 3, second part (ticket L22-L23), with the Status filter decided by A-01.
- REQ-5: ticket acceptance criterion 3, last part (ticket L23).
- REQ-6: ticket acceptance criterion 4 (ticket L24).
- REQ-7, REQ-8, REQ-9: ticket acceptance criterion 5, split into its separately testable parts (ticket L25).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-dbe4): "When staff select Clear search with a Status filter set, what happens to that filter?" Answer: Keep Status filter (proposed default). Decides REQ-4, AC-6, CO-1, C8. Mismatch: the ticket says Clear search shows the full patient list; the user decided the Status filter stays, so the full list is every patient for the chosen status.

Glossary follow-ups:
- patient count (not in glossary): the line above the patient table that shows how many patients match the current search and filters, across all pages.

## Out of scope
- Any change to the API route or the patient repository: the ticket rules out API changes (ticket L25).
- Any database migration: the ticket rules out database changes (ticket L25).
- The global search in the top bar (`GET /api/search`): the ticket is about the patient list search box only.
- Resetting the Status filter on Clear search: the user chose to keep it (A-01).

## Acceptance criteria
- AC-1 (REQ-1): Given the patient list with an empty search box, when staff type a name into the search box, then a Clear search link appears next to the patient count.
- AC-2 (REQ-2): Given staff open the patient list with no search text, when the list has loaded, then no Clear search link is shown next to the patient count.
- AC-3 (REQ-2): Given staff typed text and the Clear search link is shown, when they delete the text by hand until the box is empty, then the link is no longer shown.
- AC-4 (REQ-3): Given the search box holds text and the list shows only matching patients, when staff select Clear search, then the search box is empty.
- AC-5 (REQ-4): Given a search whose matches span several pages and staff are on its second page, when they select Clear search, then the list requests and shows the first page of patients with no search text.
- AC-6 (REQ-4): Given search text and the Status filter set to Inactive, when staff select Clear search, then the Status filter still shows Inactive and the list shows every Inactive patient from the first page.
- AC-7 (REQ-5): Given a search that matches fewer patients than the full list, when staff select Clear search, then the patient count shows the total of the new list response, not the search's total.
- AC-8 (REQ-6): Given keyboard focus is on the Clear search link, when staff activate it with the keyboard, then focus is on the search box and the next typed character goes into it.
- AC-9 (REQ-7): Given a search with text, when staff select Clear search, then the patient table shows the same columns, in the same order, as the page before the change.
- AC-10 (REQ-7): Given no search text, when the patient list has loaded, then the patient count reads the same as on the page before the change, for one patient and for many.
- AC-11 (REQ-1, REQ-7): Given a search that matches no patient, when the list has loaded, then the same no-match message as before the change shows, the Clear search link still shows, and selecting it brings the patient rows back.
- AC-12 (REQ-7): Given the full patient list with no search text, when staff move to the next page with the pagination control, then the page changes as before the change and no Clear search link shows.
- AC-13 (REQ-7): Given no search text, when staff change the Status filter, then the list is filtered by status as before the change and no Clear search link shows.
- AC-14 (REQ-8, REQ-9): Given the finished change, when its diff is reviewed, then it changes no file in the api or db modules, adds no migration, and the list still loads from the existing patients route.

## Overview
The change lives entirely in the patient list screen, `PatientsPage` in the `web` module (C1, C2). The page already loads its rows through `web/src/api/client.ts` from the existing `GET /api/patients` route (C3, C4), and the response's `total` drives the patient count (C6). Clear search removes the search text from the page's filters and drops the page number, so the next request is for the first page with no search text. It also empties the input and moves focus to it. The Status filter is left as it is (A-01, C8). The link renders only when the search text is non-empty, so the no-match state still offers it (AC-11).
Partitions of "unchanged" (REQ-7): table columns (AC-9), count wording (AC-10), no-match message (AC-11), pagination (AC-12) and Status filter (AC-13).
Trade-offs: the control is a button styled as a link, because it acts in place rather than navigating; screen readers announce it as a button. Reusing the existing list call keeps the change web-only, with no API surface added. New tests extend the existing page tests in `web/src/__tests__/PatientsPage.test.tsx` (C7).

## Components
- CO-1 PatientsPage Clear search link — changed (module web); serves REQ-1 to REQ-9 and AC-1 to AC-14.

Endpoints:
- GET /api/patients — existing (EP-1, used by CO-1; serves REQ-4, REQ-5, REQ-8, AC-5, AC-6, AC-7, AC-14). Fields: none new or changed.
