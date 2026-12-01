---
schema: intent.v1
run_id: run_01M8R0QNQ0TMH3N3DNMBTVVQVK
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md
    sha256: 8f210c14870989456402784cb7fc9234c659b0d116957f2c029ec6efb41acb1f
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The ticket asks for the `total number of doctors` above the doctor table."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L20"]
  - id: C2
    text: "The text for a total of one is `1 doctor`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L22"]
  - id: C3
    text: "The text for any other total is `<total> doctors`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L22"]
  - id: C4
    text: "After a search or filter change, the `count shows the new total`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L24"]
  - id: C5
    text: "The count follows the patient list count: `same style and screen-reader announcement`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L25"]
  - id: C6
    text: "The ticket allows `no API or database change`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L26"]
  - id: C7
    text: "The doctor list shows `20 doctors per page`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L16"]
  - id: C8
    text: "The patient list already shows a total, for example `12 patients`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L17"]
  - id: C9
    text: "Front-desk staff are the hospital staff who `register patients`."
    cites: ["context/glossary.md#front-desk-staff"]
  - id: C10
    text: "The baseline goal is that staff `manage doctors`, patients and appointments end to end."
    cites: ["context/intent-baseline.md#goals"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Total above the doctor table
    type: functional
    status: known
    statement: "Above the doctor table, the page shows the total number of doctors that match the current search and filters, on all pages, not only the current one."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L20-L21"]
  - id: REQ-2
    title: Singular text
    type: functional
    status: known
    statement: "When the total is 1, the text is \"1 doctor\"."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L22"]
  - id: REQ-3
    title: Plural text
    type: functional
    status: known
    statement: "When the total is not 1, the text is \"<total> doctors\", for example \"25 doctors\" or \"0 doctors\"."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L22-L23"]
  - id: REQ-4
    title: Count follows search and filters
    type: functional
    status: known
    statement: "When a search or filter changes the results, the count shows the new total."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L24"]
  - id: REQ-5
    title: Same style as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same style as the count on the patient list."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L25"]
  - id: REQ-6
    title: Same screen-reader announcement as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same screen-reader announcement as the count on the patient list."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L25"]
  - id: REQ-7
    title: Rest of the doctor list unchanged
    type: constraint
    status: known
    statement: "The rest of the doctor list is unchanged."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L26"]
  - id: REQ-8
    title: No API change
    type: constraint
    status: known
    statement: "No API change is made."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L26"]
  - id: REQ-9
    title: No database change
    type: constraint
    status: known
    statement: "No database change is made."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L26"]
  - id: REQ-10
    title: No count when the list request fails
    type: functional
    status: known
    statement: "When the doctor list request fails, the page shows the error and no count."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L25", "runs/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ide-answers.md#a-01"]
  - id: REQ-11
    title: Previous count stays while new results load
    type: functional
    status: known
    statement: "While new results load after a search or filter change, the previous count stays until the new total arrives."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ticket.md#L24", "runs/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ide-answers.md#a-02"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: assumption
    about: REQ-10
    answer: "Yes, confirm"
    requirements: [REQ-10]
  - id: A-02
    kind: assumption
    about: REQ-11
    answer: "Yes, confirm"
    requirements: [REQ-11]
glossary:
  - term: Front-desk staff
    found: true
---
# Requirements review: HMS-41

## Summary
Front-desk staff want to see how many doctors match the current search and filters without paging
through the doctor list. The count goes above the doctor table, reads "1 doctor" or
"<total> doctors", and follows every search or filter change. It copies the style and screen-reader
announcement of the patient list count, and nothing else on the page, in the API or in the database
changes. The main risks are showing the rows of the current page instead of the total on all pages,
and the count differing from the patient list count in style or announcement. The user confirmed
both assumptions, so nothing is open.

## Requirements
- REQ-1 Total above the doctor table (known): Above the doctor table, the page shows the total
  number of doctors that match the current search and filters, on all pages, not only the current one.
- REQ-2 Singular text (known): When the total is 1, the text is "1 doctor".
- REQ-3 Plural text (known): When the total is not 1, the text is "<total> doctors", for example
  "25 doctors" or "0 doctors".
- REQ-4 Count follows search and filters (known): When a search or filter changes the results, the
  count shows the new total.
- REQ-5 Same style as the patient list count (known): The count uses the same style as the count on
  the patient list.
- REQ-6 Same screen-reader announcement as the patient list count (known): The count uses the same
  screen-reader announcement as the count on the patient list.
- REQ-7 Rest of the doctor list unchanged (known): The rest of the doctor list is unchanged.
- REQ-8 No API change (known): No API change is made.
- REQ-9 No database change (known): No database change is made.
- REQ-10 No count when the list request fails (known): When the doctor list request fails, the page
  shows the error and no count.
- REQ-11 Previous count stays while new results load (known): While new results load after a search
  or filter change, the previous count stays until the new total arrives.

## Known
- REQ-1: acceptance criterion 1 of the ticket.
- REQ-2, REQ-3: acceptance criterion 2 of the ticket, split by total.
- REQ-4: acceptance criterion 3 of the ticket.
- REQ-5, REQ-6: acceptance criterion 4 of the ticket, split into style and announcement.
- REQ-7, REQ-8, REQ-9: acceptance criterion 5 of the ticket, split into page, API and database.
- REQ-10: confirmed by the user (runs/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ide-answers.md#a-01).
- REQ-11: confirmed by the user (runs/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ide-answers.md#a-02).

## Assumed
None

## Unknown
None

## Open questions
None open.

Answered in the IDE:
- A-01 (REQ-10): when the doctor list request fails, does the page show the error and no count?
  Answer: "Yes, confirm", by eng-dbe4. Decided REQ-10. No mismatch with the ticket or baseline.
- A-02 (REQ-11): while new results load after a search or filter change, does the previous count
  stay until the new total arrives? Answer: "Yes, confirm", by eng-dbe4. Decided REQ-11. No mismatch
  with the ticket or baseline.

## Out of scope
None. Every ask in the ticket is a requirement.
