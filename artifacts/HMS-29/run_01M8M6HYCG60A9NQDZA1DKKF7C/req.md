---
schema: intent.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
step: req
attempt: 1
skill: requirement-review@1.5.0
inputs:
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md
    sha256: 1d999566d73b47d1108f4129bb8bf74498de1bd7e934af22d1ba4c5e092a711a
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The Settings page is the web route `/settings`."
    cites: ["context/generated/api-inventory.json#ui:/settings"]
  - id: C2
    text: "The doctor list is the web route `/doctors`."
    cites: ["context/generated/api-inventory.json#ui:/doctors"]
  - id: C3
    text: "The doctor list reads its department filter from the URL parameter `departmentId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L21"]
  - id: C4
    text: "The doctor list reads its specialization filter from the URL parameter `specializationId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L22"]
  - id: C5
    text: "The doctor list's status filter has an empty option labelled `Any status`, used when no status parameter is set."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L56"]
  - id: C6
    text: "The doctor list shows `20 per page` (DOC-2)."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L12"]
  - id: C7
    text: "The Settings count `doctor_count` counts every doctor that uses the entry, with no filter on doctor status."
    cites: ["sample-system:api/src/repositories/referenceRepo.ts#L24"]
  - id: C8
    text: "The doctor list loads its Department and Specialization filter options with `api.references`, so Inactive entries are among the options."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L27"]
  - id: C9
    text: "An entry used by any doctor cannot be deleted (`REF-2`)."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L18-L19"]
  - id: C10
    text: "Departments and specializations are `short lists staff maintain`."
    cites: ["context/data-model.md#reference-lists"]
  - id: C11
    text: "Each doctor row references its department through `department_id`."
    cites: ["context/generated/db-schema.json#column:doctor.department_id"]
  - id: C12
    text: "Each doctor row references its specialization through `specialization_id`."
    cites: ["context/generated/db-schema.json#column:doctor.specialization_id"]
  - id: C13
    text: "The Settings page lists are rendered by `RefList` in the pinned code."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:RefList"]
  - id: C14
    text: "An `Inactive` department or specialization is kept for history but not offered for new use."
    cites: ["context/glossary.md#inactive"]
  - id: C15
    text: "Front-desk staff act as `staff` in the MVP."
    cites: ["context/glossary.md#front-desk-staff"]
  - id: C16
    text: "A dashboard tile already follows the count-links-to-its-list pattern: `selecting it opens the list` behind the count."
    cites: ["context/glossary.md#tile"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Department count links to the doctor list filtered to that department
    type: functional
    status: known
    statement: "On the Settings page, the number in the Doctors column of a `department` is a link to the doctor list filtered to that department (see C3)."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L23-L24"
      - "runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/ide-answers.md#a-03"
  - id: REQ-2
    title: Specialization count links to the doctor list filtered to that specialization
    type: functional
    status: known
    statement: "On the Settings page, the number in the Doctors column of a `specialization` is a link to the doctor list filtered to that specialization (see C4)."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L24-L25"
      - "runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/ide-answers.md#a-03"
  - id: REQ-3
    title: Linked doctor list leaves the status filter at Any status
    type: functional
    status: known
    statement: "The link sets no status filter, so the linked doctor list shows doctors of any status with the status filter at `Any status`."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L26-L27"
  - id: REQ-4
    title: Linked doctor list total equals the Settings count
    type: functional
    status: known
    statement: "The linked doctor list shows the `same number` of doctors as the Settings count, as its total across all pages; the list keeps its existing paging."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L26-L27"
      - "runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/ide-answers.md#a-01"
  - id: REQ-5
    title: A count of 0 is plain text
    type: functional
    status: known
    statement: "A Doctors count of 0 is shown as `plain text`, not a link."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L28"
  - id: REQ-6
    title: Link works the same for Active and Inactive entries
    type: functional
    status: known
    statement: "The count link behaves the same for Active and `Inactive` departments and specializations."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L29"
  - id: REQ-7
    title: Link accessible name says what it opens
    type: non-functional
    status: known
    statement: "The link's accessible name is \"<count> doctors in <entry name>\" for departments and specializations alike, with \"doctor\" when the count is 1, for example `3 doctors in Cardiology` and \"1 doctor in Cardiology\"."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L30"
      - "runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/ide-answers.md#a-02"
  - id: REQ-8
    title: Rest of the Settings page is unchanged
    type: constraint
    status: known
    statement: "Apart from the Doctors count link, the Settings page is `unchanged`."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L31"
  - id: REQ-9
    title: Doctor list is unchanged
    type: constraint
    status: known
    statement: "The doctor list is `unchanged`; the link uses its existing filters."
    cites:
      - "artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/ticket.md#L31"
unknowns: []
questions: []
answers:
  - id: A-01
    kind: assumption
    about: REQ-4
    answer: "Yes, confirm"
    requirements: [REQ-4]
  - id: A-02
    kind: assumption
    about: REQ-7
    answer: "Yes, confirm"
    requirements: [REQ-7]
  - id: A-03
    kind: question
    about: Q-01
    answer: "Use data model"
    requirements: [REQ-1, REQ-2]
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
  - {term: Department, found: false}
  - {term: Specialization, found: false}
  - {term: Settings page, found: false}
  - {term: Doctor list, found: false}
---
# Requirements review: HMS-29

## Summary
HMS-29 turns the Doctors count on the Settings page (`/settings`, C1) into a link to the doctor list (`/doctors`, C2), filtered to the department or specialization, so front-desk staff can see who is affected before renaming an entry or setting it Inactive. The doctor list already supports both filters through URL parameters (C3, C4), and the Settings count already counts doctors of any status (C7), so leaving the status filter at "Any status" (C5) keeps the two numbers equal. Risks are small: the list shows 20 per page (C6), so "same number" means the list's total across pages, which A-01 confirmed. Inactive entries are among the doctor list's filter options (C8), so the link works for them too. Default: the link navigates in the same tab, as a dashboard tile does (C16). Trade-off: staff use Back to return to Settings, and no new-tab behaviour is added.

## Requirements
- REQ-1 Department count links to the doctor list filtered to that department (known): a department's Doctors number links to the doctor list filtered by `departmentId`.
- REQ-2 Specialization count links to the doctor list filtered to that specialization (known): a specialization's Doctors number links to the doctor list filtered by `specializationId`.
- REQ-3 Linked doctor list leaves the status filter at Any status (known): the link sets no status filter.
- REQ-4 Linked doctor list total equals the Settings count (known): the total across all pages equals the count; paging is unchanged.
- REQ-5 A count of 0 is plain text (known): 0 is not a link.
- REQ-6 Link works the same for Active and Inactive entries (known).
- REQ-7 Link accessible name says what it opens (known): "<count> doctors in <entry name>", "1 doctor in <entry name>" for a count of 1.
- REQ-8 Rest of the Settings page is unchanged (known, constraint).
- REQ-9 Doctor list is unchanged (known, constraint): the link uses its existing filters.

## Known
- REQ-1: ticket acceptance criterion 1; the `departmentId` filter exists (C3); terms per A-03.
- REQ-2: ticket acceptance criterion 1; the `specializationId` filter exists (C4); terms per A-03.
- REQ-3: ticket acceptance criterion 2; "Any status" is the doctor list's no-filter option (C5).
- REQ-4: ticket acceptance criterion 2, read as the total across pages; confirmed in A-01.
- REQ-5: ticket acceptance criterion 3.
- REQ-6: ticket acceptance criterion 4; Inactive entries are filter options (C8).
- REQ-7: ticket acceptance criterion 5; wording pattern confirmed in A-02.
- REQ-8: ticket acceptance criterion 6.
- REQ-9: ticket acceptance criterion 6.

## Assumed
None. The user confirmed both assumptions (A-01, A-02).

## Unknown
None. The glossary question was answered (A-03).

## Open questions
None open.

Answered in the IDE:
- A-01 (assumption on REQ-4, answered by the user in the IDE): "the linked doctor list shows the same number of doctors" means the list's total across all pages equals the Settings count. Answer: "Yes, confirm". Decides REQ-4. No mismatch.
- A-02 (assumption on REQ-7, answered by the user in the IDE): accessible name "<count> doctors in <entry name>" for both kinds, with "doctor" when the count is 1. Answer: "Yes, confirm". Decides REQ-7. No mismatch.
- A-03 (Q-01, answered by the user in the IDE): how to treat Department, Specialization, Settings page and doctor list, which the glossary lacks. Answer: "Use data model". Use the data-model reference-lists wording (C10) for now; the tech lead adds glossary entries later. Decides REQ-1, REQ-2. No mismatch.

## Out of scope
- Changing the delete rule (`REF-2`, C9), renaming, or the Active/Inactive actions. The ticket only adds the link.
- Adding glossary entries for Department, Specialization, Settings page and doctor list. This is left to the tech lead (A-03).
- The product repo checkout on disk is ahead of the pinned SHA. Its `web/src/pages/SettingsPage.tsx` already contains code labelled HMS-29 that the pack at 7681f87 does not have (C13 places `RefList` at a different line). That code was not used as evidence. Design and implement should start from the pinned SHA, or confirm which base is intended.
