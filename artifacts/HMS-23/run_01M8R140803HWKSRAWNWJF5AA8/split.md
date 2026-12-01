---
schema: stories.v1
run_id: run_01M8R140803HWKSRAWNWJF5AA8
step: split
attempt: 1
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md
    sha256: 8f285998d614b1c0f9fb0feebbba801f60fe87cc0781b1abffcd9beb6206c92c
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Today, now and slot times use the hospital time zone `Asia/Kolkata`."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md#item:REQ-21"]
  - id: C2
    text: "In the day schedule a slot with no appointment whose start is at or before now is `PAST`, not FREE."
    cites: ["sample-system:api/src/services/doctorService.ts#L161"]
  - id: C3
    text: "A Cancelled appointment's slot becomes `free again`."
    cites: ["context/glossary.md#cancelled"]
  - id: C4
    text: "The Period options are Today, Last 7 days and `Last 30 days`."
    cites: ["context/glossary.md#period"]
  - id: C5
    text: "The dashboard's upcoming list shows the `next 10` appointments."
    cites: ["artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md#claim:C11"]
  - id: C6
    text: "A doctor whose slots today have all passed is still listed and shows `Fully booked`."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-01", "artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md#item:REQ-13"]
  - id: C7
    text: "An Inactive department's name is followed by `(Inactive)`."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-02", "artifacts/HMS-23/run_01M8R140803HWKSRAWNWJF5AA8/req.md#item:REQ-4"]
  - id: C8
    text: "The section has `No cap, all rows`."
    cites: ["runs/run_01M8R140803HWKSRAWNWJF5AA8/ide-answers.md#a-03"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown: []
questions: []
stories:
  - id: S-1
    title: See which doctors are on duty today
    trace: [REQ-1, REQ-2, REQ-15, REQ-16, REQ-20, REQ-21]
    acceptance_criteria:
      - id: AC1
        text: "Given Active doctor A has an availability block on today's weekday and Active doctor B has none on today's weekday, when staff open the dashboard, then a section \"On duty today\" appears below the tiles with a row for A and no row for B."
      - id: AC2
        text: "Given Inactive doctor C has an availability block today with more free slots than any Active doctor, when staff open the dashboard, then C has no row in \"On duty today\"."
      - id: AC3
        text: "Given now is 04:30 on a Tuesday in Asia/Kolkata (UTC+05:30, so 23:00 UTC on Monday, before 05:30 local), Active doctor D has availability only on Tuesday and Active doctor E only on Monday, when staff open the dashboard, then D is listed and E is not."
      - id: AC4
        text: "Given no Active doctor has any slot today, when staff open the dashboard, then the section shows \"No doctors on duty today\" and no rows."
      - id: AC5
        text: "Given eleven Active doctors have slots today, when staff open the dashboard, then all of them are listed, including the 11th, one past the next 10 limit of the upcoming appointments list."
  - id: S-2
    title: Each row shows the doctor's day at a glance
    trace: [REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-18]
    acceptance_criteria:
      - id: AC1
        text: "Given now is 09:45 hospital time and Active doctor A has slots today at 09:00 (Scheduled appointment), 09:30 (no appointment), 10:00 (Scheduled appointment), 10:30 (no appointment) and 11:00 (no appointment), when staff open the dashboard, then A's row shows A's name, A's department, booked 2, free 2 (09:30 has passed, so it is not free) and next free slot 10:30."
      - id: AC2
        text: "Given doctor A's slot at 11:00 today had an appointment that is now Cancelled, when staff open the dashboard and then A's day schedule for today, then the row's booked and free numbers equal the day schedule's Booked and Free slots, with 11:00 counted as free."
      - id: AC3
        text: "Given on-duty doctor F belongs to an Inactive department, when staff open the dashboard, then F's row shows the department name followed by \" (Inactive)\"."
      - id: AC4
        text: "Given on-duty doctor A has a phone number and an email address, when staff open the dashboard, then A's row shows neither."
  - id: S-3
    title: Doctors with no free slot left show Fully booked
    trace: [REQ-2, REQ-9, REQ-10, REQ-13]
    acceptance_criteria:
      - id: AC1
        text: "Given now is 09:45 hospital time and every slot of doctor G that starts after now has a Scheduled appointment, when staff open the dashboard, then G's row shows free 0 and \"Fully booked\" instead of a time."
      - id: AC2
        text: "Given now is 18:00 hospital time and doctor H's only availability block today ended at 13:00 with no appointments, when staff open the dashboard, then H is listed with booked 0, free 0 and \"Fully booked\"."
      - id: AC3
        text: "Given now is exactly 10:30 hospital time and doctor A's slots at 10:30 and 11:00 have no appointment, when staff open the dashboard, then A's next free slot is 11:00, not 10:30, and the 10:30 slot is not counted as free."
  - id: S-4
    title: Doctors with most room come first
    trace: [REQ-11, REQ-12]
    acceptance_criteria:
      - id: AC1
        text: "Given on-duty doctor J has free 3 and on-duty doctor K has free 5, when staff open the dashboard, then K's row is above J's row."
      - id: AC2
        text: "Given on-duty doctors X and Y both have free 2 and Y's name sorts before X's name alphabetically, when staff open the dashboard, then Y's row is above X's row."
      - id: AC3
        text: "Given on-duty doctor G is Fully booked (free 0) and on-duty doctor L has free 1, when staff open the dashboard, then L's row is above G's row."
  - id: S-5
    title: Open a doctor's day schedule from the section
    trace: [REQ-14, REQ-21]
    acceptance_criteria:
      - id: AC1
        text: "Given now is 02:00 on 10 March in Asia/Kolkata (UTC+05:30, so 20:30 UTC on 9 March, before 05:30 local) and doctor A is on duty, when staff select A's name in the section, then A's doctor page opens with the day schedule showing 10 March."
  - id: S-6
    title: The rest of the dashboard stays as it was
    trace: [REQ-17, REQ-19]
    acceptance_criteria:
      - id: AC1
        text: "Given the Period selector is set to Last 30 days, when staff open the dashboard, then the \"On duty today\" rows are the same as with the Period set to Today."
      - id: AC2
        text: "Given there are Scheduled appointments starting after now and doctors on duty, when staff open the dashboard, then the tiles and the upcoming appointments list show the same values and links as before this change."
      - id: AC3
        text: "Given there are no appointments starting after now and no doctor on duty, when staff open the dashboard, then the tiles and the upcoming appointments list look the same as before this change."
---
# Stories: HMS-23

## Stories

**S-1 See which doctors are on duty today** (REQ-1, REQ-2, REQ-15, REQ-16, REQ-20, REQ-21)
- AC1: Given Active doctor A has an availability block on today's weekday and Active doctor B has none, when staff open the dashboard, then "On duty today" appears below the tiles with a row for A and none for B.
- AC2: Given Inactive doctor C has an availability block today with more free slots than any Active doctor, when staff open the dashboard, then C has no row.
- AC3: Given now is 04:30 on a Tuesday in Asia/Kolkata (UTC+05:30, so 23:00 UTC on Monday, before 05:30 local), D available only Tuesday and E only Monday, then D is listed and E is not.
- AC4: Given no Active doctor has any slot today, then the section shows "No doctors on duty today" and no rows.
- AC5: Given eleven Active doctors have slots today, then all are listed, including the 11th, one past the next 10 limit of the upcoming list (no cap, per A-03).

**S-2 Each row shows the doctor's day at a glance** (REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-18)
- AC1: At 09:45, with slots 09:00 (booked), 09:30 (empty), 10:00 (booked), 10:30 and 11:00 (empty), A's row shows name, department, booked 2, free 2 (09:30 has passed) and next free 10:30.
- AC2: With an appointment at 11:00 Cancelled, the row's numbers equal the day schedule's Booked and Free, and 11:00 counts as free.
- AC3: A doctor in an Inactive department shows the department name followed by " (Inactive)".
- AC4: The row shows neither the doctor's phone nor email.

**S-3 Doctors with no free slot left show Fully booked** (REQ-2, REQ-9, REQ-10, REQ-13)
- AC1: At 09:45, every later slot of G booked: free 0 and "Fully booked" instead of a time.
- AC2: At 18:00, H's only block ended at 13:00 with no appointments: H is listed with booked 0, free 0, "Fully booked".
- AC3: At exactly 10:30, with 10:30 and 11:00 empty: next free slot is 11:00, and 10:30 is not counted as free.

**S-4 Doctors with most room come first** (REQ-11, REQ-12)
- AC1: K (free 5) is above J (free 3).
- AC2: X and Y both free 2, Y's name sorts first: Y is above X.
- AC3: L (free 1) is above Fully booked G (free 0).

**S-5 Open a doctor's day schedule from the section** (REQ-14, REQ-21)
- AC1: At 02:00 on 10 March in Asia/Kolkata (20:30 UTC on 9 March, before 05:30 local), selecting A's name opens A's page with the day schedule on 10 March.

**S-6 The rest of the dashboard stays as it was** (REQ-17, REQ-19)
- AC1: With Period Last 30 days, the section's rows match those with Period Today.
- AC2: With upcoming appointments and doctors on duty, tiles and the upcoming list show the same values and links as before.
- AC3: With no upcoming appointments and no doctor on duty, tiles and the upcoming list look the same as before.

Defaults (not questions): doctors in the scenarios are named by letters, and S-4 AC2 states only the alphabetical order, so no names are invented. Trade-off: testers pick real seed names that meet the order.

## Known
- S-1: built from known REQ-1, REQ-2, REQ-15, REQ-16, REQ-20 (C8) and REQ-21 (C1).
- S-2: built from known REQ-3 to REQ-10 and REQ-18; slot states follow the day schedule (C2), Cancelled slots are free again (C3), Inactive department marker (C7).
- S-3: built from known REQ-2, REQ-9, REQ-10 and REQ-13, including finished shifts (C6) and a slot starting exactly now being `PAST` (C2).
- S-4: built from known REQ-11 and REQ-12.
- S-5: built from known REQ-14 and REQ-21 (C1).
- S-6: built from known REQ-17 (C4) and REQ-19; the upcoming list is the next 10 (C5).

## Assumed
None.

## Unknown
None.

## Open questions
None.
