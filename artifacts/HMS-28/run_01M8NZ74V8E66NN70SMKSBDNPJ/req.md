---
schema: intent.v1
run_id: run_01M8NZ74V8E66NN70SMKSBDNPJ
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md
    sha256: df24581532ab8e790f9b290c7f8b25d58a06032311c8cd15ec2b8557687987cb
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "PRD DOC-2 lists doctors `20 per page`, sorted by name, filtered by department, specialization and status."
    cites: ["sample-system:docs/PRD.md#L74"]
  - id: C2
    text: "PRD DOC-3 shows a doctor's `weekly availability` on the doctor's own page only."
    cites: ["sample-system:docs/PRD.md#L75"]
  - id: C3
    text: "Availability blocks store the weekday as a number constrained by `weekday BETWEEN 1 AND 7`."
    cites: ["sample-system:db/migrations/20261016T090100__create_doctors.sql#L25"]
  - id: C4
    text: "The weekday numbering is ISO: `1 = Monday` up to 7 = Sunday."
    cites: ["sample-system:db/migrations/20261016T090100__create_doctors.sql#L21"]
  - id: C5
    text: "The doctor list today already ends with a `Today` column (HMS-6), after Status."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L74"]
  - id: C6
    text: "The doctor list keeps its filters in the page address through `useSearchParams`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L16"]
  - id: C7
    text: "Changing any filter returns the list to the first page: `next.delete('page')`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]
  - id: C8
    text: "The doctor list API checks the status filter against `RECORD_STATUSES` and rejects other values."
    cites: ["sample-system:api/src/services/doctorService.ts#L42"]
  - id: C9
    text: "A rejected list filter value answers with the message `must be one of` the allowed values."
    cites: ["sample-system:api/src/lib/validate.ts#L65"]
  - id: C10
    text: "The list page size comes from configuration, `pageSize`, not from the page."
    cites: ["sample-system:api/src/services/doctorService.ts#L45"]
  - id: C11
    text: "The web app has full weekday names in `WEEKDAYS` (Monday to Sunday) but no short names."
    cites: ["sample-system:web/src/lib/format.ts#L3"]
  - id: C12
    text: "The doctor page prints each availability block with `weekdayName`."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L95"]
  - id: C13
    text: "An availability block's weekday and times are in `hospital local time`."
    cites: ["context/glossary.md#availability-block"]
  - id: C14
    text: "In the MVP every user, front-desk staff included, acts as `staff`."
    cites: ["context/glossary.md#front-desk-staff"]
  - id: C15
    text: "An Inactive doctor is `kept for history` but not offered for new use."
    cites: ["context/glossary.md#inactive"]
  - id: C16
    text: "The system goal is that `Staff manage doctors`, patients and appointments end to end."
    cites: ["context/intent-baseline.md#goals"]
  - id: C17
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C18
    text: "The doctor list is served by `api/src/routes/doctors.ts` (GET /api/doctors)."
    cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Works on column
    type: functional
    status: known
    statement: "The doctor list shows a column `Works on` with the weekdays on which the doctor has at least one availability block."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L23"]
  - id: REQ-2
    title: Weekday short names in fixed order
    type: functional
    status: known
    statement: "The weekdays in the column are short names in the order `Mon, Tue, Wed, Thu, Fri, Sat, Sun`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L24"]
  - id: REQ-3
    title: Weekdays separated by commas
    type: functional
    status: known
    statement: "The weekdays are separated by commas, for example `Mon, Wed, Sat`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L25"]
  - id: REQ-4
    title: No availability text
    type: functional
    status: known
    statement: "A doctor with no availability blocks shows `No availability` in the Works on column."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L26"]
  - id: REQ-5
    title: Column position
    type: functional
    status: known
    statement: "The Works on column is placed `After Status`, between the Status and Today columns."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-02", "artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L23"]
  - id: REQ-6
    title: Works on filter with Any day default
    type: functional
    status: known
    statement: "The filters have a new Works on choice whose default is `Any day`, which does not restrict the list."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L27"]
  - id: REQ-7
    title: Filter offers each weekday
    type: functional
    status: known
    statement: "Besides Any day, the Works on choice offers exactly one weekday at a time, `Monday` to Sunday."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L27"]
  - id: REQ-8
    title: Weekday filter result
    type: functional
    status: known
    statement: "Choosing a weekday `lists only the doctors` who have at least one availability block on that weekday."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L28"]
  - id: REQ-9
    title: Weekday is the block's local weekday
    type: constraint
    status: known
    statement: "The weekday of a block, for the column and the filter, is the block's own weekday in `hospital local time`."
    cites: ["context/glossary.md#availability-block"]
  - id: REQ-10
    title: Combines with search
    type: functional
    status: known
    statement: "The Works on filter `combines with search` (name or doctor code)."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L30"]
  - id: REQ-11
    title: Combines with the other filters
    type: functional
    status: known
    statement: "The Works on filter combines with the `department, specialization and status` filters."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L30"]
  - id: REQ-12
    title: Sorted by name
    type: functional
    status: known
    statement: "The filtered list stays `sorted by name`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L31"]
  - id: REQ-13
    title: Twenty per page
    type: functional
    status: known
    statement: "The filtered list stays at `20 per page`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L31", "sample-system:docs/PRD.md#L74"]
  - id: REQ-14
    title: Page count reflects the filter
    type: functional
    status: known
    statement: "The `page count` is computed from the doctors that match all chosen filters, Works on included."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L31"]
  - id: REQ-15
    title: Weekday kept in the page address
    type: functional
    status: known
    statement: "Like the other filters, the chosen weekday is kept in the `page address`; Any day leaves it out."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L33"]
  - id: REQ-16
    title: Going back restores the filter
    type: functional
    status: known
    statement: "`going back` in the browser shows the list with the weekday filter it had at that step."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L33"]
  - id: REQ-17
    title: Copied link restores the filter
    type: functional
    status: known
    statement: "Opening a `copied link` of the doctor list shows the same weekday-filtered list."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L34"]
  - id: REQ-18
    title: Invalid weekday in the address
    type: functional
    status: known
    statement: "A weekday value in the page address that is not a valid weekday is rejected like the other list filters: `Show error` (the API answers 'must be one of ...' and the page shows its error banner)."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01", "artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L33", "sample-system:api/src/lib/validate.ts#L65"]
  - id: REQ-19
    title: Inactive doctors show weekdays
    type: functional
    status: known
    statement: "`Inactive doctors` show their weekdays in the Works on column too."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L35"]
  - id: REQ-20
    title: Status filter unchanged
    type: constraint
    status: known
    statement: "The `status filter works as before`; Works on does not hide Inactive doctors by itself."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L35"]
  - id: REQ-21
    title: Rest of the list unchanged
    type: constraint
    status: known
    statement: "The rest of the doctor list is `unchanged`, including its existing columns (Today among them), search and filters."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/ticket.md#L36"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Show error (proposed default)"
    requirements: [REQ-18]
  - id: A-02
    kind: question
    about: Q-02
    answer: "After Status (proposed default)"
    requirements: [REQ-5]
glossary:
  - {term: Availability block, found: true}
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
---
# Requirements review: HMS-28

## Summary
HMS-28 asks the doctor list (PRD DOC-2) to show, for each doctor, the weekdays on which they have
at least one availability block, and to filter the list by one weekday, so front-desk staff no
longer open each doctor page (DOC-3) to find who works on a given day. The ticket is precise about
labels, format, ordering, filter combination, paging and the page address. Two gaps were decided
in the IDE: an invalid weekday in the address shows an error like the other filters (A-01), and the
new column sits after Status, before Today (A-02). The main risks are paging (the filter must apply
before the page is cut, or page counts go wrong), weekday numbering (stored 1 = Monday to
7 = Sunday, C3, C4) and leaving the HMS-6 Today column untouched (C5).

## Requirements
- REQ-1 Works on column (known): the list shows a "Works on" column with the weekdays that have at least one availability block.
- REQ-2 Weekday short names in fixed order (known): short names, order Mon, Tue, Wed, Thu, Fri, Sat, Sun.
- REQ-3 Weekdays separated by commas (known): for example "Mon, Wed, Sat".
- REQ-4 No availability text (known): a doctor with no blocks shows "No availability".
- REQ-5 Column position (known): placed after Status, between Status and Today.
- REQ-6 Works on filter with Any day default (known): new filter choice, default "Any day".
- REQ-7 Filter offers each weekday (known): one weekday at a time, Monday to Sunday.
- REQ-8 Weekday filter result (known): lists only doctors with at least one block on that weekday.
- REQ-9 Weekday is the block's local weekday (known): uses the block's weekday in hospital local time.
- REQ-10 Combines with search (known).
- REQ-11 Combines with the other filters (known): department, specialization and status.
- REQ-12 Sorted by name (known).
- REQ-13 Twenty per page (known).
- REQ-14 Page count reflects the filter (known).
- REQ-15 Weekday kept in the page address (known).
- REQ-16 Going back restores the filter (known).
- REQ-17 Copied link restores the filter (known).
- REQ-18 Invalid weekday in the address (known): rejected with an error, like the other list filters.
- REQ-19 Inactive doctors show weekdays (known).
- REQ-20 Status filter unchanged (known).
- REQ-21 Rest of the list unchanged (known).

## Known
- REQ-1 to REQ-4: ticket acceptance criteria 1 and 2 (ticket.md#L23-L26).
- REQ-5: decided in the IDE (A-02); the current columns end with Today (C5).
- REQ-6 to REQ-8: ticket acceptance criterion 3 (ticket.md#L27-L29).
- REQ-9: the glossary defines a block's weekday in hospital local time (C13); stored 1 = Monday to 7 = Sunday (C3, C4).
- REQ-10 to REQ-14: ticket acceptance criterion 4 (ticket.md#L30-L32) and PRD DOC-2 (C1).
- REQ-15 to REQ-17: ticket acceptance criterion 5 (ticket.md#L33-L34); the other filters already live in the address (C6).
- REQ-18: decided in the IDE (A-01); the list API already rejects unknown filter values (C8, C9).
- REQ-19, REQ-20: ticket acceptance criterion 6 (ticket.md#L35).
- REQ-21: ticket acceptance criterion 7 (ticket.md#L36).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-1df5): what happens when the page address holds an invalid weekday? Answer: "Show error (proposed default)". Decides REQ-18. No mismatch: the ticket is silent on invalid values.
- A-02 (Q-02, answered by eng-1df5): where does the Works on column go? Answer: "After Status (proposed default)". Decides REQ-5. No mismatch: the ticket does not place the column.

Defaults taken without a question (trivial, follow existing code):
- Changing the Works on filter returns the list to page 1, as every other filter does today (C7). Trade-off: none; keeping the page could land on an empty page.
- The filter's option labels are full weekday names, as the ticket says "Monday to Sunday" and the web app already has them in `WEEKDAYS` (C11); the column uses short names (REQ-2). Trade-off: the short names need a small new helper.
- The address parameter's name and value form (for example the ISO weekday number of C4) are left to design.

## Out of scope
- Showing block times (start and end) in the list: the ticket asks for weekdays only; times stay on the doctor page (C2, C12).
- Filtering by more than one weekday, or by time of day: the ticket allows one weekday or Any day.
- Free-slot or booking checks for a date: the filter reads weekly availability only, not appointments or past/future slots.
- Changes to the doctor page, the dashboard or the appointment screens.
- Roles and permissions: every MVP user acts as staff (C14); no new permission is asked for.
