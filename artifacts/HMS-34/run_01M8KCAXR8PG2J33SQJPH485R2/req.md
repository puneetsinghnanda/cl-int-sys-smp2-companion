---
schema: intent.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: req
attempt: 3
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/ticket.md
    sha256: b3018feca7a31433701287d3a57512e3c8ca1024190310278c7541c9be67721b
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Appointment status today is one of SCHEDULED, COMPLETED, CANCELLED or `NO_SHOW`; there is no Stale status yet."
    cites: ["context/data-model.md#appointments"]
  - id: C2
    text: "`appointment_event` records every appointment change with time and actor."
    cites: ["context/data-model.md#appointments"]
  - id: C3
    text: "Appointment times are stored as `starts_at` and ends_at in UTC."
    cites: ["context/data-model.md#appointments"]
  - id: C4
    text: "`No background jobs exist yet`; clean-ups would be the first."
    cites: ["context/architecture.md#open-points"]
  - id: C5
    text: "The glossary says `Only Scheduled appointments can change`."
    cites: ["context/glossary.md#scheduled"]
  - id: C6
    text: "In the MVP the actor is always `staff`."
    cites: ["context/glossary.md#actor"]
  - id: C7
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C8
    text: "Rescheduling already exists as `/api/appointments/:id/reschedule`."
    cites: ["context/generated/api-inventory.json#http:POST:/api/appointments/:id/reschedule"]
  - id: C9
    text: "Completed and No-show are allowed `only after the start time`."
    cites: ["context/intent-baseline.md#closed-appointments"]
  - id: C10
    text: "In the closing flow a Scheduled appointment is `rescheduled`, cancelled with a reason, or marked Completed or No-show."
    cites: ["context/system-baseline.md#key-flows"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: New appointment state Stale
    type: functional
    status: known
    statement: "Appointments have a new state `Stale`, alongside Scheduled, Completed, Cancelled and No-show."
    cites: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/ticket.md#L16", "context/data-model.md#appointments"]
  - id: REQ-2
    title: Scheduled appointment becomes Stale 24h after its start
    type: functional
    status: known
    statement: "An appointment that is still `Scheduled` 24h after its start time (starts_at) is marked Stale."
    cites: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/ticket.md#L17-L18", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01"]
  - id: REQ-3
    title: Completed within 24h is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment marked `Completed` within 24h of its start time is not marked Stale."
    cites: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/ticket.md#L19", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01"]
  - id: REQ-4
    title: Rescheduled within 24h is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment `rescheduled` within 24h of its start time is not marked Stale."
    cites: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/ticket.md#L20", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-06"]
  - id: REQ-5
    title: No-show or Cancelled within 24h is not Stale
    type: functional
    status: known
    statement: "A past Scheduled appointment marked No-show or Cancelled within 24h of its start time is not marked Stale; only appointments still `Scheduled` become Stale."
    cites: ["artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/ticket.md#L17", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-05"]
  - id: REQ-6
    title: A scheduled background job marks appointments Stale
    type: constraint
    status: known
    statement: "Appointments are marked Stale by a new scheduled background `job` that stores the Stale status in the database."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-02", "context/architecture.md#open-points"]
  - id: REQ-7
    title: Stale appointments can still be changed like Scheduled ones
    type: functional
    status: known
    statement: "Staff can mark a Stale appointment Completed or No-show, reschedule it or cancel it, as for a `Scheduled` appointment."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-03", "context/glossary.md#scheduled"]
  - id: REQ-8
    title: Marking Stale is recorded with actor system
    type: functional
    status: known
    statement: "Each time an appointment is marked Stale an `appointment_event` row is written with actor `system`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-04", "context/data-model.md#appointments"]
  - id: REQ-9
    title: Glossary gains the term Stale
    type: constraint
    status: known
    statement: "The glossary gets a `Stale` entry: a Scheduled appointment still not closed or rescheduled 24h after its start, marked by the system; it can still be completed, marked No-show, rescheduled or cancelled."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-07", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01"]
  - id: REQ-10
    title: After a reschedule, Stale is judged against the new start
    type: functional
    status: known
    statement: "After a reschedule, an appointment is marked Stale only if it is still Scheduled 24h after its new `start`."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-06", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-01", "runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-08"]
  - id: REQ-11
    title: A rescheduled Stale appointment is Scheduled again
    type: functional
    status: known
    statement: "When staff reschedule a Stale appointment, its status becomes `Scheduled` again at the new time."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-09"]
  - id: REQ-12
    title: Rescheduling a Stale appointment follows the booking rules
    type: constraint
    status: known
    statement: "Rescheduling a Stale appointment is accepted only when the new slot meets the booking rules: inside the doctor's availability, in the future, and not overlapping a `Scheduled` appointment of the doctor or the patient."
    cites: ["runs/run_01M8KCAXR8PG2J33SQJPH485R2/ide-answers.md#a-09", "context/intent-baseline.md#booking-rules"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "24h after start (proposed default)"
    requirements: [REQ-2, REQ-3, REQ-4, REQ-5]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Scheduled job (proposed default)"
    requirements: [REQ-6]
  - id: A-03
    kind: question
    about: Q-03
    answer: "Yes, any action"
    requirements: [REQ-7]
    mismatch:
      text: "The glossary says only Scheduled appointments can change; the user decided a Stale appointment can be completed, marked No-show, rescheduled or cancelled like a Scheduled one."
      cites: ["context/glossary.md#scheduled"]
  - id: A-04
    kind: question
    about: Q-04
    answer: "Event, actor system"
    requirements: [REQ-8]
    mismatch:
      text: "The glossary says the actor is always staff in the MVP; the user decided the Stale marking is recorded with a new actor value system."
      cites: ["context/glossary.md#actor"]
  - id: A-05
    kind: assumption
    about: REQ-5
    answer: "Yes, confirm"
    requirements: [REQ-5]
  - id: A-06
    kind: assumption
    about: REQ-4
    answer: "Yes, confirm"
    requirements: [REQ-4, REQ-10]
  - id: A-07
    kind: question
    about: Q-05
    answer: "Add as written (proposed default)"
    requirements: [REQ-9]
  - id: A-08
    kind: question
    about: Q-06
    answer: "Not now"
    requirements: [REQ-10]
  - id: A-09
    kind: question
    about: Q-07
    answer: "Scheduled again (proposed default)"
    requirements: [REQ-11, REQ-12]
glossary:
  - {term: Stale, found: false}
  - {term: Reschedule, found: false}
  - {term: Scheduled, found: true}
  - {term: Completed, found: true}
  - {term: No-show, found: true}
  - {term: Cancelled, found: true}
  - {term: Front-desk staff, found: true}
  - {term: Actor, found: true}
---
# Requirements review: HMS-34

## Summary
HMS-34 adds a new appointment state, Stale, for a Scheduled appointment that has not been completed or
rescheduled within one day of its time, so it no longer looks like an upcoming appointment. In the IDE the
user decided that "one day" means 24h after the start time, that a new scheduled background job does
the marking (the first job in the system), and that the change goes into the appointment history with the
new actor `system`. The main risks: Stale is a fifth status, and the user wants Stale appointments to stay
fully changeable. That goes against the glossary rule that only Scheduled appointments can change, so
design has to cover the status checks and the overlap constraints (which today cover Scheduled only).
The job is also new infrastructure for this system.

## Requirements
- REQ-1 New appointment state Stale (known): appointments have a new state `Stale`.
- REQ-2 Scheduled appointment becomes Stale 24h after its start (known): still Scheduled 24h after starts_at → Stale.
- REQ-3 Completed within 24h is not Stale (known).
- REQ-4 Rescheduled within 24h is not Stale (known).
- REQ-5 No-show or Cancelled within 24h is not Stale (known): only appointments still Scheduled become Stale.
- REQ-6 A scheduled background job marks appointments Stale (known): the status is stored.
- REQ-7 Stale appointments can still be changed like Scheduled ones (known): complete, no-show, reschedule, cancel.
- REQ-8 Marking Stale is recorded with actor system (known): one `appointment_event` per marking.
- REQ-9 Glossary gains the term Stale (known).
- REQ-10 After a reschedule, Stale is judged against the new start (known): Stale only if still Scheduled 24h after the new start.
- REQ-11 A rescheduled Stale appointment is Scheduled again (known): status returns to Scheduled at the new time.
- REQ-12 Rescheduling a Stale appointment follows the booking rules (known): the new slot must be inside availability, in the future and free of overlaps.

## Known
- REQ-1: ticket acceptance criterion 1 (L16).
- REQ-2: ticket criterion 2 (L17-L18), with the 24-hours-after-start window decided in A-01.
- REQ-3: ticket criterion 3 (L19), window from A-01.
- REQ-4: ticket criterion 4 (L20), window from A-01, confirmed in A-06.
- REQ-5: follows from criterion 2 (L17), confirmed in A-05.
- REQ-6: mechanism decided in A-02; no background jobs exist today (architecture open points).
- REQ-7: decided in A-03.
- REQ-8: decided in A-04; every change is already recorded in `appointment_event`.
- REQ-9: decided in A-07.
- REQ-10: confirmed in A-06; no glossary entry for Reschedule (A-08).
- REQ-11: decided in A-09.
- REQ-12: follows from A-09 (the default the user chose names the booking rules) and the intent baseline booking rules.

## Assumed
None. The user confirmed every assumption (A-05, A-06).

## Unknown
None. All questions were answered.

## Open questions
None open.

Answered in the IDE (all by eng-dffd):
- A-01 (Q-01, when "within one day" ends): "24h after start (proposed default)". Decides REQ-2, REQ-3, REQ-4, REQ-5.
- A-02 (Q-02, how Stale is applied): "Scheduled job (proposed default)". Decides REQ-6.
- A-03 (Q-03, can a Stale appointment change): "Yes, any action". Decides REQ-7. Mismatch: the glossary says only Scheduled appointments can change; the user decided Stale ones can be completed, marked No-show, rescheduled or cancelled.
- A-04 (Q-04, history and actor): "Event, actor system". Decides REQ-8. Mismatch: the glossary says the actor is always `staff` in the MVP; the user chose a new actor `system`.
- A-05 (REQ-5 assumption, No-show/Cancelled within 24h not Stale): "Yes, confirm". Decides REQ-5.
- A-06 (REQ-4 assumption, judged against new start): "Yes, confirm". Decides REQ-4, REQ-10.
- A-07 (Q-05, add Stale to the glossary): "Add as written (proposed default)". Decides REQ-9.
- A-08 (Q-06, add Reschedule to the glossary): "Not now". Decides REQ-10 (the existing reschedule meaning is used without a glossary entry).
- A-09 (Q-07, status after rescheduling a Stale appointment): "Scheduled again (proposed default)". Decides REQ-11, REQ-12.

## Out of scope
- How often the job runs, and where it runs in the Render deployment: these are design decisions the ticket does not ask for.
- Whether Stale appointments count in dashboard tiles or get their own list filter: the ticket does not ask. Left to design and to a follow-up ticket.
- Product code at the pinned SHA could not be read in this step (no product repo path was available to the step's tools). Every claim cites the context pack.
