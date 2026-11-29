---
schema: stories.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/req.md
    sha256: f2056e9e84138bbbb7e0c17574870a120883a00ea8ad6ece1f43a9c2c6eb0e2b
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "A Scheduled appointment not marked Completed and not rescheduled within `24h after start` is marked Stale."
    cites: ["artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/req.md#item:REQ-2", "runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-01"]
  - id: C2
    text: "Appointment status today is SCHEDULED, COMPLETED, CANCELLED or `NO_SHOW`."
    cites: ["context/data-model.md#appointments"]
  - id: C3
    text: "Instants are stored in UTC and \"today\" uses the hospital time zone, default `Asia/Kolkata`."
    cites: ["context/architecture.md#time-and-slots"]
  - id: C4
    text: "The user decided a Stale appointment is `Fully changeable`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-02"]
  - id: C5
    text: "The Stale change is recorded with the actor `system`."
    cites: ["runs/run_01M8JWN358QM3JHV77QADNAFPA/ide-answers.md#a-05"]
  - id: C6
    text: "In the MVP every user change is recorded with the actor `staff`."
    cites: ["context/glossary.md#actor"]
  - id: C7
    text: "`appointment_event` records every appointment change with time and actor."
    cites: ["context/data-model.md#appointments"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown:
  - {id: U-1, blocking: false}
  - {id: U-2, blocking: false}
questions: []
resolves:
  - id: F-1
    how: "S-1 AC1 and AC2 give the end time and check one minute either side of 24h after start, before 24h after end."
stories:
  - id: S-1
    title: Past Scheduled appointments become Stale 24h after start
    trace: [REQ-1, REQ-2, REQ-5]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment from 01:00 to 02:00 local on 10 March (Asia/Kolkata = UTC+05:30, so 19:30 to 20:30 UTC on 9 March) that was never marked Completed or rescheduled, when the time reaches 01:01 local on 11 March (19:31 UTC on 10 March, just past 24h after start and still before 02:00 local on 11 March, which is 24h after its end), then its status is Stale."
      - id: AC2
        text: "Given the same Scheduled appointment from 01:00 to 02:00 local on 10 March, when the time is 00:59 local on 11 March (19:29 UTC on 10 March, just before 24h after start, on the local side of midnight), then its status is still Scheduled."
      - id: AC3
        text: "Given a Cancelled appointment that started 10:00 local on 10 March, when the time reaches 11:00 local on 11 March, then its status is still Cancelled, not Stale."
      - id: AC4
        text: "Given a No-show appointment that started 10:00 local on 10 March, when the time reaches 11:00 local on 11 March, then its status is still No-show, not Stale."
  - id: S-2
    title: Completed or rescheduled appointments within 24h are not Stale
    trace: [REQ-3, REQ-4]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment starting 10:00 local on 10 March, when staff mark it Completed at 09:00 local on 11 March (before 24h after start), then at 11:00 local on 11 March its status is Completed, not Stale."
      - id: AC2
        text: "Given a Scheduled appointment starting 10:00 local on 10 March, when staff reschedule it at 09:00 local on 11 March to 10:00 local on 12 March, then at 11:00 local on 11 March its status is Scheduled with the new start 10:00 local on 12 March, not Stale."
  - id: S-3
    title: Staff can still change a Stale appointment
    trace: [REQ-6]
    acceptance_criteria:
      - id: AC1
        text: "Given a Stale appointment, when staff mark it Completed, then its status is Completed."
      - id: AC2
        text: "Given a Stale appointment, when staff mark it No-show, then its status is No-show."
      - id: AC3
        text: "Given a Stale appointment, when staff cancel it with a reason, then its status is Cancelled and the reason is stored."
      - id: AC4
        text: "Given a Stale appointment, when staff reschedule it to a free future slot, then the change is accepted and the appointment shows the new start time."
  - id: S-4
    title: Stale change shows in appointment history by the system actor
    trace: [REQ-7, REQ-8]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment that is marked Stale, when staff open its appointment history, then the latest event is the change to Stale with its time and actor system, and the appointment's updated_by is system."
      - id: AC2
        text: "Given a Stale appointment, when staff mark it Completed, then its appointment history shows that event with actor staff after the Stale event with actor system."
---
# Stories: HMS-34

## Stories

### S-1 Past Scheduled appointments become Stale 24h after start
Traces REQ-1, REQ-2, REQ-5 (C1, C2, C3).
- AC1: Given a Scheduled appointment from 01:00 to 02:00 local on 10 March (Asia/Kolkata = UTC+05:30, so 19:30 to 20:30 UTC on 9 March) that was never marked Completed or rescheduled, when the time reaches 01:01 local on 11 March (19:31 UTC on 10 March, just past 24h after start and still before 02:00 local on 11 March, which is 24h after its end), then its status is Stale.
- AC2: Given the same appointment, when the time is 00:59 local on 11 March (19:29 UTC on 10 March, just before 24h after start, on the local side of midnight), then its status is still Scheduled.
- Resolves F-1: S-1 AC1 and AC2 give the end time and check one minute either side of 24h after start, before 24h after end.
- AC3: Given a Cancelled appointment that started 10:00 local on 10 March, when the time reaches 11:00 local on 11 March, then it is still Cancelled, not Stale.
- AC4: Given a No-show appointment that started 10:00 local on 10 March, when the time reaches 11:00 local on 11 March, then it is still No-show, not Stale.
- The Completed partition is covered by S-2 AC1.

### S-2 Completed or rescheduled appointments within 24h are not Stale
Traces REQ-3, REQ-4 (C1).
- AC1: Given a Scheduled appointment starting 10:00 local on 10 March, when staff mark it Completed at 09:00 local on 11 March, then at 11:00 local on 11 March it is Completed, not Stale.
- AC2: Given a Scheduled appointment starting 10:00 local on 10 March, when staff reschedule it at 09:00 local on 11 March to 10:00 local on 12 March, then at 11:00 local on 11 March it is Scheduled with the new start, not Stale.

### S-3 Staff can still change a Stale appointment
Traces REQ-6 (C4).
- AC1: Given a Stale appointment, when staff mark it Completed, then its status is Completed.
- AC2: Given a Stale appointment, when staff mark it No-show, then its status is No-show.
- AC3: Given a Stale appointment, when staff cancel it with a reason, then its status is Cancelled and the reason is stored.
- AC4: Given a Stale appointment, when staff reschedule it to a free future slot, then the change is accepted and the appointment shows the new start time. Its status after a reschedule is still open (U-2).

### S-4 Stale change shows in appointment history by the system actor
Traces REQ-7, REQ-8 (C5, C6, C7).
- AC1: Given a Scheduled appointment that is marked Stale, when staff open its appointment history, then the latest event is the change to Stale with its time and actor system, and the appointment's updated_by is system.
- AC2: Given a Stale appointment, when staff mark it Completed, then its history shows that event with actor staff after the Stale event with actor system.

## Known
- S-1: built from known REQ-1, REQ-2 and REQ-5 (window from A-01, scope confirmed in A-03).
- S-2: built from known REQ-3 and REQ-4 (window from A-01).
- S-3: built from known REQ-6 (decided in A-02).
- S-4: built from known REQ-7 and REQ-8 (decided in A-04 and A-05).

## Assumed
None.

## Unknown
- U-1 (non-blocking): Stale has no glossary entry; still open as runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-04.
- U-2 (non-blocking): the status of a Stale appointment after staff reschedule it; still open as runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05. S-3 AC4 checks only that the reschedule is accepted.

## Open questions
None new. The open questions of this run stay where they are: runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-04 (non-blocking, tech lead) and runs/run_01M8JWN358QM3JHV77QADNAFPA/open-questions.md#q-05 (non-blocking, product owner).
