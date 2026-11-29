---
schema: stories.v1
run_id: run_01M8JTTN1G0HQ0CPNFSBX6JW7Q
step: split
attempt: 1
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md
    sha256: 2c238bfe7ff64d1de9d354a862232759a85d2fbd47fd1fc399fee63535ae6f47
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Appointments gain a new status `Stale`."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md#item:REQ-1"]
  - id: C2
    text: "The stale window ends `24h after start time`."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md#item:REQ-3", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-02"]
  - id: C3
    text: "A periodic `Background job` marks overdue Scheduled appointments Stale."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md#item:REQ-6", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-01"]
  - id: C4
    text: "The automatic change is recorded with the actor `system`."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md#item:REQ-9", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-04"]
  - id: C5
    text: "`Staff can still close it`: a Stale appointment can be completed, marked No-show, cancelled or rescheduled."
    cites: ["artifacts/HMS-34/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/req.md#item:REQ-7", "runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/ide-answers.md#a-03"]
  - id: C6
    text: "A cancellation reason exists exactly when the status is `CANCELLED`."
    cites: ["context/data-model.md#appointments"]
  - id: C7
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C8
    text: "A slot is bookable only `in the future`."
    cites: ["context/intent-baseline.md#booking-rules"]
  - id: C9
    text: "Every appointment change is recorded in `appointment_event`."
    cites: ["context/data-model.md#appointments"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [S-1, S-2, S-3]
assumed: []
unknown: []
questions: []
stories:
  - id: S-1
    title: Overdue Scheduled appointments are marked Stale automatically
    trace: [REQ-1, REQ-2, REQ-3, REQ-6, REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment that started at 10:00 local on 10 March and was neither marked Completed nor rescheduled, when the background job runs at 10:01 local on 11 March (past 24h after start time), then the appointment's status is Stale."
      - id: AC2
        text: "Given a Scheduled appointment that started at 10:00 local on 10 March and was neither marked Completed nor rescheduled, when the background job runs at 09:59 local on 11 March (just before 24h after start time), then the appointment's status is still Scheduled."
      - id: AC3
        text: "Given a Scheduled appointment that started at 01:00 local on 10 March (Asia/Kolkata = UTC+05:30, so 19:30 UTC on 9 March, before local midnight on the UTC side) and was neither completed nor rescheduled, when the background job runs at 01:01 local on 11 March (19:31 UTC on 10 March), then the status is Stale, and when it runs instead at 00:59 local on 11 March (19:29 UTC on 10 March), then the status is still Scheduled."
      - id: AC4
        text: "Given one Cancelled appointment and one No-show appointment, each with a start time of 10:00 local on 10 March, when the background job runs at 10:01 local on 11 March, then the Cancelled one is still Cancelled and the No-show one is still No-show."
      - id: AC5
        text: "Given the background job has marked a Scheduled appointment Stale, when staff open that appointment's history, then it shows a change from Scheduled to Stale with the actor system."
  - id: S-2
    title: Appointments completed or rescheduled in time are not marked Stale
    trace: [REQ-4, REQ-5]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment that started at 10:00 local on 10 March and was marked Completed at 18:00 local on 10 March, when the background job runs at 10:01 local on 11 March, then the appointment's status is still Completed, not Stale."
      - id: AC2
        text: "Given a Scheduled appointment that started at 10:00 local on 10 March and was rescheduled at 15:00 local on 10 March to 11:00 local on 14 March, when the background job runs at 10:01 local on 11 March, then the appointment is still Scheduled for 11:00 local on 14 March."
      - id: AC3
        text: "Given a Scheduled appointment that starts at 11:00 local on 12 March, when the background job runs at 10:01 local on 11 March, then the appointment is still Scheduled."
  - id: S-3
    title: Staff can still close or reschedule a Stale appointment
    trace: [REQ-7, REQ-8]
    acceptance_criteria:
      - id: AC1
        text: "Given a Stale appointment, when staff mark it Completed, then its status is Completed."
      - id: AC2
        text: "Given a Stale appointment, when staff mark it No-show, then its status is No-show."
      - id: AC3
        text: "Given a Stale appointment, when staff cancel it with a reason, then its status is Cancelled and the reason is stored."
      - id: AC4
        text: "Given a Stale appointment and a free slot of the same doctor at 11:00 local on 14 March, when staff reschedule it to that slot, then its status is Scheduled and it starts at 11:00 local on 14 March."
---
# Stories: HMS-34

## Stories

### S-1 Overdue Scheduled appointments are marked Stale automatically
Traces: REQ-1, REQ-2, REQ-3, REQ-6, REQ-9.
- AC1: Given a Scheduled appointment that started at 10:00 local on 10 March and was neither marked Completed nor rescheduled, when the background job runs at 10:01 local on 11 March (past 24h after start time), then the appointment's status is Stale.
- AC2: Given the same appointment, when the background job runs at 09:59 local on 11 March (just before 24h after start time), then the status is still Scheduled.
- AC3: Given a Scheduled appointment that started at 01:00 local on 10 March (Asia/Kolkata = UTC+05:30, so 19:30 UTC on 9 March), when the job runs at 01:01 local on 11 March (19:31 UTC on 10 March), then it is Stale; when it runs at 00:59 local on 11 March (19:29 UTC on 10 March), then it is still Scheduled.
- AC4: Given a Cancelled and a No-show appointment that both started at 10:00 local on 10 March, when the job runs at 10:01 local on 11 March, then both keep their status.
- AC5: Given the job has marked an appointment Stale, when staff open its history, then it shows the change from Scheduled to Stale with the actor system.

### S-2 Appointments completed or rescheduled in time are not marked Stale
Traces: REQ-4, REQ-5.
- AC1: Given an appointment that started at 10:00 local on 10 March and was marked Completed at 18:00 local that day, when the job runs at 10:01 local on 11 March, then it is still Completed.
- AC2: Given an appointment that started at 10:00 local on 10 March and was rescheduled at 15:00 local that day to 11:00 local on 14 March, when the job runs at 10:01 local on 11 March, then it is still Scheduled for 11:00 local on 14 March.
- AC3: Given a Scheduled appointment starting at 11:00 local on 12 March, when the job runs at 10:01 local on 11 March, then it is still Scheduled.

### S-3 Staff can still close or reschedule a Stale appointment
Traces: REQ-7, REQ-8.
- AC1: Given a Stale appointment, when staff mark it Completed, then its status is Completed.
- AC2: Given a Stale appointment, when staff mark it No-show, then its status is No-show.
- AC3: Given a Stale appointment, when staff cancel it with a reason, then its status is Cancelled and the reason is stored.
- AC4: Given a Stale appointment and a free slot of the same doctor at 11:00 local on 14 March, when staff reschedule it to that slot, then it is Scheduled and starts at 11:00 local on 14 March.

## Known
- S-1: built from known REQ-1, REQ-2, REQ-3, REQ-6 and REQ-9 (answers A-01, A-02, A-04).
- S-2: built from known REQ-4 and REQ-5 (ticket acceptance criteria 3 and 4).
- S-3: built from known REQ-7 and REQ-8 (answer A-03).

## Assumed
None.

## Unknown
None. The glossary entry for Stale stays open as runs/run_01M8JTTN1G0HQ0CPNFSBX6JW7Q/open-questions.md#q-05 (non-blocking); no story depends on it.

## Open questions
None new.
