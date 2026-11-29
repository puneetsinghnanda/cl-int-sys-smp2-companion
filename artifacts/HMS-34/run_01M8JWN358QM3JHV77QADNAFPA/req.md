---
schema: intent.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/ticket.md
    sha256: f29974007948f8991885cec0cd05a1f9420f0b36a8b450b88c1b346ed16316f1
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The ticket asks for a new appointment state `Stale`."
    cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/ticket.md#L16"]
  - id: C2
    text: "Appointment status today is SCHEDULED, COMPLETED, CANCELLED or `NO_SHOW`; there is no stale status."
    cites: ["context/data-model.md#appointments"]
  - id: C3
    text: "`appointment_event` records every appointment change with time and actor."
    cites: ["context/data-model.md#appointments"]
  - id: C4
    text: "Appointment instants are stored in `UTC`."
    cites: ["context/architecture.md#time-and-slots"]
  - id: C5
    text: "In the MVP the actor recorded for every change is always `staff`."
    cites: ["context/glossary.md#actor"]
  - id: C6
    text: "The glossary says `Only Scheduled appointments can change`."
    cites: ["context/glossary.md#scheduled"]
  - id: C7
    text: "`No background jobs exist yet`; a clean-up would be the first."
    cites: ["context/architecture.md#open-points"]
  - id: C8
    text: "The user decided the one-day window is `24h after start` of the appointment."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: C9
    text: "The user decided a Stale appointment is `Fully changeable`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: C10
    text: "The user decided the Stale change uses a separate actor named `system`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
  - id: C11
    text: "In the closing flow a Scheduled appointment is `rescheduled`, cancelled, or marked Completed or No-show."
    cites: ["context/system-baseline.md#key-flows"]
  - id: C12
    text: "Database `exclusion constraints` forbid overlapping Scheduled appointments per doctor and per patient."
    cites: ["context/architecture.md#double-booking"]
  - id: C13
    text: "The glossary defines `No-show` (and Scheduled, Completed, Cancelled) but has no entry for a stale status."
    cites: ["context/glossary.md#no-show"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown: [U-1, U-2]
requirements:
  - id: REQ-1
    title: New appointment status Stale
    type: functional
    status: known
    statement: "Appointments have a new status `Stale`, next to Scheduled, Completed, Cancelled and No-show."
    cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/ticket.md#L16", "context/data-model.md#appointments"]
  - id: REQ-2
    title: Past Scheduled appointment becomes Stale after 24 hours
    type: functional
    status: known
    statement: "A `Scheduled` appointment that is not marked Completed and not rescheduled within 24h after start (starts_at) is marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/ticket.md#L17-L18", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: REQ-3
    title: Completed within 24 hours is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment that is marked `Completed` within 24h after start is not marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/ticket.md#L19", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: REQ-4
    title: Rescheduled within 24 hours is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment that is `rescheduled` within 24h after start is not marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/ticket.md#L20", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: REQ-5
    title: Only Scheduled appointments become Stale
    type: constraint
    status: known
    statement: "Only appointments still `Scheduled` are marked Stale; Completed, Cancelled and No-show appointments are never marked Stale."
    cites: ["context/glossary.md#scheduled", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-03"]
  - id: REQ-6
    title: Stale appointments stay changeable
    type: functional
    status: known
    statement: "Staff can still mark a Stale appointment Completed or No-show, reschedule it or cancel it (`Fully changeable`)."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02", "context/system-baseline.md#key-flows"]
  - id: REQ-7
    title: Stale change recorded in appointment history by a system actor
    type: functional
    status: known
    statement: "Marking an appointment Stale writes an `appointment_event` row with its time and a system actor, not the `staff` actor."
    cites: ["context/data-model.md#appointments", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-04"]
  - id: REQ-8
    title: System actor is named system
    type: constraint
    status: known
    statement: "The system actor recorded for the Stale change (appointment history, updated_by) is `system`."
    cites: ["context/glossary.md#actor", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
unknowns:
  - id: U-1
    text: "Stale is not defined in the glossary."
    question: Q-04
  - id: U-2
    text: "What status a Stale appointment gets when it is rescheduled is not stated."
    question: Q-05
questions:
  - id: Q-04
    blocking: false
    ask: tech lead
    text: "Add a glossary entry for Stale?"
    why: "Later steps and reviews check terms against the glossary; Stale has no entry."
    evidence: ["context/glossary.md#glossary", "context/glossary.md#scheduled"]
    options: ["Add an entry from REQ-1 to REQ-6", "Leave the glossary unchanged"]
    default: "Add an entry: a Scheduled appointment not marked Completed or rescheduled within 24 hours after its start; staff can still change it."
  - id: Q-05
    blocking: false
    ask: product owner
    text: "When staff reschedule a Stale appointment, does it become Scheduled again at the new time?"
    why: "REQ-6 lets staff reschedule a Stale appointment; the resulting status decides whether booking rules and double-booking constraints apply to it."
    evidence: ["context/system-baseline.md#key-flows", "context/architecture.md#double-booking", "context/intent-baseline.md#booking-rules"]
    options: ["Becomes Scheduled at the new time, under the normal booking rules", "Stays Stale with the new time"]
    default: "Becomes Scheduled at the new time, under the normal booking rules (per context/intent-baseline.md#booking-rules)."
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "24h after start (proposed default)"
    requirements: [REQ-2, REQ-3, REQ-4]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Fully changeable"
    requirements: [REQ-6]
    mismatch:
      text: "The glossary says only Scheduled appointments can change; the user decided a Stale appointment stays fully changeable."
      cites: ["context/glossary.md#scheduled"]
  - id: A-03
    kind: assumption
    about: REQ-5
    answer: "Yes, confirm"
    requirements: [REQ-5]
  - id: A-04
    kind: assumption
    about: REQ-7
    answer: "Use a system actor"
    requirements: [REQ-7]
    mismatch:
      text: "The glossary says the actor is always staff in the MVP; the user decided the Stale change uses a separate system actor."
      cites: ["context/glossary.md#actor"]
  - id: A-05
    kind: question
    about: Q-03
    answer: "system (proposed default)"
    requirements: [REQ-8]
    mismatch:
      text: "The glossary says the actor is always staff in the MVP; the user decided the Stale change is recorded with the actor system."
      cites: ["context/glossary.md#actor"]
glossary:
  - {term: Stale, found: false}
  - {term: Scheduled, found: true}
  - {term: Completed, found: true}
  - {term: No-show, found: true}
  - {term: Cancelled, found: true}
  - {term: Actor, found: true}
  - {term: Front-desk staff, found: true}
---
# Requirements review: HMS-34

## Summary
HMS-34 adds a new appointment status, Stale. It applies to a Scheduled appointment that is not marked Completed and not rescheduled within one day, so the appointment no longer looks like an upcoming one (C1). The user set the window to 24 hours after the appointment's start (C8). A Stale appointment stays fully changeable (C9) and the change is recorded by a separate actor, `system` (C10); both differ from the glossary, which says only Scheduled appointments change and the actor is always `staff` (C5, C6). No background jobs exist yet, so applying Stale on time is a design risk (C7).

## Requirements
- REQ-1 New appointment status Stale (known): appointments have a new status Stale.
- REQ-2 Past Scheduled appointment becomes Stale after 24 hours (known): a Scheduled appointment not marked Completed and not rescheduled within 24 hours after its start time is marked Stale.
- REQ-3 Completed within 24 hours is not Stale (known).
- REQ-4 Rescheduled within 24 hours is not Stale (known).
- REQ-5 Only Scheduled appointments become Stale (known): Completed, Cancelled and No-show are never marked Stale.
- REQ-6 Stale appointments stay changeable (known): staff can still mark a Stale appointment Completed or No-show, reschedule it or cancel it.
- REQ-7 Stale change recorded in appointment history by a system actor (known).
- REQ-8 System actor is named system (known).

## Known
- REQ-1: ticket acceptance criterion 1.
- REQ-2: ticket acceptance criterion 2, with the window from A-01.
- REQ-3: ticket acceptance criterion 3, with the window from A-01.
- REQ-4: ticket acceptance criterion 4, with the window from A-01.
- REQ-5: glossary (Scheduled), confirmed in A-03.
- REQ-6: decided in A-02.
- REQ-7: appointment history rule in the data model, actor decided in A-04.
- REQ-8: decided in A-05.

## Assumed
None.

## Unknown
- U-1: Stale is not in the glossary (Q-04).
- U-2: the status of a Stale appointment after it is rescheduled (Q-05).

## Open questions
- Q-04 (non-blocking, tech lead): add a glossary entry for Stale? Default: add one from REQ-1 to REQ-6.
- Q-05 (non-blocking, product owner): does a rescheduled Stale appointment become Scheduled again at the new time? Default: yes, under the normal booking rules.

Answered in the IDE:
- A-01 (eng-dffd): Q-01, when does the one-day window end? Answer "24h after start (proposed default)". Decides REQ-2, REQ-3 and REQ-4.
- A-02 (eng-dffd): Q-02, can staff still change a Stale appointment? Answer "Fully changeable". Decides REQ-6. Mismatch: the glossary says only Scheduled appointments can change.
- A-03 (eng-dffd): REQ-5, only Scheduled appointments become Stale. Answer "Yes, confirm". Decides REQ-5.
- A-04 (eng-dffd): REQ-7, which actor records the Stale change? Answer "Use a system actor". Decides REQ-7. Mismatch: the glossary says the actor is always staff in the MVP.
- A-05 (eng-dffd): Q-03, the name of the system actor. Answer "system (proposed default)". Decides REQ-8. Mismatch: the glossary says the actor is always staff in the MVP.

## Out of scope
- How and when Stale is applied (background job, check on read or on write) is a design choice; no background jobs exist yet (C7).
- How Stale appointments appear on the dashboard, in lists and in filters is not asked by the ticket.
