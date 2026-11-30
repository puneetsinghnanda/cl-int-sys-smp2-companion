---
schema: stories.v1
run_id: run_01M8P1T168Q555GDCGKXS5E1NJ
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/req.md
    sha256: 0eb87e1f3972cd94f0e7e684f1240a2653d461dd084c2da09747e183539ec606
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
resolves:
  - id: F-1
    how: "Every S-2 criterion now sets up a doctor whose specialization, department and fee all changed after booking."
  - id: F-2
    how: "The fee criterion now uses ₹1,500.00, so a formatter without en-IN digit grouping fails it."
  - id: F-3
    how: "S-4 AC5 now covers a Scheduled appointment whose start time has not passed."
claims:
  - id: C1
    text: "The fee helper turns paise into text such as `₹500.00`."
    cites: ["sample-system:web/src/lib/format.ts#L9"]
  - id: C2
    text: "The doctor page appends ` (Inactive)` to an Inactive specialization or department."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C3
    text: "The doctor page shows the doctor's `Email`, a contact detail."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L77"]
  - id: C4
    text: "Medical history includes `allergies`."
    cites: ["context/glossary.md#medical-history"]
  - id: C5
    text: "A Scheduled appointment's actions include `Mark no-show`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L79"]
  - id: C6
    text: "A closed appointment shows that it `can no longer be changed`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L82"]
  - id: C7
    text: "A Cancelled appointment shows its `Cancellation reason`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L66"]
  - id: C8
    text: "Inactive specializations and departments are marked as decided in `a-01`."
    cites: ["runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-01"]
  - id: C9
    text: "The fee helper formats rupees with `toLocaleString('en-IN'`, which groups thousands."
    cites: ["sample-system:web/src/lib/format.ts#L11"]
  - id: C10
    text: "Before the start time, Mark completed and Mark no-show are disabled with the title `Available once the start time has passed`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L76"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
stories:
  - id: S-1
    title: See the doctor's specialization, department and fee on the appointment page
    trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-8]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment whose doctor has an Active specialization, when front-desk staff open the appointment page, then \"Specialization\" appears below \"Doctor\" with that specialization's name."
      - id: AC2
        text: "Given a Scheduled appointment whose doctor has an Active department, when front-desk staff open the appointment page, then \"Department\" appears below \"Doctor\" with that department's name."
      - id: AC3
        text: "Given a Scheduled appointment whose doctor's fee shows as ₹1,500.00 on the doctors list (the fee helper uses toLocaleString('en-IN') with two decimals, so 1500 rupees prints with a thousands comma), when front-desk staff open the appointment page, then \"Consultation fee\" appears below \"Doctor\" as ₹1,500.00, not as ₹1500.00, not as the paise number and not without decimals."
      - id: AC4
        text: "Given the appointment page shows the doctor's details, when front-desk staff select the doctor's name, then the doctor page of that doctor opens."
  - id: S-2
    title: Doctor details stay current for closed appointments and Inactive doctors
    trace: [REQ-5, REQ-6]
    acceptance_criteria:
      - id: AC1
        text: "Given a Scheduled appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking."
      - id: AC2
        text: "Given a Completed appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking."
      - id: AC3
        text: "Given a Cancelled appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking."
      - id: AC4
        text: "Given a No-show appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking."
      - id: AC5
        text: "Given an appointment whose doctor was made Inactive and had their specialization, department and fee changed after booking, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee are still shown with the doctor's current values."
  - id: S-3
    title: Mark an Inactive specialization or department
    trace: [REQ-7]
    acceptance_criteria:
      - id: AC1
        text: "Given an appointment whose doctor's specialization is Inactive and department is Active, when front-desk staff open the appointment page, then the specialization name is followed by \" (Inactive)\" and the department name has no marker."
      - id: AC2
        text: "Given an appointment whose doctor's department is Inactive and specialization is Active, when front-desk staff open the appointment page, then the department name is followed by \" (Inactive)\" and the specialization name has no marker."
  - id: S-4
    title: Nothing else on the appointment page changes
    trace: [REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
    acceptance_criteria:
      - id: AC1
        text: "Given an appointment whose doctor has a phone and an email recorded, when front-desk staff open the appointment page, then neither the doctor's phone nor email appears on it."
      - id: AC2
        text: "Given an appointment whose patient has allergies and current medications recorded, when front-desk staff open the appointment page, then no part of the patient's medical history appears on it."
      - id: AC3
        text: "Given a Scheduled appointment whose start time has passed, when front-desk staff open the appointment page, then Reschedule, Cancel appointment, Mark completed and Mark no-show are shown and enabled as before."
      - id: AC4
        text: "Given a Cancelled appointment with a cancellation reason and a history of Booked then Cancelled, when front-desk staff open the appointment page, then When, Doctor, Patient, Reason for visit, Cancellation reason, the closed message and both history entries are shown as before, and no action buttons appear."
      - id: AC5
        text: "Given a Scheduled appointment whose start time has not passed, when front-desk staff open the appointment page, then Reschedule and Cancel appointment are enabled and Mark completed and Mark no-show are disabled with the hint \"Available once the start time has passed\", as before."
---
# Stories: HMS-31

## Stories

**S-1 See the doctor's specialization, department and fee on the appointment page** (REQ-1, REQ-2, REQ-3, REQ-4, REQ-8)
- AC1: Given a Scheduled appointment whose doctor has an Active specialization, when front-desk staff open the appointment page, then "Specialization" appears below "Doctor" with that specialization's name.
- AC2: Given a Scheduled appointment whose doctor has an Active department, when front-desk staff open the appointment page, then "Department" appears below "Doctor" with that department's name.
- AC3: Given a Scheduled appointment whose doctor's fee shows as ₹1,500.00 on the doctors list (the fee helper uses toLocaleString('en-IN') with two decimals, so 1500 rupees prints with a thousands comma), when front-desk staff open the appointment page, then "Consultation fee" appears below "Doctor" as ₹1,500.00, not as ₹1500.00, not as the paise number and not without decimals.
- AC4: Given the appointment page shows the doctor's details, when front-desk staff select the doctor's name, then the doctor page of that doctor opens.

**S-2 Doctor details stay current for closed appointments and Inactive doctors** (REQ-5, REQ-6)
- AC1: Given a Scheduled appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking.
- AC2: Given a Completed appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking.
- AC3: Given a Cancelled appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking.
- AC4: Given a No-show appointment booked before the doctor's specialization, department and fee were all changed, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee show the doctor's current values, not the ones at booking.
- AC5: Given an appointment whose doctor was made Inactive and had their specialization, department and fee changed after booking, when front-desk staff open the appointment page, then Specialization, Department and Consultation fee are still shown with the doctor's current values.

**S-3 Mark an Inactive specialization or department** (REQ-7)
- AC1: Given an appointment whose doctor's specialization is Inactive and department is Active, when front-desk staff open the appointment page, then the specialization name is followed by " (Inactive)" and the department name has no marker.
- AC2: Given an appointment whose doctor's department is Inactive and specialization is Active, when front-desk staff open the appointment page, then the department name is followed by " (Inactive)" and the specialization name has no marker.

**S-4 Nothing else on the appointment page changes** (REQ-9, REQ-10, REQ-11, REQ-12, REQ-13)
- AC1: Given an appointment whose doctor has a phone and an email recorded, when front-desk staff open the appointment page, then neither the doctor's phone nor email appears on it.
- AC2: Given an appointment whose patient has allergies and current medications recorded, when front-desk staff open the appointment page, then no part of the patient's medical history appears on it.
- AC3: Given a Scheduled appointment whose start time has passed, when front-desk staff open the appointment page, then Reschedule, Cancel appointment, Mark completed and Mark no-show are shown and enabled as before.
- AC4: Given a Cancelled appointment with a cancellation reason and a history of Booked then Cancelled, when front-desk staff open the appointment page, then When, Doctor, Patient, Reason for visit, Cancellation reason, the closed message and both history entries are shown as before, and no action buttons appear.
- AC5: Given a Scheduled appointment whose start time has not passed, when front-desk staff open the appointment page, then Reschedule and Cancel appointment are enabled and Mark completed and Mark no-show are disabled with the hint "Available once the start time has passed", as before.

Resolved from review:
- F-1: Every S-2 criterion now sets up a doctor whose specialization, department and fee all changed after booking.
- F-2: The fee criterion now uses ₹1,500.00, so a formatter without en-IN digit grouping fails it.
- F-3: S-4 AC5 now covers a Scheduled appointment whose start time has not passed.

## Known
- S-1: built from known REQ-1 to REQ-4 and REQ-8; the fee format follows the fee helper (C1), which groups thousands the en-IN way (C9).
- S-2: built from known REQ-5 and REQ-6; covers every status (Scheduled, Completed, Cancelled, No-show) and an Inactive doctor, each with all three values changed since booking.
- S-3: built from known REQ-7, decided by runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-01 (C8), matching the doctor page (C2).
- S-4: built from known REQ-9 to REQ-13; covers doctor contact details (C3), medical history (C4), the started and not-yet-started Scheduled partitions (C5, C10) and the closed partition with its message and cancellation reason (C6, C7).

## Assumed
None.

## Unknown
None.

## Open questions
None.
