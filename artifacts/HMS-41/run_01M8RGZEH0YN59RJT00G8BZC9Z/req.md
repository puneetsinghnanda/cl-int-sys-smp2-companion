---
schema: intent.v1
run_id: run_01M8RGZEH0YN59RJT00G8BZC9Z
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md
    sha256: 693c451ecb55a38634020e8724b840fcb159123a39c10d67041cd16bdd93d13f
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The patient list count paragraph uses the `className=\"muted\"` style."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C2
    text: "The patient list count is announced to screen readers with `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C3
    text: "The patient list count prints `'1 patient'` for a total of 1 and the total plus patients otherwise."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C4
    text: "The patient list renders its count only inside the `list.data &&` block, so not while first loading or on error."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L51"]
  - id: C5
    text: "The doctor list already receives the matching total and passes `list.data.total` to its pagination."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]
  - id: C6
    text: "The doctor list renders its `<table>` directly after the loaded-data check, with no count above it today."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L65"]
  - id: C7
    text: "The doctor list loads its rows with `doctorsWithToday`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]
  - id: C8
    text: "The doctor list call returns a `Page<DoctorListRow>`."
    cites: ["sample-system:web/src/api/client.ts#L61"]
  - id: C9
    text: "List responses carry a `total` alongside items, page and page_size."
    cites: ["context/conventions.md#lists"]
  - id: C10
    text: "The doctor list filters include `specializationId`, department, status and a name or code search."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L22"]
  - id: C11
    text: "Front-desk staff are users who in the MVP act as `staff`."
    cites: ["context/glossary.md#front-desk-staff"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Total of matching doctors above the table
    type: functional
    status: known
    statement: "Above the doctor table, the page shows the total number of doctors that match the current search and filters, counted over `all pages`, not only the current one."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L20-L21"]
  - id: REQ-2
    title: Singular wording
    type: functional
    status: known
    statement: "When the total is 1, the text is `1 doctor`."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L22"]
  - id: REQ-3
    title: Plural wording, including zero
    type: functional
    status: known
    statement: "For any other total, the text is the total followed by doctors, for example 25 doctors and `0 doctors`."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L22-L23"]
  - id: REQ-4
    title: Count follows search and filter changes
    type: functional
    status: known
    statement: "When a search or filter changes the results, the count shows the `new total`."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L24"]
  - id: REQ-5
    title: Same visual style as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same `style` as the count on the patient list."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L25", "sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: REQ-6
    title: Same screen-reader announcement as the patient list count
    type: non-functional
    status: known
    statement: "The count uses the same `screen-reader announcement` as the count on the patient list."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L25"]
  - id: REQ-7
    title: Rest of the doctor list unchanged
    type: constraint
    status: known
    statement: "Apart from the count, the doctor list stays `unchanged`."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L26"]
  - id: REQ-8
    title: No API change
    type: constraint
    status: known
    statement: "No `API` change is made."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L26"]
  - id: REQ-9
    title: No database change
    type: constraint
    status: known
    statement: "No `database` change is made."
    cites: ["artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/ticket.md#L26"]
  - id: REQ-10
    title: Count shown only once the list has loaded
    type: functional
    status: known
    statement: "The count appears only when the doctor list response is available (the `list.data` branch), not during the first load and not when loading fails, as on the patient list."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L51", "runs/run_01M8RGZEH0YN59RJT00G8BZC9Z/ide-answers.md#a-01"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: assumption
    about: REQ-10
    answer: "Yes, confirm"
    requirements: [REQ-10]
glossary:
  - term: Front-desk staff
    found: true
  - term: Inactive
    found: true
---
# Requirements review: HMS-41

## Summary
HMS-41 asks for a count of matching doctors above the doctor table, worded "1 doctor" or "<total> doctors" and computed over all pages, mirroring the existing patient list count (LIVE-1). The list response already carries `total` (C5, C8, C9), so no API or database change is needed, which matches the ticket's constraint. The main risk is drifting from the patient list: the style (`muted`) and the `aria-live="polite"` announcement must match it exactly (C1, C2). When the count appears during loading and error states was not in the ticket; the user confirmed it follows the patient list (A-01).

## Requirements
- REQ-1 Total of matching doctors above the table (known): shows the total of doctors matching current search and filters, over all pages.
- REQ-2 Singular wording (known): total 1 shows "1 doctor".
- REQ-3 Plural wording, including zero (known): any other total shows "<total> doctors", e.g. "25 doctors", "0 doctors".
- REQ-4 Count follows search and filter changes (known): shows the new total when search or filters change the results.
- REQ-5 Same visual style as the patient list count (known).
- REQ-6 Same screen-reader announcement as the patient list count (known).
- REQ-7 Rest of the doctor list unchanged (known).
- REQ-8 No API change (known).
- REQ-9 No database change (known).
- REQ-10 Count shown only once the list has loaded (known): not during the first load, not on load failure.

## Known
- REQ-1: ticket acceptance criterion 1 (ticket.md#L20-L21).
- REQ-2, REQ-3: ticket acceptance criterion 2 (ticket.md#L22-L23).
- REQ-4: ticket acceptance criterion 3 (ticket.md#L24).
- REQ-5, REQ-6: ticket acceptance criterion 4 (ticket.md#L25); the patient list count uses `muted` and `aria-live="polite"` (C1, C2).
- REQ-7, REQ-8, REQ-9: ticket acceptance criterion 5 (ticket.md#L26).
- REQ-10: assumption from the patient list (C4), confirmed by the user (A-01).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (assumption on REQ-10): "Does the doctor count appear only once the list has loaded, not during the first load or on error, like the patient list?" Answer: "Yes, confirm". Answered by eng-3fd6. Decided REQ-10. No mismatch with the ticket or baseline.

## Out of scope
- Changing the doctor list's paging, sorting, filters or columns: excluded by REQ-7 (ticket.md#L26).
- Any change to the doctors API or the database: excluded by REQ-8 and REQ-9.
- Counts on other lists (appointments, references): the ticket asks only for the doctor list.
