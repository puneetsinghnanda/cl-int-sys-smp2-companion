---
schema: intent.v1
run_id: run_01M8VCF14RW016D4BGFNMFWNYP
step: req
attempt: 1
skill: requirement-review@1.7.0
inputs:
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md
    sha256: 948293ac21db7007d097641a314b3a46e211a4c9baf47a5e77107eacbd3c5f67
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The doctor list today already has a `Today` column (HMS-6) as its last column, which the ticket's column list does not mention."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L74"]
  - id: C2
    text: "The doctor list keeps its filters in the page address through `useSearchParams`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L16"]
  - id: C3
    text: "The doctor list API validates the status filter against `RECORD_STATUSES`, so a bad filter value is a validation error."
    cites: ["sample-system:api/src/services/doctorService.ts#L42"]
  - id: C4
    text: "The doctor list page shows a failed list request with `ErrorBanner`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]
  - id: C5
    text: "The doctor list's paging is computed from the list response `total`; at the pinned commit the page has no count line above the list (that comes from HMS-41, not yet merged)."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]
  - id: C6
    text: "The web app's weekday names are full names, held in `WEEKDAYS`."
    cites: ["sample-system:web/src/lib/format.ts#L3"]
  - id: C7
    text: "An availability block's weekday is in `hospital local time`."
    cites: ["context/glossary.md#availability-block"]
  - id: C8
    text: "Availability blocks are stored with `weekday 1 = Monday`."
    cites: ["context/data-model.md#doctors"]
  - id: C9
    text: "Lists show `20 per page`."
    cites: ["context/conventions.md#lists"]
  - id: C10
    text: "The doctor list is PRD `DOC-2`; weekly availability is shown only on the doctor page `DOC-3`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L17-L19"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Works on column lists the doctor's weekdays
    type: functional
    status: known
    statement: "The doctor list shows a column `Works on` with the weekdays on which the doctor has at least one availability block."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L23-L24"]
  - id: REQ-2
    title: Weekdays shown as short names
    type: functional
    status: known
    statement: "The `Works on` column shows each weekday as a short name (Mon, Tue, Wed, Thu, Fri, Sat, Sun)."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L23-L24"]
  - id: REQ-3
    title: Weekdays in Monday-first order
    type: functional
    status: known
    statement: "The `Works on` column lists the weekdays in the order `Mon, Tue, Wed, Thu, Fri, Sat, Sun`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L24"]
  - id: REQ-4
    title: Weekdays separated by commas
    type: functional
    status: known
    statement: "The weekdays in the `Works on` column are separated by commas, for example `Mon, Wed, Sat`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L24-L25"]
  - id: REQ-5
    title: No availability text
    type: functional
    status: known
    statement: "A doctor with no availability blocks shows `No availability` in the Works on column."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L26"]
  - id: REQ-6
    title: Position of the Works on column
    type: functional
    status: known
    statement: "The Works on column sits after the Status column and before the `Today` column."
    cites: ["runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-01", "sample-system:web/src/pages/DoctorsPage.tsx#L73-L74"]
  - id: REQ-7
    title: Works on filter defaults to Any day
    type: functional
    status: known
    statement: "The filters have a new Works on choice whose default is `Any day`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L27"]
  - id: REQ-8
    title: Works on filter offers each weekday
    type: functional
    status: known
    statement: "Besides Any day, the Works on filter offers exactly one weekday at a time, from Monday to `Sunday`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L27-L28"]
  - id: REQ-9
    title: Filter weekday choices use full names
    type: functional
    status: known
    statement: "The Works on filter labels its weekday choices with full names (Monday to Sunday), as in `WEEKDAYS`."
    cites: ["sample-system:web/src/lib/format.ts#L3", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-03"]
  - id: REQ-10
    title: Weekday filter lists only doctors working that day
    type: functional
    status: known
    statement: "Choosing a weekday lists only the doctors who have at least one `availability block` on that weekday."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L28-L29"]
  - id: REQ-11
    title: Works on combines with search
    type: functional
    status: known
    statement: "The Works on filter combines with the `search`: both narrow the list together."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L30"]
  - id: REQ-12
    title: Works on combines with the department filter
    type: functional
    status: known
    statement: "The Works on filter combines with the `department` filter."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L30"]
  - id: REQ-13
    title: Works on combines with the specialization filter
    type: functional
    status: known
    statement: "The Works on filter combines with the `specialization` filter."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L30"]
  - id: REQ-14
    title: Works on combines with the status filter
    type: functional
    status: known
    statement: "The Works on filter combines with the `status` filter."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L30"]
  - id: REQ-15
    title: Filtered list stays sorted by name
    type: functional
    status: known
    statement: "With the Works on filter set, the list stays `sorted by name`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L31"]
  - id: REQ-16
    title: Filtered list keeps 20 per page
    type: functional
    status: known
    statement: "With the Works on filter set, the list shows `20 per page`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L31", "context/conventions.md#lists"]
  - id: REQ-17
    title: Page count reflects the filter
    type: functional
    status: known
    statement: "The `page count` reflects the Works on filter."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L31-L32"]
  - id: REQ-18
    title: Doctor count line reflects the filter
    type: functional
    status: known
    statement: "Where the doctor list shows the HMS-41 count line (not in the pinned code), it counts only the doctors that match the Works on filter as well as the search and other filters, from the list `total`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92", "runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-04"]
  - id: REQ-19
    title: Weekday kept in the page address
    type: functional
    status: known
    statement: "Like the other filters, the chosen weekday is kept in the `page address`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L33"]
  - id: REQ-20
    title: Going back shows the same filtered list
    type: functional
    status: known
    statement: "`going back` to the doctor list shows the same list filtered by the chosen weekday."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L33-L34"]
  - id: REQ-21
    title: Copied link shows the same filtered list
    type: functional
    status: known
    statement: "Opening a `copied link` of the doctor list shows the same list filtered by the chosen weekday."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L34"]
  - id: REQ-22
    title: Inactive doctors show their weekdays
    type: functional
    status: known
    statement: "`Inactive doctors` show their weekdays in the Works on column too."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L35"]
  - id: REQ-23
    title: Status filter unchanged
    type: constraint
    status: known
    statement: "The `status filter works as before`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L35"]
  - id: REQ-24
    title: Rest of the doctor list unchanged
    type: constraint
    status: known
    statement: "The rest of the doctor list is `unchanged`, including the `Today` column."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/ticket.md#L36", "sample-system:web/src/pages/DoctorsPage.tsx#L74"]
  - id: REQ-25
    title: API rejects a weekday value that is not a weekday
    type: functional
    status: known
    statement: "A Works on value that is not a weekday gets a validation error from the doctor list API, as a bad `status` value does today."
    cites: ["runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-02", "sample-system:api/src/services/doctorService.ts#L42"]
  - id: REQ-26
    title: Page shows the error for a bad weekday in the address
    type: functional
    status: known
    statement: "When the page address holds a Works on value that is not a weekday, the doctor list page shows the error in the `ErrorBanner`, like other filters."
    cites: ["runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-02", "sample-system:web/src/pages/DoctorsPage.tsx#L61"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "After Status, before Today (proposed default)"
    requirements: [REQ-6]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Error, like other filters (proposed default)"
    requirements: [REQ-25, REQ-26]
  - id: A-03
    kind: assumption
    about: REQ-9
    answer: "Yes, confirm"
    requirements: [REQ-9]
  - id: A-04
    kind: assumption
    about: REQ-18
    answer: "Yes, confirm"
    requirements: [REQ-18]
glossary:
  - {term: Availability block, found: true}
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
---
# Requirements review: HMS-28

## Summary
HMS-28 asks for a "Works on" column on the doctor list (PRD DOC-2) with the weekdays on which each
doctor has at least one availability block, and a "Works on" filter that lists only the doctors
working on a chosen weekday. The filter must combine with search and the existing filters, keep the
name order and 20-per-page paging, and live in the page address. The main risks were where the new
column goes next to the existing `Today` column (HMS-6) and how to handle a weekday value in the
address that is not a weekday; both were settled in the IDE. The HMS-41 count line that REQ-18
refers to is not in the pinned code, so REQ-18 applies only once that change is on main.

## Requirements
- REQ-1 Works on column lists the doctor's weekdays (known): the list shows a `Works on` column with each weekday that has at least one availability block.
- REQ-2 Weekdays shown as short names (known): Mon, Tue, Wed, Thu, Fri, Sat, Sun.
- REQ-3 Weekdays in Monday-first order (known): order `Mon, Tue, Wed, Thu, Fri, Sat, Sun`.
- REQ-4 Weekdays separated by commas (known): for example `Mon, Wed, Sat`.
- REQ-5 No availability text (known): a doctor with no blocks shows `No availability`.
- REQ-6 Position of the Works on column (known): after Status, before `Today`.
- REQ-7 Works on filter defaults to Any day (known): new filter, default `Any day`.
- REQ-8 Works on filter offers each weekday (known): one weekday at a time, Monday to `Sunday`.
- REQ-9 Filter weekday choices use full names (known): Monday to Sunday, as in `WEEKDAYS`.
- REQ-10 Weekday filter lists only doctors working that day (known): at least one `availability block` on that weekday.
- REQ-11 Works on combines with search (known).
- REQ-12 Works on combines with the department filter (known).
- REQ-13 Works on combines with the specialization filter (known).
- REQ-14 Works on combines with the status filter (known).
- REQ-15 Filtered list stays sorted by name (known).
- REQ-16 Filtered list keeps 20 per page (known).
- REQ-17 Page count reflects the filter (known).
- REQ-18 Doctor count line reflects the filter (known): where the HMS-41 count line exists (not in the pinned code), it counts only matching doctors, from the list `total`.
- REQ-19 Weekday kept in the page address (known).
- REQ-20 Going back shows the same filtered list (known).
- REQ-21 Copied link shows the same filtered list (known).
- REQ-22 Inactive doctors show their weekdays (known).
- REQ-23 Status filter unchanged (known).
- REQ-24 Rest of the doctor list unchanged (known): includes the `Today` column.
- REQ-25 API rejects a weekday value that is not a weekday (known): validation error, as for a bad `status`.
- REQ-26 Page shows the error for a bad weekday in the address (known): shown in the `ErrorBanner`.

## Known
- REQ-1 to REQ-5: ticket acceptance criteria 1 and 2 (ticket.md#L23-L26).
- REQ-6: decided in the IDE (A-01); the `Today` column is in the list today (C1).
- REQ-7, REQ-8, REQ-10: ticket acceptance criterion 3 (ticket.md#L27-L29).
- REQ-9: assumption confirmed in the IDE (A-03); full names follow `WEEKDAYS` (C6).
- REQ-11 to REQ-17: ticket acceptance criterion 4 (ticket.md#L30-L32); 20 per page matches the lists convention (C9).
- REQ-18: assumption confirmed in the IDE (A-04). At the pinned commit, paging uses the list `total` (C5); the count line itself comes from HMS-41, which is not yet merged.
- REQ-19 to REQ-21: ticket acceptance criterion 5 (ticket.md#L33-L34); filters already live in the address (C2).
- REQ-22, REQ-23: ticket acceptance criterion 6 (ticket.md#L35).
- REQ-24: ticket acceptance criterion 7 (ticket.md#L36).
- REQ-25, REQ-26: decided in the IDE (A-02); a bad `status` value is already a validation error (C3) shown in the `ErrorBanner` (C4).

Supporting facts: weekdays are counted in `hospital local time` (C7), and stored weekdays use `weekday 1 = Monday` (C8).

## Assumed
None. The user confirmed every assumption (A-03, A-04).

## Unknown
None. Every question was answered (A-01, A-02).

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): Where should the Works on column go? → "After Status, before Today (proposed default)". Decides REQ-6. No mismatch with the ticket or baseline.
- A-02 (Q-02, answered by eng-3fd6): What happens to a Works on value in the address that is not a weekday? → "Error, like other filters (proposed default)". Decides REQ-25, REQ-26. No mismatch.
- A-03 (REQ-9, answered by eng-3fd6): Do the filter's weekday choices use full names? → "Yes, confirm". Decides REQ-9. No mismatch.
- A-04 (REQ-18, answered by eng-3fd6): Does the doctor count line reflect the Works on filter? → "Yes, confirm". Decides REQ-18. No mismatch.

## Out of scope
- Showing availability times (start and end) on the list: the ticket asks only for weekdays (ticket.md#L23-L24).
- Changing the doctor page (DOC-3) or how availability is edited: not asked.
- Filtering by more than one weekday at once: the ticket allows one weekday (ticket.md#L27-L28).
