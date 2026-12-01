---
schema: intent.v1
run_id: run_01M8R140803HWKSRAWNWJF5AA8
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md
    sha256: 6190c9a3dea2102a9cc1326802f7b5525b2fbc2a09a4ad18db659302a3ed2f15
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The day schedule gives each slot one of three states; a slot that is not taken and starts at or before now is `PAST`, otherwise FREE."
    cites: ["sample-system:api/src/services/doctorService.ts#L161"]
  - id: C2
    text: "The day schedule and the Next 7 days share one slot-state rule, `slotStates`."
    cites: ["sample-system:api/src/services/doctorService.ts#L157"]
  - id: C3
    text: "Next 7 days counts booked as slots in state `BOOKED`."
    cites: ["sample-system:api/src/services/doctorService.ts#L181"]
  - id: C4
    text: "Next 7 days counts free as slots in state `FREE`."
    cites: ["sample-system:api/src/services/doctorService.ts#L182"]
  - id: C5
    text: "A day with no slots is shown as not available (`available: false`); a day with slots counts as available whether or not they have passed."
    cites: ["sample-system:api/src/services/doctorService.ts#L177"]
  - id: C6
    text: "The doctor page appends `(Inactive)` to an Inactive department's name."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L74"]
  - id: C7
    text: "The doctor page opens the day schedule for a given day through the `?date=` query parameter."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L115"]
  - id: C8
    text: "A slot label is the slot's start time as HH:MM, zero-padded with `padStart`."
    cites: ["sample-system:api/src/lib/slots.ts#L42"]
  - id: C9
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C10
    text: "`DSH-9`: the dashboard shows no medical history and no contact details."
    cites: ["sample-system:docs/PRD.md#L177"]
  - id: C11
    text: "The dashboard's upcoming appointments list shows the `next 10`."
    cites: ["sample-system:docs/PRD.md#L169"]
  - id: C12
    text: "The Period is Today, Last 7 days or `Last 30 days`, and drives the dashboard tiles."
    cites: ["context/glossary.md#period"]
  - id: C13
    text: "An `Inactive` doctor is kept for history but not offered for new use."
    cites: ["context/glossary.md#inactive"]
  - id: C14
    text: "In the MVP every user acts as `staff`."
    cites: ["context/glossary.md#front-desk-staff"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: On duty today section
    type: functional
    status: known
    statement: "Below the tiles, the dashboard shows a section titled `On duty today`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L21"]
  - id: REQ-2
    title: Who is listed
    type: functional
    status: known
    statement: "The section has one row per Active doctor who has at least one slot today in the hospital time zone (`on duty`), including a doctor whose slots today have all passed."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L21-L22", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-04", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-01"]
  - id: REQ-3
    title: Row shows doctor name
    type: functional
    status: known
    statement: "Each row shows the doctor's `name`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L22"]
  - id: REQ-4
    title: Row shows department
    type: functional
    status: known
    statement: "Each row shows the doctor's `department`; an Inactive department's name is followed by \" (Inactive)\", as on the doctor page."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L22", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-02"]
  - id: REQ-5
    title: Row shows booked slots
    type: functional
    status: known
    statement: "Each row shows the number of `booked slots` today."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L22"]
  - id: REQ-6
    title: Row shows free slots
    type: functional
    status: known
    statement: "Each row shows the number of `free` slots today."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L22-L23"]
  - id: REQ-7
    title: Row shows next free slot time
    type: functional
    status: known
    statement: "Each row shows the `time of the next free slot`, in hospital time."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L23"]
  - id: REQ-8
    title: Counts match the day schedule
    type: functional
    status: known
    statement: "Booked and free slots are counted the same way as the doctor's `day schedule` shows them for today."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L24", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-04"]
  - id: REQ-9
    title: Passed slots are not free
    type: functional
    status: known
    statement: "Slots that have `already passed` are not counted as free."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L25"]
  - id: REQ-10
    title: Next free slot definition
    type: functional
    status: known
    statement: "The next free slot is the `earliest free slot` that starts after now."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L25-L26"]
  - id: REQ-11
    title: Sort by free slots
    type: functional
    status: known
    statement: "Rows are sorted by `free slots, most first`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L27"]
  - id: REQ-12
    title: Ties by doctor name
    type: functional
    status: known
    statement: "Rows with equal free slots are ordered `by doctor name`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L27"]
  - id: REQ-13
    title: Fully booked
    type: functional
    status: known
    statement: "A doctor with no free slots left, including one whose slots have all passed, shows `Fully booked` instead of a time."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L28", "runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-01"]
  - id: REQ-14
    title: Name links to today's day schedule
    type: functional
    status: known
    statement: "The doctor's name links to that doctor's `day schedule for today`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L29"]
  - id: REQ-15
    title: Empty state
    type: functional
    status: known
    statement: "When no doctor is on duty today, the section shows `No doctors on duty today`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L30"]
  - id: REQ-16
    title: Inactive doctors excluded
    type: functional
    status: known
    statement: "`Inactive doctors are not listed`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L31"]
  - id: REQ-17
    title: Period selector ignored
    type: functional
    status: known
    statement: "The section ignores the `Period` selector and always shows today."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L31"]
  - id: REQ-18
    title: No contact details
    type: constraint
    status: known
    statement: "The section shows no contact details (`DSH-9`)."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L31-L32", "sample-system:docs/PRD.md#L177"]
  - id: REQ-19
    title: Rest of dashboard unchanged
    type: constraint
    status: known
    statement: "`The rest of the dashboard is unchanged`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L33"]
  - id: REQ-20
    title: No row cap
    type: functional
    status: known
    statement: "The section lists every on-duty doctor with no row cap; the `No cap, all rows` decision keeps the 10-item limit to the upcoming appointments list only."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-03", "sample-system:docs/PRD.md#L169"]
  - id: REQ-21
    title: Today in the hospital time zone
    type: constraint
    status: known
    statement: "Today, now and slot times are taken in the hospital time zone, `Asia/Kolkata`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/ticket.md#L22", "context/intent-baseline.md#constraints"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "List, Fully booked (proposed default)"
    requirements: [REQ-2, REQ-13]
  - id: A-02
    kind: question
    about: Q-02
    answer: 'Append "(Inactive)" (proposed default)'
    requirements: [REQ-4]
  - id: A-03
    kind: question
    about: Q-03
    answer: "No cap, all rows (proposed default)"
    requirements: [REQ-20]
  - id: A-04
    kind: question
    about: Q-04
    answer: "Use these meanings (proposed default)"
    requirements: [REQ-2, REQ-8]
glossary:
  - {term: Dashboard, found: true}
  - {term: Tile, found: true}
  - {term: Slot, found: true}
  - {term: Availability block, found: true}
  - {term: Period, found: true}
  - {term: Inactive, found: true}
  - {term: Front-desk staff, found: true}
  - {term: On duty, found: false}
  - {term: Day schedule, found: false}
---
# Requirements review: HMS-23

## Summary
HMS-23 adds an "On duty today" section to the dashboard so front-desk staff can see which Active
doctors have slots today, how many are booked and free, and when the next free slot starts, without
opening each doctor's page. The counts must follow the existing day-schedule rule, which already
marks each slot FREE, BOOKED or PAST (C1, C2). The main risk is drift between the dashboard counts and
the doctor page; reusing that one rule avoids it. "On duty" and "day schedule" are not in the
glossary; their meanings were confirmed in the IDE (A-04). There are no open questions.

## Requirements
- REQ-1 On duty today section (known): below the tiles, the dashboard shows "On duty today".
- REQ-2 Who is listed (known): one row per Active doctor with at least one slot today, hospital time, including one whose slots have all passed.
- REQ-3 Row shows doctor name (known).
- REQ-4 Row shows department (known): an Inactive department is followed by " (Inactive)".
- REQ-5 Row shows booked slots (known).
- REQ-6 Row shows free slots (known).
- REQ-7 Row shows next free slot time (known), in hospital time.
- REQ-8 Counts match the day schedule (known).
- REQ-9 Passed slots are not free (known).
- REQ-10 Next free slot is the earliest free slot that starts after now (known).
- REQ-11 Sort by free slots, most first (known).
- REQ-12 Ties ordered by doctor name (known).
- REQ-13 "Fully booked" instead of a time when no free slots are left, including a finished shift (known).
- REQ-14 Name links to that doctor's day schedule for today (known).
- REQ-15 Empty state "No doctors on duty today" (known).
- REQ-16 Inactive doctors are not listed (known).
- REQ-17 Section ignores the Period selector (known).
- REQ-18 No contact details, DSH-9 (known).
- REQ-19 Rest of the dashboard unchanged (known).
- REQ-20 No row cap (known).
- REQ-21 Today, now and slot times use the hospital time zone Asia/Kolkata (known).

## Known
- REQ-1, REQ-3, REQ-5 to REQ-7, REQ-9 to REQ-12, REQ-14 to REQ-17, REQ-19: stated in the ticket's acceptance criteria (ticket L21-L33).
- REQ-2: ticket L21-L22, with "on duty" defined by A-04 and finished shifts kept by A-01.
- REQ-4: ticket L22; the Inactive marker follows the doctor page (C6), decided by A-02.
- REQ-8: ticket L24; "day schedule" defined by A-04. The existing rule is in C1 to C4.
- REQ-13: ticket L28; it covers finished shifts too, per A-01.
- REQ-18: ticket L31-L32 and PRD DSH-9 (C10).
- REQ-20: decided by A-03; the 10-item limit applies only to upcoming appointments (C11).
- REQ-21: ticket L22 and the baseline's hospital time zone (C9).

Defaults for small choices (not questions):
- Next free slot time is shown as HH:MM, like the day schedule's slot labels (C8). Trade-off: no date is needed, because the slot is always today.
- The name link opens the doctor page with `?date=` set to today (C7). Trade-off: the link still works if the doctor page's default day changes later.

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, finished-shift doctor): "List, Fully booked (proposed default)", answered by eng-3c51; decides REQ-2, REQ-13. No mismatch.
- A-02 (Q-02, Inactive department): "Append "(Inactive)" (proposed default)", answered by eng-3c51; decides REQ-4. No mismatch.
- A-03 (Q-03, row cap): "No cap, all rows (proposed default)", answered by eng-3c51; decides REQ-20. No mismatch.
- A-04 (Q-04, meanings of "on duty" and "day schedule"): "Use these meanings (proposed default)", answered by eng-3c51; decides REQ-2, REQ-8. No mismatch.

## Out of scope
- How the section is built (one API call or several, caching, refresh): that is for design.
- Booking a walk-in from the section: the ticket's user story describes sending a patient to a doctor, but no acceptance criterion asks for a booking action.
- Patient names or appointment details in the rows: not asked; the dashboard's upcoming list already shows them (C11).
