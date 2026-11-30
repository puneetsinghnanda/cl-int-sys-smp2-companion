---
schema: stories.v1
run_id: run_01M8NTJB48ZB6XSST70VDG5CC4
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/req.md
    sha256: 172ec3c879a1cc207c36c19e0e63b706b45a5a73930508d1302c76f09a10584a
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The fee helper `rupees` prints ₹ with two decimals using en-IN grouping."
    cites: ["sample-system:web/src/lib/format.ts#L11"]
  - id: C2
    text: "The helper's own example is 50000 paise printed as `₹500.00`."
    cites: ["sample-system:web/src/lib/format.ts#L9"]
  - id: C3
    text: "Fees are stored and sent as integer `paise`."
    cites: ["context/glossary.md#paise"]
  - id: C4
    text: "A closed appointment page shows `This appointment is closed and can no longer be changed.`"
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L82"]
  - id: C5
    text: "A Scheduled appointment page offers the `Reschedule` action among its actions."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L74"]
  - id: C6
    text: "A Cancelled appointment page shows a `Cancellation reason` row."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L66"]
  - id: C7
    text: "An Inactive specialization or department is shown with ` (Inactive)` appended, decided in the IDE."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/req.md#item:REQ-11", "runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-01"]
  - id: C8
    text: "An Inactive doctor gets `No marker` next to the name on the appointment page, decided in the IDE."
    cites: ["runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-02"]
  - id: C9
    text: "A doctor record carries the contact field `phone` and an email."
    cites: ["sample-system:web/src/api/types.ts#L37"]
  - id: C10
    text: "A patient's `medicalHistory` holds blood group, allergies, chronic conditions, medications and notes."
    cites: ["sample-system:web/src/api/types.ts#L104"]
  - id: C11
    text: "The appointment page's history list labels a cancellation as `Cancelled`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L16"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "S-1 AC3 now uses a fee of one lakh rupees or more, where en-IN grouping differs from en-US."
stories:
  - id: S-1
    title: See the doctor's specialization, department and fee on the appointment page
    trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-7]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment whose doctor has an Active specialization, when front-desk staff open the appointment page, then a \"Specialization\" row directly below \"Doctor\" shows that doctor's specialization name."
      - id: AC2
        text: "Given a Scheduled appointment whose doctor has an Active department, when front-desk staff open the appointment page, then a \"Department\" row below \"Doctor\" shows that doctor's department name, not the specialization name."
      - id: AC3
        text: "Given a Scheduled appointment whose doctor's fee is 15000050 paise, when front-desk staff open the appointment page, then a \"Consultation fee\" row below \"Doctor\" shows \"₹1,50,000.50\", not \"₹150,000.50\" (15000050 / 100 = 150000.50, printed with ₹, en-IN lakh grouping and two decimals as `rupees` does on the doctors list)."
      - id: AC4
        text: "Given a Scheduled appointment whose doctor's fee is 50000 paise, when front-desk staff open the appointment page, then the \"Consultation fee\" row shows \"₹500.00\" with both decimals, not \"₹500\" (the `rupees` example: 50000 / 100 = 500.00)."
      - id: AC5
        text: "Given any appointment, when front-desk staff select the doctor's name in the \"Doctor\" row, then the doctor page of that appointment's doctor opens."
  - id: S-2
    title: Doctor details are current for closed appointments and Inactive doctors
    trace: [REQ-5, REQ-6, REQ-12]
    acceptance_criteria:
      - id: AC1
        text: "Given a Completed appointment whose doctor's fee was changed from 50000 to 60000 paise after the appointment was closed, when front-desk staff open the appointment page, then \"Consultation fee\" shows the current \"₹600.00\" (60000 / 100), not \"₹500.00\"."
      - id: AC2
        text: "Given a Cancelled appointment whose doctor was moved to another department after the cancellation, when front-desk staff open the appointment page, then \"Department\" shows the doctor's current department."
      - id: AC3
        text: "Given a No-show appointment whose doctor's specialization was changed after the appointment was closed, when front-desk staff open the appointment page, then \"Specialization\" shows the doctor's current specialization."
      - id: AC4
        text: "Given an appointment whose doctor is Inactive, when front-desk staff open the appointment page, then \"Specialization\", \"Department\" and \"Consultation fee\" are shown with the doctor's current values."
      - id: AC5
        text: "Given an appointment whose doctor is Inactive, when front-desk staff open the appointment page, then the \"Doctor\" row shows only the doctor's linked name, with no Inactive marker or badge next to it."
  - id: S-3
    title: Inactive specialization or department is marked on the appointment page
    trace: [REQ-11]
    acceptance_criteria:
      - id: AC1
        text: "Given an appointment whose doctor's specialization is Inactive and department is Active, when front-desk staff open the appointment page, then \"Specialization\" shows the name followed by \" (Inactive)\" and \"Department\" shows the name with no suffix."
      - id: AC2
        text: "Given an appointment whose doctor's department is Inactive and specialization is Active, when front-desk staff open the appointment page, then \"Department\" shows the name followed by \" (Inactive)\" and \"Specialization\" shows the name with no suffix."
  - id: S-4
    title: No sensitive data is added and the rest of the page is unchanged
    trace: [REQ-8, REQ-9, REQ-10]
    acceptance_criteria:
      - id: AC1
        text: "Given an appointment whose doctor has a phone number and an email recorded, when front-desk staff open the appointment page, then neither the doctor's phone number nor email appears on the page or in the appointment's API response."
      - id: AC2
        text: "Given an appointment whose patient has a blood group, allergies and current medications recorded, when front-desk staff open the appointment page, then none of the patient's medical history appears on the page or in the appointment's API response."
      - id: AC3
        text: "Given a Scheduled appointment whose start time has passed, when front-desk staff open the appointment page, then the \"Reschedule\", \"Cancel appointment\", \"Mark completed\" and \"Mark no-show\" actions are shown and enabled as before, and \"Mark completed\" still closes the appointment."
      - id: AC4
        text: "Given a Cancelled appointment that was rescheduled once before it was cancelled, when front-desk staff open the appointment page, then the \"Cancellation reason\" row, the closed notice \"This appointment is closed and can no longer be changed.\" and the History entries \"Booked\", \"Rescheduled\" and \"Cancelled\" are shown as before."
      - id: AC5
        text: "Given a Scheduled appointment whose start time is still in the future, when front-desk staff open the appointment page, then \"Mark completed\" and \"Mark no-show\" are shown disabled as before, and the When, Patient and Reason for visit rows are unchanged."
---
# Stories: HMS-31

## Stories

### S-1 See the doctor's specialization, department and fee on the appointment page
Traces REQ-1, REQ-2, REQ-3, REQ-4, REQ-7.
- AC1: Given a Scheduled appointment whose doctor has an Active specialization, when front-desk staff open the appointment page, then a "Specialization" row directly below "Doctor" shows that doctor's specialization name.
- AC2: Given a Scheduled appointment whose doctor has an Active department, when front-desk staff open the appointment page, then a "Department" row below "Doctor" shows that doctor's department name, not the specialization name.
- AC3: Given a Scheduled appointment whose doctor's fee is 15000050 paise, when front-desk staff open the appointment page, then a "Consultation fee" row below "Doctor" shows "₹1,50,000.50", not "₹150,000.50" (15000050 / 100 = 150000.50, printed with ₹, en-IN lakh grouping and two decimals as `rupees` does on the doctors list).
- AC4: Given a Scheduled appointment whose doctor's fee is 50000 paise, when front-desk staff open the appointment page, then the "Consultation fee" row shows "₹500.00" with both decimals, not "₹500" (the `rupees` example: 50000 / 100 = 500.00).
- AC5: Given any appointment, when front-desk staff select the doctor's name in the "Doctor" row, then the doctor page of that appointment's doctor opens.

### S-2 Doctor details are current for closed appointments and Inactive doctors
Traces REQ-5, REQ-6, REQ-12.
- AC1: Given a Completed appointment whose doctor's fee was changed from 50000 to 60000 paise after the appointment was closed, when front-desk staff open the appointment page, then "Consultation fee" shows the current "₹600.00" (60000 / 100), not "₹500.00".
- AC2: Given a Cancelled appointment whose doctor was moved to another department after the cancellation, when front-desk staff open the appointment page, then "Department" shows the doctor's current department.
- AC3: Given a No-show appointment whose doctor's specialization was changed after the appointment was closed, when front-desk staff open the appointment page, then "Specialization" shows the doctor's current specialization.
- AC4: Given an appointment whose doctor is Inactive, when front-desk staff open the appointment page, then "Specialization", "Department" and "Consultation fee" are shown with the doctor's current values.
- AC5: Given an appointment whose doctor is Inactive, when front-desk staff open the appointment page, then the "Doctor" row shows only the doctor's linked name, with no Inactive marker or badge next to it.

### S-3 Inactive specialization or department is marked on the appointment page
Traces REQ-11.
- AC1: Given an appointment whose doctor's specialization is Inactive and department is Active, when front-desk staff open the appointment page, then "Specialization" shows the name followed by " (Inactive)" and "Department" shows the name with no suffix.
- AC2: Given an appointment whose doctor's department is Inactive and specialization is Active, when front-desk staff open the appointment page, then "Department" shows the name followed by " (Inactive)" and "Specialization" shows the name with no suffix.

### S-4 No sensitive data is added and the rest of the page is unchanged
Traces REQ-8, REQ-9, REQ-10.
- AC1: Given an appointment whose doctor has a phone number and an email recorded, when front-desk staff open the appointment page, then neither the doctor's phone number nor email appears on the page or in the appointment's API response.
- AC2: Given an appointment whose patient has a blood group, allergies and current medications recorded, when front-desk staff open the appointment page, then none of the patient's medical history appears on the page or in the appointment's API response.
- AC3: Given a Scheduled appointment whose start time has passed, when front-desk staff open the appointment page, then the "Reschedule", "Cancel appointment", "Mark completed" and "Mark no-show" actions are shown and enabled as before, and "Mark completed" still closes the appointment.
- AC4: Given a Cancelled appointment that was rescheduled once before it was cancelled, when front-desk staff open the appointment page, then the "Cancellation reason" row, the closed notice "This appointment is closed and can no longer be changed." and the History entries "Booked", "Rescheduled" and "Cancelled" are shown as before.
- AC5: Given a Scheduled appointment whose start time is still in the future, when front-desk staff open the appointment page, then "Mark completed" and "Mark no-show" are shown disabled as before, and the When, Patient and Reason for visit rows are unchanged.

## Known
- S-1: built from known REQ-1, REQ-2, REQ-3, REQ-4 and REQ-7 (ticket acceptance criteria 1, 2 and 4).
- S-2: built from known REQ-5, REQ-6 (ticket criterion 3) and REQ-12 (IDE answer A-02).
- S-3: built from known REQ-11 (IDE answer A-01).
- S-4: built from known REQ-8, REQ-9 and REQ-10 (ticket criteria 5 and 6).

## Assumed
None

## Unknown
None. Note on status coverage: S-2 has no Scheduled case because S-1 AC1 to AC4 already show the
doctor's current values for a Scheduled appointment (covered by S-1 AC3), and S-2 is at the
five-criterion limit; S-2 covers the closed statuses Completed, Cancelled and No-show.

## Open questions
None

## Resolved findings
- F-1: S-1 AC3 now uses a fee of one lakh rupees or more, where en-IN grouping differs from en-US.
