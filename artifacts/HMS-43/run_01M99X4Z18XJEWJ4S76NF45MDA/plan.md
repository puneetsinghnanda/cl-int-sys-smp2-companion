---
schema: change-plan.v1
run_id: run_01M99X4Z18XJEWJ4S76NF45MDA
step: plan
attempt: 2
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md, sha256: 221f6fdabf54d7f5ee09728eaea2673875414a904bd2f614ca1521880af1e378}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
resolves:
  - {id: F-1, how: "AC-8, AC-9, AC-11, AC-12 and AC-13 now compare UI text with the page before the change instead of quoting exact strings."}
claims:
  - {id: C1, text: "The patient list page is the `PatientsPage` component.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C2, text: "The page lives in `web/src/pages/PatientsPage.tsx`, inside the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C3, text: "The patient list is served by the existing route `/api/patients` (GET).", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: C4, text: "That route is declared in `api/src/routes/patients.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: C5, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C6, text: "List responses carry `total`, the count of every matching item, next to items, page and page_size.", cites: ["context/conventions.md#lists"]}
  - {id: C7, text: "Existing page tests live in `web/src/__tests__/PatientsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: "Show Clear search while the box has text", type: functional, status: known, statement: "When the patient search box holds any text, spaces included, a `Clear search` link shows next to the patient count.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L19-L20", "runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-02"]}
  - {id: REQ-2, title: "Hide Clear search while the box is empty", type: functional, status: known, statement: "When the search box is empty, the `link` is not shown.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L21"]}
  - {id: REQ-3, title: "Clear search empties the box", type: functional, status: known, statement: "Selecting Clear search `empties the search box`.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L22"]}
  - {id: REQ-4, title: "Clear search shows the full list from the first page", type: functional, status: known, statement: "Selecting Clear search shows the `full patient list` from the first page; a Status filter that is set stays set.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L22-L23", "runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-01"]}
  - {id: REQ-5, title: "Clear search updates the count", type: functional, status: known, statement: "Selecting Clear search `updates the count` to the total of the full list.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L23"]}
  - {id: REQ-6, title: "Focus returns to the search box", type: functional, status: known, statement: "After the search is cleared, `keyboard focus` moves to the search box.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L24"]}
  - {id: REQ-7, title: "Rest of the patient list unchanged", type: constraint, status: known, statement: "The rest of the patient list is `unchanged`: columns, count wording, empty message and pagination.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
  - {id: REQ-8, title: "No API change", type: constraint, status: known, statement: "The change makes `no API` change.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
  - {id: REQ-9, title: "No database change", type: constraint, status: known, statement: "The change makes no `database` change.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
unknowns: []
questions: []
glossary:
  - {term: "Front-desk staff", found: true}
  - {term: "Clear search", found: false, definition: "A link-styled button on the patient list that empties the search box, returns the list to its first page and puts keyboard focus back in the search box."}
  - {term: "Patient count", found: false, definition: "The line above the patient table that states how many patients match the current search and Status filter, counting every page, not only the shown one."}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1], text: "Given the patient list has loaded and the search box holds text that matches at least one patient, when the page renders, then a 'Clear search' control shows in the patient count line, right after the count text.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L19-L20"]}
  - {id: AC-2, reqs: [REQ-1], text: "Given the search box holds only spaces, when the list has loaded, then the 'Clear search' control shows.", cites: ["runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-02"]}
  - {id: AC-3, reqs: [REQ-2], text: "Given the patient list is opened with no search text in the box or the address, when the list has loaded, then no 'Clear search' control is shown.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L21"]}
  - {id: AC-4, reqs: [REQ-2], text: "Given the user typed search text and the 'Clear search' control is shown, when the user deletes every character by hand, then the control disappears once the list reloads.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L21"]}
  - {id: AC-5, reqs: [REQ-3], text: "Given the search box holds text and the list shows its second page, when the user selects 'Clear search', then the search box value is empty and the address no longer carries a q parameter.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L22", "sample-system:web/src/pages/PatientsPage.tsx#L24"]}
  - {id: AC-6, reqs: [REQ-4], text: "Given the search box holds text, no Status filter is set and the list shows its second page, when the user selects 'Clear search', then the next list request carries no search text and page 1 (the page always sends page, defaulting to 1), and the first page of all patients shows.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L22-L23", "sample-system:web/src/pages/PatientsPage.tsx#L24"]}
  - {id: AC-7, reqs: [REQ-4], text: "Given the search box holds text, Status is set to Inactive and the list shows its second page, when the user selects 'Clear search', then the next list request carries status INACTIVE, no search text and page 1, and the Status select still reads Inactive.", cites: ["runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-01", "sample-system:web/src/pages/PatientsPage.tsx#L24"]}
  - {id: AC-8, reqs: [REQ-5], text: "Given the search matches fewer patients than the full list holds, when the user selects 'Clear search', then the count shows the total from the new list response, worded as the page worded that total before the change.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L23", "context/conventions.md#lists"]}
  - {id: AC-9, reqs: [REQ-6], text: "Given the user selects 'Clear search' with a pointer, when the click is handled, then keyboard focus is on the patient search box.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L24"]}
  - {id: AC-10, reqs: [REQ-6], text: "Given keyboard focus is on the 'Clear search' control, when the user presses Enter, then the search box is empty and keyboard focus is on the search box.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L24"]}
  - {id: AC-11, reqs: [REQ-7], text: "Given the list is shown with and without search text, when the table renders, then its column headers and their order are the same as before the change in both cases.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
  - {id: AC-12, reqs: [REQ-7], text: "Given no search text, when the list loads with exactly one patient and again with more than one, then the count wording matches the page before the change in both cases and no 'Clear search' control shows.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
  - {id: AC-13, reqs: [REQ-7], text: "Given the search text matches no patient, when the list loads, then the page shows the same empty-list message as before the change, the count shows a total of zero and the 'Clear search' control shows.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
  - {id: AC-14, reqs: [REQ-7], text: "Given the search was cleared and the full list holds more than one page, when the user selects the next page in the pagination control, then the second page of all patients shows, the count stays the same and the address carries no q.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
  - {id: AC-15, reqs: [REQ-8], text: "Given the HMS-43 change, when its changed files are listed, then none is under api/ and the GET /api/patients request and response keep their current fields.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25", "context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: AC-16, reqs: [REQ-9], text: "Given the HMS-43 change, when its changed files are listed, then none is under db/ and no migration file is added.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L25"]}
components:
  - {id: CO-1, name: "PatientsPage Clear search control", module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14], trade_off: "Clear only q through the page's existing parameter helper, which also drops page; keeping Status follows the user's answer, at the cost of the list not always showing every patient.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-01", "runs/run_01M99X4Z18XJEWJ4S76NF45MDA/ide-answers.md#a-02"]}
  - {id: CO-2, name: "Patients API route", module: "module:sample-system:api", change: existing, serves: [REQ-8, AC-15], trade_off: "Untouched: the list response already carries total, so the count updates without an API change.", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: CO-3, name: "Database migrations", module: "module:sample-system:db", change: existing, serves: [REQ-9, AC-16], trade_off: "Untouched: clearing a search is client state only.", cites: ["context/generated/module-map.json#module:sample-system:db"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/patients, change: existing, component: CO-2, serves: [REQ-5, REQ-8, AC-8, AC-15], trade_off: "Reused as is; its total feeds the count after the search is cleared.", fields: [], cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Keep Status (proposed default)", decides: [REQ-4, AC-7, CO-1], mismatch: {text: "Ticket says Clear search shows the full patient list; user decided a set Status filter stays set, so the list is full only within the chosen status.", cites: ["artifacts/HMS-43/run_01M99X4Z18XJEWJ4S76NF45MDA/ticket.md#L22-L23"]}}
  - {id: A-02, kind: question, about: Q-02, answer: "Show it (proposed default)", decides: [REQ-1, AC-2, CO-1]}
---
# Change plan: HMS-43

## Summary
HMS-43 asks for a "Clear search" link on the patient list. It shows while the search box holds text, and selecting it empties the box, shows the list from its first page, updates the count and puts keyboard focus back in the search box. The change is limited to the web page `PatientsPage` (C1, C2), with no API or database change. The main risks: the search input is uncontrolled, so emptying the URL parameter alone may leave the old text in the box; clearing could drop the Status filter or keep a stale page number; and the "unchanged" parts of the list (columns, count wording, empty message, pagination) could change by accident.

Resolves F-1: AC-8, AC-9, AC-11, AC-12 and AC-13 now compare UI text with the page before the change instead of quoting exact strings.

## Requirements
- REQ-1 Show Clear search while the box has text (known): when the patient search box holds any text, spaces included, a Clear search link shows next to the patient count.
- REQ-2 Hide Clear search while the box is empty (known): when the search box is empty, the link is not shown.
- REQ-3 Clear search empties the box (known): selecting Clear search empties the search box.
- REQ-4 Clear search shows the full list from the first page (known): selecting Clear search shows the full patient list from the first page; a Status filter that is set stays set.
- REQ-5 Clear search updates the count (known): selecting Clear search updates the count to the total of the full list.
- REQ-6 Focus returns to the search box (known): after the search is cleared, keyboard focus moves to the search box.
- REQ-7 Rest of the patient list unchanged (known): columns, count wording, empty message and pagination stay as they are.
- REQ-8 No API change (known): the change makes no API change.
- REQ-9 No database change (known): the change makes no database change.

## Known
- REQ-1: ticket acceptance criterion 1 (L19-L20); the user confirmed that text made only of spaces counts (A-02).
- REQ-2: ticket acceptance criterion 2 (L21).
- REQ-3: ticket acceptance criterion 3 (L22).
- REQ-4: ticket acceptance criterion 3 (L22-L23); the user decided the Status filter stays set (A-01).
- REQ-5: ticket acceptance criterion 3 (L23).
- REQ-6: ticket acceptance criterion 4 (L24).
- REQ-7: ticket acceptance criterion 5 (L25).
- REQ-8: ticket acceptance criterion 5 (L25).
- REQ-9: ticket acceptance criterion 5 (L25).

## Assumed
None.

## Unknown
None.

## Open questions
No open questions.

Answered in the IDE:
- A-01 (Q-01, answered by eng-dbe4): "If a Status filter is set when the user selects Clear search, what happens to it?" Answer: Keep Status (proposed default). Decides REQ-4, AC-7, CO-1. Mismatch: the ticket says "the full patient list" (L22-L23); the user decided a set Status filter stays set, so the list is full only within the chosen status.
- A-02 (Q-02, answered by eng-dbe4): "If the box holds only spaces, should the Clear search link show?" Answer: Show it (proposed default). Decides REQ-1, AC-2, CO-1. No mismatch.

Glossary follow-ups:
- Clear search: a link-styled button on the patient list that empties the search box, returns the list to its first page and puts keyboard focus back in the search box.
- Patient count: the line above the patient table that states how many patients match the current search and Status filter, counting every page, not only the shown one.

## Out of scope
- The user story line (L13-L14) is a goal, not a separate behaviour; REQ-1 to REQ-6 cover it.
- Clearing the Status filter: the user decided Clear search keeps it (A-01). A separate "clear all filters" control is not asked for.
- Search on other lists (doctors, appointments) is not part of this ticket.

## Acceptance criteria
- AC-1 (REQ-1): Given the patient list has loaded and the search box holds text that matches at least one patient, when the page renders, then a 'Clear search' control shows in the patient count line, right after the count text.
- AC-2 (REQ-1): Given the search box holds only spaces, when the list has loaded, then the 'Clear search' control shows.
- AC-3 (REQ-2): Given the patient list is opened with no search text in the box or the address, when the list has loaded, then no 'Clear search' control is shown.
- AC-4 (REQ-2): Given the user typed search text and the 'Clear search' control is shown, when the user deletes every character by hand, then the control disappears once the list reloads.
- AC-5 (REQ-3): Given the search box holds text and the list shows its second page, when the user selects 'Clear search', then the search box value is empty and the address no longer carries a q parameter.
- AC-6 (REQ-4): Given the search box holds text, no Status filter is set and the list shows its second page, when the user selects 'Clear search', then the next list request carries no search text and page 1 (the page always sends page, defaulting to 1), and the first page of all patients shows.
- AC-7 (REQ-4): Given the search box holds text, Status is set to Inactive and the list shows its second page, when the user selects 'Clear search', then the next list request carries status INACTIVE, no search text and page 1, and the Status select still reads Inactive.
- AC-8 (REQ-5): Given the search matches fewer patients than the full list holds, when the user selects 'Clear search', then the count shows the total from the new list response, worded as the page worded that total before the change.
- AC-9 (REQ-6): Given the user selects 'Clear search' with a pointer, when the click is handled, then keyboard focus is on the patient search box.
- AC-10 (REQ-6): Given keyboard focus is on the 'Clear search' control, when the user presses Enter, then the search box is empty and keyboard focus is on the search box.
- AC-11 (REQ-7): Given the list is shown with and without search text, when the table renders, then its column headers and their order are the same as before the change in both cases.
- AC-12 (REQ-7): Given no search text, when the list loads with exactly one patient and again with more than one, then the count wording matches the page before the change in both cases and no 'Clear search' control shows.
- AC-13 (REQ-7): Given the search text matches no patient, when the list loads, then the page shows the same empty-list message as before the change, the count shows a total of zero and the 'Clear search' control shows.
- AC-14 (REQ-7): Given the search was cleared and the full list holds more than one page, when the user selects the next page in the pagination control, then the second page of all patients shows, the count stays the same and the address carries no q.
- AC-15 (REQ-8): Given the HMS-43 change, when its changed files are listed, then none is under api/ and the GET /api/patients request and response keep their current fields.
- AC-16 (REQ-9): Given the HMS-43 change, when its changed files are listed, then none is under db/ and no migration file is added.

## Overview
The change sits in one web component: `PatientsPage` in `web/src/pages/PatientsPage.tsx` (C1, C2). Next to the patient count it renders a "Clear search" control whenever the q search parameter holds any text. Selecting it clears q through the page's existing parameter helper, which also drops the page parameter, so the list reloads from page 1 and keeps Status (A-01). Because the search input is uncontrolled, the control also empties the input's value directly and then focuses it. The count needs no new data: the list response already carries `total` (C6) from the existing `/api/patients` route (C3, C4), reached through `web/src/api/client.ts` (C5). Tests go next to the existing ones in `web/src/__tests__/PatientsPage.test.tsx` (C7). The "unchanged" criteria (AC-8, AC-11 to AC-13) compare with the page as it is before the change, so a test can assert them against the existing strings without this plan restating them.
Trade-offs:
- The control is a `<button type="button">` styled as a link, the pattern the app already uses for inline actions. It looks like the link the ticket asks for, and it is announced as an action and works with Enter.
- Status is kept rather than reset, per A-01. The page then shows every patient only when no Status filter is set.
- Text made only of spaces shows the control, per A-02. This matches what the box already sends as q.

## Components
- CO-1 PatientsPage Clear search control (changed, module:sample-system:web): serves REQ-1 to REQ-7 and AC-1 to AC-14.
- CO-2 Patients API route (existing, module:sample-system:api): serves REQ-8, AC-15.
- CO-3 Database migrations (existing, module:sample-system:db): serves REQ-9, AC-16.

Endpoints:
- EP-1 GET /api/patients — existing (CO-2; serves REQ-5, REQ-8, AC-8, AC-15). Fields: none new or changed.
