---
schema: change-plan.v1
run_id: run_01M9802KZ8Y67FVNRP1WH39GS4
step: plan
attempt: 2
skill: change-plan@1.0.0
inputs:
- path: artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md
  sha256: 04fff6ae80a0899ab6ee0520b9aa0e39e60bfbeabdbd6158b0a82a4399564e5a
- path: context/intent-baseline.md
  sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
- path: context/glossary.md
  sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
- path: context/architecture.md
  sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
- path: context/generated/module-map.json
  sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
- path: context/generated/api-inventory.json
  sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
resolves:
- id: F-1
  how: "AC-6 now expects the default page=1 and no q, so a correct Clear search passes while a kept page=2 fails."
- id: F-2
  how: "Added AC-17 to AC-19 for the columns, the plural count, the empty message and pagination under REQ-10."
claims:
- id: C1
  text: "The patient list page is the `PatientsPage` component in the web module."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
- id: C2
  text: "The patient list is served in the web app at the UI route `/patients`."
  cites: ["context/generated/api-inventory.json#ui:/patients"]
- id: C3
  text: "The patient list data comes from the list route in `api/src/routes/patients.ts`, which this change does not touch."
  cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
- id: C4
  text: "The web app talks to the API only through `web/src/api/client.ts`, so the existing list request is reused."
  cites: ["context/architecture.md#components"]
- id: C5
  text: "Lists answer `{ items, page, page_size, total }`, so the count after clearing comes from the new response total."
  cites: ["context/conventions.md#lists"]
- id: C6
  text: "Existing page tests live in `web/src/__tests__/PatientsPage.test.tsx` and must keep passing."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
assumed: []
unknown: []
requirements:
- id: REQ-1
  title: Show Clear search when the search box has text
  type: functional
  status: known
  statement: "When the patient search box contains any text, including text made only of spaces, a Clear search control is shown next to the patient count."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L19-L20", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-04"]
- id: REQ-2
  title: Hide Clear search when the search box is empty
  type: functional
  status: known
  statement: "When the patient search box is empty, the Clear search control is not shown."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L21"]
- id: REQ-3
  title: Clear search empties the search box
  type: functional
  status: known
  statement: "Selecting Clear search empties the patient search box."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L22"]
- id: REQ-4
  title: Clear search shows the full list from the first page
  type: functional
  status: known
  statement: "Selecting Clear search shows the patient list without the search filter, starting from the first page."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L22-L23"]
- id: REQ-5
  title: Clear search updates the count
  type: functional
  status: known
  statement: "After Clear search, the patient count shows the total of the unfiltered list response."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L23"]
- id: REQ-6
  title: Focus moves to the search box
  type: functional
  status: known
  statement: "After the search is cleared, keyboard focus moves to the patient search box."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L24"]
- id: REQ-7
  title: Status filter is kept
  type: functional
  status: known
  statement: "Clear search clears only the search text and the page; a chosen Status filter stays selected and still applies."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L22", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-01"]
- id: REQ-8
  title: Clear search shows only with the count
  type: functional
  status: known
  statement: "Clear search is shown only together with the patient count line, so it is hidden while the list first loads and when the list request fails."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L19-L20", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-03"]
- id: REQ-9
  title: Clear search is a button styled as a link
  type: constraint
  status: known
  statement: "Clear search is a button of type button styled as a link, with the accessible name Clear search."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L19", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-02"]
- id: REQ-10
  title: Rest of the patient list unchanged
  type: constraint
  status: known
  statement: "The columns, rows, count wording, empty message and pagination of the patient list behave as before."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25"]
- id: REQ-11
  title: No API or database change
  type: constraint
  status: known
  statement: "The change makes no API change and no database change."
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25"]
unknowns: []
questions: []
glossary:
- {term: Front-desk staff, found: true}
- {term: Patient list, found: false, definition: "The Patients page at /patients: a paged table of patients with a search box, a Status filter and a count of matching patients."}
acceptance_criteria:
- id: AC-1
  reqs: [REQ-1]
  text: 'Given the patient list has loaded with the search box containing "Test Patient", when the page shows the count line, then a "Clear search" control is shown next to the patient count.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L19-L20"]
- id: AC-2
  reqs: [REQ-1]
  text: 'Given the patient list has loaded with the search box containing only a single space, when the page shows the count line, then the "Clear search" control is shown.'
  cites: ["runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-04"]
- id: AC-3
  reqs: [REQ-2]
  text: 'Given the patient list has loaded with an empty search box, when the page shows the count line, then no "Clear search" control is shown.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L21"]
- id: AC-4
  reqs: [REQ-2]
  text: 'Given the search box contains "Test Patient" and "Clear search" is shown, when the user deletes the text by hand until the box is empty, then the "Clear search" control is no longer shown.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L21"]
- id: AC-5
  reqs: [REQ-3]
  text: 'Given the search box contains "Test Patient", when the user selects "Clear search", then the search box value is empty on screen and the URL has no q parameter.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L22"]
- id: AC-6
  reqs: [REQ-4]
  text: 'Given the search box contains "Test Patient" and the user is on the second page of results (page=2), when the user selects "Clear search", then the URL has no q and no page parameter, the next list request carries no q and page=1 (the page default), and the list shows the first page.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L22-L23", "sample-system:web/src/pages/PatientsPage.tsx#L24"]
- id: AC-7
  reqs: [REQ-5]
  text: 'Given the count line shows the filtered total of a search for "Test Patient", when the user selects "Clear search" and the unfiltered response arrives with a larger total, then the count line shows that larger total and not the filtered one.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L23"]
- id: AC-8
  reqs: [REQ-6]
  text: 'Given the search box contains "Test Patient" and focus is on the "Clear search" control, when the user activates it with the keyboard, then keyboard focus is on the search box.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L24"]
- id: AC-9
  reqs: [REQ-7]
  text: 'Given Status is set to Inactive and the search box contains "Test Patient", when the user selects "Clear search", then Status still shows Inactive and the next list request carries status=INACTIVE and no q.'
  cites: ["runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-01"]
- id: AC-10
  reqs: [REQ-7]
  text: 'Given Status is set to Any status and the search box contains "Test Patient", when the user selects "Clear search", then Status still shows Any status and the next list request carries neither status nor q.'
  cites: ["runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-01"]
- id: AC-11
  reqs: [REQ-8]
  text: 'Given the search box contains "Test Patient" and the list request fails, when the page shows the error banner, then no count line and no "Clear search" control are shown.'
  cites: ["runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-03"]
- id: AC-12
  reqs: [REQ-8]
  text: 'Given the page opens with "Test Patient" already in the search box, when the first list request is still pending, then the loading indicator is shown and no "Clear search" control is shown.'
  cites: ["runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-03"]
- id: AC-13
  reqs: [REQ-9]
  text: 'Given the search box contains "Test Patient", when the page shows "Clear search", then it is a button element of type button with the class link and the accessible name Clear search, and it has no link role.'
  cites: ["runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-02"]
- id: AC-14
  reqs: [REQ-10]
  text: 'Given an empty search box and one patient without an upcoming appointment, when the list loads, then the row shows "-" in Next appointment and the count reads "1 patient" as before.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25"]
- id: AC-15
  reqs: [REQ-10]
  text: 'Given the search box contains "Test Patient" and a matching patient has an upcoming appointment, when the list loads, then the Next appointment cell still links to that appointment with the doctor name, beside the new control.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25"]
- id: AC-16
  reqs: [REQ-11]
  text: 'Given the change is complete, when its diff is reviewed, then no file under api/ or db/ changes and the patient list request still uses only the q, status and page parameters.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25"]
- id: AC-17
  reqs: [REQ-10]
  text: 'Given an empty search box and a list response whose total is larger than the rows on this page, when the list loads, then the headers Code, Name, Age, Gender, Phone, Status and Next appointment show as before and the count reads the response total in the plural form "<total> patients".'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L55"]
- id: AC-18
  reqs: [REQ-10]
  text: 'Given the search box contains "Zzz" and the list response has no items and a total of zero, when the list loads, then the count reads "0 patients", the message "No patients match." is shown, and the "Clear search" control is shown.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L89"]
- id: AC-19
  reqs: [REQ-10]
  text: 'Given an empty search box and a list response whose total spans more than one page, when the user selects the next page in the pagination, then the next list request carries page=2, the search box stays empty and no "Clear search" control is shown.'
  cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L90"]
components:
- id: CO-1
  name: PatientsPage Clear search control
  module: module:sample-system:web
  change: changed
  serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-17, AC-18, AC-19]
  trade_off: "Keeps the change inside PatientsPage and reuses the existing button.link pattern; the uncontrolled search input needs a ref to reset its value and take focus, instead of a wider switch to a controlled input."
  cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-01", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-02", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-03", "runs/run_01M9802KZ8Y67FVNRP1WH39GS4/ide-answers.md#a-04"]
- id: CO-2
  name: Patient list API
  module: module:sample-system:api
  change: existing
  serves: [REQ-11, AC-16]
  trade_off: "Clearing re-uses the existing list request without q; no server work is needed."
  cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
endpoints:
- id: EP-1
  method: GET
  path: /api/patients
  change: existing
  component: CO-2
  serves: [REQ-11, AC-16]
  trade_off: "Unchanged; the page simply calls it without the q parameter after Clear search."
  cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
answers:
- id: A-01
  kind: question
  about: Q-01
  answer: "Keep Status (proposed default)"
  decides: [REQ-7, AC-9, AC-10, CO-1]
- id: A-02
  kind: question
  about: Q-02
  answer: "Button styled as link (proposed default)"
  decides: [REQ-9, AC-13, CO-1]
  mismatch:
    text: "The ticket calls the control a Clear search link; the user decided it is a button styled as a link."
    cites: ["artifacts/HMS-43/run_01M9802KZ8Y67FVNRP1WH39GS4/ticket.md#L19"]
- id: A-03
  kind: question
  about: Q-03
  answer: "Only with the count (proposed default)"
  decides: [REQ-8, AC-11, AC-12, CO-1]
- id: A-04
  kind: question
  about: Q-04
  answer: "Yes, show it (proposed default)"
  decides: [REQ-1, AC-2, CO-1]
---
# Change plan: HMS-43

## Summary
HMS-43 asks for a one-step way for front-desk staff to clear the search on the patient list: a "Clear search" control next to the patient count that empties the search box, returns to the full list from the first page, updates the count and puts keyboard focus back in the search box. The change is front-end only, in `PatientsPage`, with no API or database change. The main risk is that the search input is uncontrolled, so clearing the URL alone would leave the old text on screen; the design resets the input through a ref. A second risk is regressions in the existing columns, count wording, empty message and pagination, which the existing page tests and the REQ-10 criteria cover.

## Requirements
- REQ-1 Show Clear search when the search box has text (known): when the search box contains any text, including only spaces, Clear search shows next to the patient count.
- REQ-2 Hide Clear search when the search box is empty (known): with an empty search box, Clear search is not shown.
- REQ-3 Clear search empties the search box (known): selecting Clear search empties the search box.
- REQ-4 Clear search shows the full list from the first page (known): the list loads without the search filter, from the first page.
- REQ-5 Clear search updates the count (known): the count shows the total of the unfiltered response.
- REQ-6 Focus moves to the search box (known): after clearing, keyboard focus is on the search box.
- REQ-7 Status filter is kept (known): only the search text and page are cleared; a chosen Status stays.
- REQ-8 Clear search shows only with the count (known): hidden while the list first loads and when the request fails.
- REQ-9 Clear search is a button styled as a link (known): a button of type button, class link, accessible name Clear search.
- REQ-10 Rest of the patient list unchanged (known): columns, rows, count wording, empty message and pagination behave as before.
- REQ-11 No API or database change (known): the change is web-only.

## Known
- REQ-1: ticket#L19-L20; the spaces-only case is decided by A-04.
- REQ-2: ticket#L21.
- REQ-3: ticket#L22.
- REQ-4: ticket#L22-L23.
- REQ-5: ticket#L23.
- REQ-6: ticket#L24.
- REQ-7: decided by A-01 (keep Status).
- REQ-8: decided by A-03 (only with the count).
- REQ-9: decided by A-02 (button styled as link).
- REQ-10: ticket#L25.
- REQ-11: ticket#L25.

## Assumed
None. The user confirmed every proposed default in the IDE.

## Unknown
None. All questions were answered in the IDE.

## Open questions
No open questions.

Answered in the IDE:
- A-01 (Q-01, answered by eng-dbe4): What happens to the Status filter on Clear search? Answer: Keep Status (proposed default). Decides REQ-7, AC-9, AC-10, CO-1. No mismatch.
- A-02 (Q-02, answered by eng-dbe4): Which element is Clear search? Answer: Button styled as link (proposed default). Decides REQ-9, AC-13, CO-1. Mismatch: the ticket calls the control a Clear search link; the user decided it is a button styled as a link.
- A-03 (Q-03, answered by eng-dbe4): Show Clear search while loading or on error? Answer: Only with the count (proposed default). Decides REQ-8, AC-11, AC-12, CO-1. No mismatch.
- A-04 (Q-04, answered by eng-dbe4): Show Clear search for a spaces-only search? Answer: Yes, show it (proposed default). Decides REQ-1, AC-2, CO-1. No mismatch.

Glossary follow-ups:
- Patient list: proposed definition "The Patients page at /patients: a paged table of patients with a search box, a Status filter and a count of matching patients." For the context owner.

## Out of scope
- Clearing the Status filter: A-01 keeps it; the Appointments page clears all filters, but this ticket does not change that page.
- A keyboard shortcut (such as Escape) to clear the search: not asked for in the ticket.
- Any change to search matching, debounce or the list API: the ticket rules out API changes (ticket#L25).

## Acceptance criteria
- AC-1 (REQ-1): Given the patient list has loaded with the search box containing "Test Patient", when the page shows the count line, then a "Clear search" control is shown next to the patient count.
- AC-2 (REQ-1): Given the patient list has loaded with the search box containing only a single space, when the page shows the count line, then the "Clear search" control is shown.
- AC-3 (REQ-2): Given the patient list has loaded with an empty search box, when the page shows the count line, then no "Clear search" control is shown.
- AC-4 (REQ-2): Given the search box contains "Test Patient" and "Clear search" is shown, when the user deletes the text by hand until the box is empty, then the "Clear search" control is no longer shown.
- AC-5 (REQ-3): Given the search box contains "Test Patient", when the user selects "Clear search", then the search box value is empty on screen and the URL has no q parameter.
- AC-6 (REQ-4): Given the search box contains "Test Patient" and the user is on the second page of results (page=2), when the user selects "Clear search", then the URL has no q and no page parameter, the next list request carries no q and page=1 (the page default), and the list shows the first page.
- AC-7 (REQ-5): Given the count line shows the filtered total of a search for "Test Patient", when the user selects "Clear search" and the unfiltered response arrives with a larger total, then the count line shows that larger total and not the filtered one.
- AC-8 (REQ-6): Given the search box contains "Test Patient" and focus is on the "Clear search" control, when the user activates it with the keyboard, then keyboard focus is on the search box.
- AC-9 (REQ-7): Given Status is set to Inactive and the search box contains "Test Patient", when the user selects "Clear search", then Status still shows Inactive and the next list request carries status=INACTIVE and no q.
- AC-10 (REQ-7): Given Status is set to Any status and the search box contains "Test Patient", when the user selects "Clear search", then Status still shows Any status and the next list request carries neither status nor q.
- AC-11 (REQ-8): Given the search box contains "Test Patient" and the list request fails, when the page shows the error banner, then no count line and no "Clear search" control are shown.
- AC-12 (REQ-8): Given the page opens with "Test Patient" already in the search box, when the first list request is still pending, then the loading indicator is shown and no "Clear search" control is shown.
- AC-13 (REQ-9): Given the search box contains "Test Patient", when the page shows "Clear search", then it is a button element of type button with the class link and the accessible name Clear search, and it has no link role.
- AC-14 (REQ-10): Given an empty search box and one patient without an upcoming appointment, when the list loads, then the row shows "-" in Next appointment and the count reads "1 patient" as before.
- AC-15 (REQ-10): Given the search box contains "Test Patient" and a matching patient has an upcoming appointment, when the list loads, then the Next appointment cell still links to that appointment with the doctor name, beside the new control.
- AC-16 (REQ-11): Given the change is complete, when its diff is reviewed, then no file under api/ or db/ changes and the patient list request still uses only the q, status and page parameters.
- AC-17 (REQ-10): Given an empty search box and a list response whose total is larger than the rows on this page, when the list loads, then the headers Code, Name, Age, Gender, Phone, Status and Next appointment show as before and the count reads the response total in the plural form "<total> patients".
- AC-18 (REQ-10): Given the search box contains "Zzz" and the list response has no items and a total of zero, when the list loads, then the count reads "0 patients", the message "No patients match." is shown, and the "Clear search" control is shown.
- AC-19 (REQ-10): Given an empty search box and a list response whose total spans more than one page, when the user selects the next page in the pagination, then the next list request carries page=2, the search box stays empty and no "Clear search" control is shown.

Resolves:
- F-1: AC-6 now expects the default page=1 and no q, so a correct Clear search passes while a kept page=2 fails.
- F-2: Added AC-17 to AC-19 for the columns, the plural count, the empty message and pagination under REQ-10.

## Overview
The change lives entirely in `PatientsPage` (web module, route `/patients`). The search text is held in the `q` URL parameter, and the page's helper that sets a filter already drops `page` when another key changes. Clear search removes `q` (and so `page`) while keeping `status` (A-01). With no `page` in the URL the page falls back to its default first page, so the existing list effect re-fetches through `web/src/api/client.ts` with page=1, and the count line shows the new `total` (C4, C5). The search input is uncontrolled today, so the implementation keeps a ref to it: on Clear search it sets the input's value to empty and calls `focus()` on it (REQ-3, REQ-6). The control is a `button type="button" className="link"` rendered inside the count line, so it is visible only when the list has data (A-02, A-03). It shows whenever the URL `q` is non-empty, spaces included (A-04).

Trade-offs: a ref plus the existing URL state is a smaller, lower-risk change than converting the input to a controlled one, but implement must reset the DOM value explicitly. Putting the control in the count line means staff cannot clear a search from the error state (accepted in A-03).

## Components
- CO-1 PatientsPage Clear search control — changed (module:sample-system:web). Serves REQ-1 to REQ-10 and AC-1 to AC-15 and AC-17 to AC-19.
- CO-2 Patient list API — existing (module:sample-system:api). Serves REQ-11 and AC-16.

Endpoints:
- GET /api/patients — existing (EP-1, CO-2). No new or changed fields; called without `q` after Clear search.
