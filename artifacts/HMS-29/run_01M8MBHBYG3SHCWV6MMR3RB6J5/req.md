---
schema: intent.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
step: req
attempt: 1
skill: requirement-review@1.5.0
inputs:
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md
    sha256: 2c9e0b2a435de57ba8092340938f119a5fde26e0752de3972e6c347af6873969
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The Settings page lists departments and specializations with `the number of doctors` who use them."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L17-L18"]
  - id: C2
    text: "An entry used by any doctor `cannot be` deleted."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L18-L19"]
  - id: C3
    text: "Today the count is `plain text` and staff set the doctor list filter by hand."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L19-L20"]
  - id: C4
    text: "Front-desk staff act as `staff` in the MVP."
    cites: ["context/glossary.md#front-desk-staff"]
  - id: C5
    text: "An `Inactive` department or specialization is kept for history but not offered for new use."
    cites: ["context/glossary.md#inactive"]
  - id: C6
    text: "Staff manage `doctors`, patients and appointments end to end."
    cites: ["context/intent-baseline.md#goals"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Department count links to the filtered doctor list
    type: functional
    status: known
    statement: "On the Settings page, the number in the Doctors column of a department is a link to the doctor list filtered to that department."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L23-L24", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-03"]
  - id: REQ-2
    title: Specialization count links to the filtered doctor list
    type: functional
    status: known
    statement: "On the Settings page, the number in the Doctors column of a specialization is a link to the doctor list filtered to that specialization."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L23-L25", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-03"]
  - id: REQ-3
    title: Linked list leaves the status filter at Any status
    type: functional
    status: known
    statement: "The linked doctor list opens with the status filter left at \"Any status\", so it shows doctors of any status."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L26-L27"]
  - id: REQ-4
    title: Linked list total matches the Settings count
    type: functional
    status: known
    statement: "The linked doctor list shows the same number of doctors as the Settings page count for that entry."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L26"]
  - id: REQ-5
    title: Zero count stays plain text
    type: functional
    status: known
    statement: "A count of 0 is shown as plain text, not a link."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L28"]
  - id: REQ-6
    title: Same link for Active and Inactive entries
    type: functional
    status: known
    statement: "The count link works the same for Active and Inactive departments and specializations."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L29"]
  - id: REQ-7
    title: Accessible name says what the link opens
    type: non-functional
    status: known
    statement: "The link's accessible name says what it opens: the number of doctors and the entry name, for example \"3 doctors in Cardiology\"."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L30"]
  - id: REQ-8
    title: Singular accessible name for one doctor
    type: non-functional
    status: known
    statement: "For a count of 1 the accessible name uses the singular, for example \"1 doctor in Cardiology\"; other counts use the plural \"doctors\"."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L30", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-01"]
  - id: REQ-9
    title: Rest of the Settings page unchanged
    type: constraint
    status: known
    statement: "Apart from the count link, the Settings page is unchanged."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L31"]
  - id: REQ-10
    title: Doctor list unchanged
    type: constraint
    status: known
    statement: "The doctor list is unchanged."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ticket.md#L31"]
  - id: REQ-11
    title: Link opens in the same tab
    type: functional
    status: known
    statement: "The count link opens the doctor list in the same tab, as normal in-app navigation."
    cites: ["runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-02"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: assumption
    about: REQ-8
    answer: "Yes, confirm"
    requirements: [REQ-8]
  - id: A-02
    kind: assumption
    about: REQ-11
    answer: "Yes, confirm"
    requirements: [REQ-11]
  - id: A-03
    kind: question
    about: Q-01
    answer: "Use data-model meaning (proposed default)"
    requirements: [REQ-1, REQ-2]
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
  - {term: Department, found: false}
  - {term: Specialization, found: false}
---
# Requirements review: HMS-29

## Summary
HMS-29 turns the plain-text Doctors count on the Settings page (C1, C3) into a link to the doctor
list, filtered to that department or specialization, so front-desk staff (C4) can see who is
affected before renaming an entry or setting it Inactive (C5). The link must show doctors of any
status so its total matches the Settings count (REQ-3, REQ-4), and a count of 0 stays plain text
(REQ-5). The main risk is accidentally changing the doctor list or the rest of the Settings page
(REQ-9, REQ-10), for example the rule that an entry in use cannot be deleted (C2).

## Requirements
- REQ-1 Department count links to the filtered doctor list (known): a department's Doctors count links to the doctor list filtered to that department.
- REQ-2 Specialization count links to the filtered doctor list (known): a specialization's Doctors count links to the doctor list filtered to that specialization.
- REQ-3 Linked list leaves the status filter at Any status (known): the linked list shows doctors of any status.
- REQ-4 Linked list total matches the Settings count (known): same number of doctors as the Settings count.
- REQ-5 Zero count stays plain text (known): 0 is plain text, not a link.
- REQ-6 Same link for Active and Inactive entries (known).
- REQ-7 Accessible name says what the link opens (known): count and entry name, e.g. "3 doctors in Cardiology".
- REQ-8 Singular accessible name for one doctor (known): "1 doctor in Cardiology".
- REQ-9 Rest of the Settings page unchanged (known).
- REQ-10 Doctor list unchanged (known).
- REQ-11 Link opens in the same tab (known).

## Known
- REQ-1, REQ-2: ticket acceptance criterion 1 (L23-L25); the terms take the data-model meaning (A-03).
- REQ-3, REQ-4: ticket acceptance criterion 2 (L26-L27).
- REQ-5: ticket acceptance criterion 3 (L28).
- REQ-6: ticket acceptance criterion 4 (L29).
- REQ-7: ticket acceptance criterion 5 (L30).
- REQ-8: ticket L30 example, singular for one confirmed by the user (A-01).
- REQ-9, REQ-10: ticket acceptance criterion 6 (L31), split into two testable constraints.
- REQ-11: same-tab navigation like neighbouring in-app links, confirmed by the user (A-02).

## Assumed
None. The user confirmed REQ-8 and REQ-11.

## Unknown
None. Q-01 was answered in the IDE.

## Open questions
None open.

Answered in the IDE:
- A-01: REQ-8, singular "1 doctor in <name>" for a count of 1. Answer: "Yes, confirm" (the user). Decides REQ-8. No mismatch.
- A-02: REQ-11, the link opens in the same tab. Answer: "Yes, confirm" (the user). Decides REQ-11. No mismatch.
- A-03: Q-01, use the data-model meaning of Department and Specialization (context/data-model.md#reference-lists) since the glossary lacks them. Answer: "Use data-model meaning (proposed default)" (the user). Decides REQ-1, REQ-2. No mismatch.

## Out of scope
- Adding Department and Specialization entries to the glossary: a context-pack change for the tech lead, not part of this ticket.
- Any change to the API, the count definition or the doctor list filters: not asked (REQ-10); how the link carries the filter is for design.
- The ticket's background lines (L17-L20) restate current behaviour (PRD REF-1 to REF-4, DOC-2); they are context, not new asks.
