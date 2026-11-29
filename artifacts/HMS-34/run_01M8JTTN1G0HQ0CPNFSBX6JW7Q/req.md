---
schema: intent.v1
run_id: run_01M8JTTN1G0HQ0CPNFSBX6JW7Q
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md
    sha256: 1542b449838f1c9545ce610ef60d3177d3b1c36808b45bca02db28dc6a619443
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Appointment status today is one of `SCHEDULED`, COMPLETED, CANCELLED or NO_SHOW."
    cites: ["context/data-model.md#appointments"]
  - id: C2
    text: "Every appointment change is recorded in `appointment_event` with time and actor."
    cites: ["context/data-model.md#appointments"]
  - id: C3
    text: "No `background jobs` exist in the system yet."
    cites: ["context/architecture.md#open-points"]
  - id: C4
    text: "Completed and No-show are allowed only `after the start time`."
    cites: ["context/intent-baseline.md#closed-appointments"]
  - id: C5
    text: "The glossary says `Only Scheduled appointments can change`."
    cites: ["context/glossary.md#scheduled"]
  - id: C6
    text: "In the MVP the actor is always `staff`."
    cites: ["context/glossary.md#actor"]
  - id: C7
    text: "A Scheduled appointment can be `rescheduled`, cancelled, or marked Completed or No-show."
    cites: ["context/system-baseline.md#key-flows"]
  - id: C8
    text: "Rescheduling is served by a route in `api/src/routes/appointments.ts`."
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule"]
  - id: C9
    text: "A slot is bookable only `in the future`, so a past Stale appointment never frees a bookable slot."
    cites: ["context/intent-baseline.md#booking-rules"]
  - id: C10
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C11
    text: "The ticket's actor is `front-desk staff`."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md#L12"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: [U-1]
requirements:
  - id: REQ-1
    title: New appointment status Stale
    type: functional
    status: known
    statement: "Appointments have a new status `Stale` alongside the existing statuses."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md#L16", "context/data-model.md#appointments"]
  - id: REQ-2
    title: Overdue Scheduled appointment becomes Stale
    type: functional
    status: known
    statement: "An appointment that is still Scheduled when its stale window has ended, and was neither marked `Completed` nor rescheduled in that window, is marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md#L17-L18"]
  - id: REQ-3
    title: Stale window is 24 hours from start time
    type: functional
    status: known
    statement: "The stale window ends `24h after start time` (starts_at) of the appointment."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-02", "artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md#L17-L18"]
  - id: REQ-4
    title: Completed in time is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment marked `Completed` within the stale window is not marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md#L19"]
  - id: REQ-5
    title: Rescheduled in time is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment `rescheduled` within the stale window is not marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ticket.md#L20"]
  - id: REQ-6
    title: Marking runs as a background job
    type: non-functional
    status: known
    statement: "A periodic `Background job` in the system marks overdue Scheduled appointments Stale and stores the status."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-01", "context/architecture.md#open-points"]
  - id: REQ-7
    title: Staff can still close a Stale appointment
    type: functional
    status: known
    statement: "`Staff can still close it`: a Stale appointment can be marked Completed, marked No-show or Cancelled."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: REQ-8
    title: Staff can still reschedule a Stale appointment
    type: functional
    status: known
    statement: "`Staff can still close it` includes rescheduling: a Stale appointment can be rescheduled."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03", "context/system-baseline.md#key-flows"]
  - id: REQ-9
    title: Automatic change recorded with actor system
    type: functional
    status: known
    statement: "The automatic change to Stale is recorded in appointment history with the new actor `system`."
    cites: ["runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-04", "context/data-model.md#appointments"]
unknowns:
  - id: U-1
    text: "The term `Stale` is not in the glossary."
    question: Q-05
questions:
  - id: Q-05
    blocking: false
    ask: tech lead
    text: "Should the glossary gain a Stale entry: a Scheduled appointment left neither completed nor rescheduled 24 hours after its start time, which staff can still close?"
    why: "The glossary is the agreed vocabulary; Stale is a new status and its rules differ from the closed statuses."
    evidence: ["context/glossary.md#scheduled", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-02", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
    options: ["Add the entry as worded", "Add a differently worded entry", "Do not add an entry"]
    default: "Add the entry as worded"
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Background job (proposed default)"
    requirements: [REQ-6]
  - id: A-02
    kind: question
    about: Q-02
    answer: "24h after start time (proposed default)"
    requirements: [REQ-3]
  - id: A-03
    kind: question
    about: Q-03
    answer: "Staff can still close it"
    requirements: [REQ-7, REQ-8]
    mismatch:
      text: "The glossary says only Scheduled appointments can change; the user decided staff can still close or reschedule a Stale appointment."
      cites: ["context/glossary.md#scheduled"]
  - id: A-04
    kind: question
    about: Q-04
    answer: "New actor `system`"
    requirements: [REQ-9]
    mismatch:
      text: "The glossary says the actor is always staff in the MVP; the user decided the automatic change uses a new actor system."
      cites: ["context/glossary.md#actor"]
glossary:
  - {term: Scheduled, found: true}
  - {term: Completed, found: true}
  - {term: No-show, found: true}
  - {term: Cancelled, found: true}
  - {term: Front-desk staff, found: true}
  - {term: Actor, found: true}
  - {term: Stale, found: false}
---
# Requirements review: HMS-34

## Summary
HMS-34 asks for a new appointment status, Stale, given to a Scheduled appointment whose time has
passed and that was neither marked Completed nor rescheduled within one day, so it no longer looks
upcoming. In the IDE the user decided the window is 24 hours from the start time, that a periodic
background job applies it (the first background job in the system), that staff can still close or
reschedule a Stale appointment, and that the automatic change is recorded with a new actor `system`.
Main risks: the first background job changes the deployment's single process, and two answers depart
from the glossary (only Scheduled appointments change; the actor is always staff).

## Requirements
- REQ-1 New appointment status Stale (known): appointments have a new status Stale.
- REQ-2 Overdue Scheduled appointment becomes Stale (known): still Scheduled at the end of the window, not completed or rescheduled in it → Stale.
- REQ-3 Stale window is 24 hours from start time (known): the window ends 24h after starts_at.
- REQ-4 Completed in time is not Stale (known).
- REQ-5 Rescheduled in time is not Stale (known).
- REQ-6 Marking runs as a background job (known): a periodic job marks and stores Stale.
- REQ-7 Staff can still close a Stale appointment (known): Completed, No-show or Cancelled.
- REQ-8 Staff can still reschedule a Stale appointment (known).
- REQ-9 Automatic change recorded with actor system (known).

## Known
- REQ-1, REQ-2, REQ-4, REQ-5: stated in the ticket acceptance criteria (ticket.md#L16-L20).
- REQ-3: window decided by A-02.
- REQ-6: mechanism decided by A-01; no background jobs exist yet (C3).
- REQ-7, REQ-8: decided by A-03.
- REQ-9: decided by A-04; changes are recorded in `appointment_event` (C2).

## Assumed
None.

## Unknown
- U-1: `Stale` is not in the glossary. Raises Q-05.

## Open questions
- Q-05 (non-blocking, tech lead): add a glossary entry for Stale? Default: add the entry as worded.

Answered in the IDE:
- A-01 (eng-dffd): Q-01 how appointments become Stale → "Background job (proposed default)". Decides REQ-6.
- A-02 (eng-dffd): Q-02 when the one-day window ends → "24h after start time (proposed default)". Decides REQ-3.
- A-03 (eng-dffd): Q-03 can staff change a Stale appointment → "Staff can still close it". Decides REQ-7, REQ-8. Mismatch: the glossary says only Scheduled appointments can change.
- A-04 (eng-dffd): Q-04 actor for the automatic change → "New actor `system`". Decides REQ-9. Mismatch: the glossary says the actor is always staff in the MVP.

## Out of scope
- How Stale is shown in the appointment list, appointment page and dashboard (label, filter): left to design; the ticket only asks that a Stale appointment not look like an upcoming Scheduled one.
- Job schedule frequency and hosting details: left to design.
- Effect on booking: a past slot is never bookable (C9), so marking Stale frees nothing bookable; no requirement needed.
