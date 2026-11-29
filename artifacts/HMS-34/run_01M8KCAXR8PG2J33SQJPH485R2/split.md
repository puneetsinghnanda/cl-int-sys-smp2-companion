---
schema: stories.v1
run_id: run_01M8KCAXR8PG2J33SQJPH485R2
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-34/run_01M8KCAXR8PG2J33SQJPH485R2/req.md
    sha256: ba3529714b24ebba642d3caed302bebc567a6ed5bd0c819ac0164c0209ba8c4c
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Appointment status today is SCHEDULED, COMPLETED, CANCELLED or `NO_SHOW`."
    cites: ["context/data-model.md#appointments"]
  - id: C2
    text: "`appointment_event` records every appointment change with time and actor."
    cites: ["context/data-model.md#appointments"]
  - id: C3
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C4
    text: "A slot is free only inside the doctor's availability, in the future and not `overlapping` a Scheduled appointment."
    cites: ["context/intent-baseline.md#booking-rules"]
  - id: C5
    text: "A cancellation needs a `reason`."
    cites: ["context/glossary.md#cancelled"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "S-4 AC4 shows that cancelling a Stale appointment without a reason is refused."
stories:
  - id: S-1
    title: A Scheduled appointment left open for 24h after its start is marked Stale
    trace: [REQ-1, REQ-2, REQ-6, REQ-8]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment starting at 02:00 local on 11 November 2026 (Asia/Kolkata = UTC+05:30, so 20:30 UTC on 10 November; local date differs from UTC date), when the scheduled job runs at 02:01 local on 12 November (one minute past 24h after the start), then the appointment's status is Stale."
      - id: AC2
        text: "Given the same Scheduled appointment starting at 02:00 local on 11 November 2026, when the scheduled job runs at 01:59 local on 12 November (one minute before 24h after the start, but after local midnight of the next day), then the appointment is still Scheduled."
      - id: AC3
        text: "Given the job has marked the appointment of AC1 Stale, when staff open the appointment's history, then it shows one new appointment_event for the change to Stale with actor system and the time of the change."
      - id: AC4
        text: "Given a Scheduled appointment whose start is still in the future, when the scheduled job runs, then the appointment stays Scheduled and no appointment_event is written for it."
  - id: S-2
    title: An appointment closed within 24h of its start is never marked Stale
    trace: [REQ-3, REQ-5]
    acceptance_criteria:
      - id: AC1
        text: "Given an appointment starting at 02:00 local on 11 November 2026 that staff mark Completed at 06:00 local on 11 November, when the scheduled job runs at 02:01 local on 12 November, then its status stays Completed and no Stale event is written."
      - id: AC2
        text: "Given an appointment starting at 02:00 local on 11 November 2026 that staff mark No-show at 06:00 local on 11 November, when the scheduled job runs at 02:01 local on 12 November, then its status stays No-show and no Stale event is written."
      - id: AC3
        text: "Given an appointment starting at 02:00 local on 11 November 2026 that staff cancel with a reason at 06:00 local on 11 November, when the scheduled job runs at 02:01 local on 12 November, then its status stays Cancelled and no Stale event is written."
  - id: S-3
    title: A rescheduled appointment is judged against its new start
    trace: [REQ-4, REQ-10]
    acceptance_criteria:
      - id: AC1
        text: "Given an appointment starting at 02:00 local on 11 November 2026 that staff reschedule at 06:00 local on 11 November to 10:00 local on 15 November, when the scheduled job runs at 02:01 local on 12 November, then the appointment is still Scheduled at 10:00 local on 15 November."
      - id: AC2
        text: "Given the appointment of AC1 rescheduled to 10:00 local on 15 November 2026 and still Scheduled, when the scheduled job runs at 10:01 local on 16 November (one minute past 24h after the new start), then its status is Stale."
      - id: AC3
        text: "Given the appointment of AC1 rescheduled to 10:00 local on 15 November 2026 and still Scheduled, when the scheduled job runs at 09:59 local on 16 November (one minute before 24h after the new start), then it is still Scheduled."
  - id: S-4
    title: Staff can still close a Stale appointment
    trace: [REQ-7]
    acceptance_criteria:
      - id: AC1
        text: "Given a Stale appointment, when staff mark it Completed, then its status is Completed."
      - id: AC2
        text: "Given a Stale appointment, when staff mark it No-show, then its status is No-show."
      - id: AC3
        text: "Given a Stale appointment, when staff cancel it with a reason, then its status is Cancelled and the reason is stored."
      - id: AC4
        text: "Given a Stale appointment, when staff try to cancel it without a reason, then the cancellation is refused and the appointment stays Stale."
  - id: S-5
    title: Staff can reschedule a Stale appointment, which makes it Scheduled again
    trace: [REQ-7, REQ-11, REQ-12]
    acceptance_criteria:
      - id: AC1
        text: "Given a Stale appointment, when staff reschedule it to a free future slot inside the doctor's availability, then its status is Scheduled at the new time."
      - id: AC2
        text: "Given a Stale appointment and a future slot of the same doctor already held by another Scheduled appointment, when staff reschedule the Stale appointment to that slot, then the reschedule is refused as a conflict and the appointment stays Stale at its old time."
      - id: AC3
        text: "Given a Stale appointment whose patient already has a Scheduled appointment with another doctor at a future time, when staff reschedule the Stale appointment to an overlapping slot, then the reschedule is refused as a conflict and the appointment stays Stale."
      - id: AC4
        text: "Given a Stale appointment, when staff try to reschedule it to a slot in the past or outside the doctor's availability, then the reschedule is refused and the appointment stays Stale."
  - id: S-6
    title: The glossary defines Stale
    trace: [REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given the glossary after this change, when a reader looks up Stale, then it reads: a Scheduled appointment still not closed or rescheduled 24h after its start, marked by the system; it can still be completed, marked No-show, rescheduled or cancelled."
---
# Stories: HMS-34

## Stories

### S-1 A Scheduled appointment left open for 24h after its start is marked Stale
Traces REQ-1, REQ-2, REQ-6, REQ-8. The hospital time zone is `Asia/Kolkata` (C3), so the times below are local with the UTC instant given.
- AC1: Given a Scheduled appointment starting 02:00 local on 11 November 2026 (20:30 UTC on 10 November), when the job runs at 02:01 local on 12 November, then it is Stale.
- AC2: Given the same appointment, when the job runs at 01:59 local on 12 November, then it is still Scheduled. This catches an implementation that uses the local day boundary instead of 24h from the start.
- AC3: Given AC1, when staff open the history, then one `appointment_event` (C2) for the change to Stale is shown, with actor system.
- AC4: Given a Scheduled appointment in the future, when the job runs, then it stays Scheduled and no event is written.

### S-2 An appointment closed within 24h of its start is never marked Stale
Traces REQ-3, REQ-5. There is one case for each closed status in the data model (C1).
- AC1: Completed at 06:00 local on 11 November stays Completed when the job runs at 02:01 local on 12 November.
- AC2: No-show at 06:00 local stays No-show.
- AC3: Cancelled with a reason (C5) at 06:00 local stays Cancelled.

### S-3 A rescheduled appointment is judged against its new start
Traces REQ-4, REQ-10.
- AC1: Rescheduled within 24h to 10:00 local on 15 November, the job at 02:01 local on 12 November leaves it Scheduled.
- AC2: Still Scheduled at 10:01 local on 16 November, it becomes Stale.
- AC3: At 09:59 local on 16 November it is still Scheduled.

### S-4 Staff can still close a Stale appointment
Traces REQ-7.
- AC1: Stale → marked Completed → Completed.
- AC2: Stale → marked No-show → No-show.
- AC3: Stale → cancelled with a reason → Cancelled, with the reason stored.
- AC4: Stale → cancel without a reason (C5) → refused; it stays Stale.

Resolves F-1: S-4 AC4 shows that cancelling a Stale appointment without a reason is refused.

### S-5 Staff can reschedule a Stale appointment, which makes it Scheduled again
Traces REQ-7, REQ-11, REQ-12. The booking rules are in C4.
- AC1: Reschedule to a free future slot → Scheduled at the new time.
- AC2: Slot overlaps the doctor's other Scheduled appointment → refused as a conflict; it stays Stale.
- AC3: Slot overlaps the patient's other Scheduled appointment → refused as a conflict; it stays Stale.
- AC4: Slot in the past or outside the doctor's availability → refused; it stays Stale.

### S-6 The glossary defines Stale
Traces REQ-9.
- AC1: The glossary entry for Stale reads as the user approved it.

## Known
- S-1: built from the known requirements REQ-1, REQ-2, REQ-6 and REQ-8.
- S-2: built from REQ-3 and REQ-5 (known).
- S-3: built from REQ-4 and REQ-10 (known).
- S-4: built from REQ-7 (known).
- S-5: built from REQ-7, REQ-11 and REQ-12 (known).
- S-6: built from REQ-9 (known).

## Assumed
None.

## Unknown
None. Every requirement of the intent is known and covered.

## Open questions
None.
