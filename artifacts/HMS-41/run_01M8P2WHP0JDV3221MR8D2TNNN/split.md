---
schema: stories.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/req.md
  sha256: 727a542b9c8cc438e947524f9e951be2bb553c5544f095544a1c399e032c5042
- path: context/glossary.md
  sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
- id: C1
  text: "The patient API builds `registeredAt` from the patient record's creation time."
  cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
- id: C2
  text: "The patient page details list has a `Date of birth` row today."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L49"]
- id: C3
  text: "The app's date-and-time format comes from the `dateTime` helper."
  cites: ["sample-system:web/src/lib/format.ts#L21"]
- id: C4
  text: "The hospital time zone is `Asia/Kolkata`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/req.md#item:REQ-5"]
- id: C5
  text: "The patient list ends with a `Next appointment` column."
  cites: ["sample-system:web/src/pages/PatientsPage.tsx#L66"]
- id: C6
  text: "The patient page shows Delete only when `p.appointments.length === 0`."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L44"]
- id: C7
  text: "An `Inactive` patient is kept for history but not offered for new use."
  cites: ["context/glossary.md#inactive"]
- id: C8
  text: "`Medical history` is blood group, allergies, chronic conditions, current medications and notes."
  cites: ["context/glossary.md#medical-history"]
- id: C9
  text: "Registered on shows the record creation time, as decided in `A-01`."
  cites: ["runs/run_01M8P2WHP0JDV3221MR8D2TNNN/ide-answers.md#a-01"]
resolves:
- id: F-1
  how: "S-3 AC1 now seeds all five medical history fields, including chronic conditions and current medications."
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [S-1, S-2, S-3]
assumed: []
unknown: []
questions: []
stories:
- id: S-1
  title: Patient page shows when the patient was registered
  trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7]
  acceptance_criteria:
  - id: AC1
    text: "Given an Active patient whose registeredAt is 2026-10-01T04:30:00Z, when staff open the patient page, then the details list shows a row \"Registered on\" directly after the \"Date of birth\" row, with the value \"01 Oct 2026, 10:00\"."
  - id: AC2
    text: "Given the browser runs in UTC and a patient whose registeredAt is 2026-10-01T20:00:00Z (Asia/Kolkata = UTC+05:30, so this is 01:30 local on 2 October, just after hospital midnight, while the UTC date is still 1 October), when staff open the patient page, then the \"Registered on\" row shows \"02 Oct 2026, 01:30\", not \"01 Oct 2026, 20:00\"."
  - id: AC3
    text: "Given the browser runs in UTC and a patient whose registeredAt is 2026-10-01T18:00:00Z (Asia/Kolkata = UTC+05:30, so this is 23:30 local on 1 October, just before hospital midnight), when staff open the patient page, then the \"Registered on\" row shows \"01 Oct 2026, 23:30\"."
  - id: AC4
    text: "Given an Inactive patient whose registeredAt is 2026-10-01T04:30:00Z, when staff open that patient's page, then the \"Registered on\" row is shown after \"Date of birth\" with the value \"01 Oct 2026, 10:00\"."
- id: S-2
  title: API, patient list, patient form and the rest of the patient page are unchanged
  trace: [REQ-8, REQ-9, REQ-10, REQ-11]
  acceptance_criteria:
  - id: AC1
    text: "Given any patient, when a client calls the patient API for that patient, then the response has the same fields and values as before the change, with registeredAt still a UTC ISO instant."
  - id: AC2
    text: "Given patients exist, when staff open the patient list, then its columns are still Code, Name, Age, Gender, Phone, Status and Next appointment, with no registration column."
  - id: AC3
    text: "Given staff open the patient form to add or edit a patient, when they save it, then the form shows no registration field and sends the same request as before."
  - id: AC4
    text: "Given a patient with appointments, when staff open the patient page, then the heading, the Date of birth, Gender, Phone, Email, Address and Emergency contact rows, the Medical history section and the Appointments table show as before, and Delete is not shown."
  - id: AC5
    text: "Given a patient with no appointments, when staff open the patient page, then the Book appointment, Edit and Delete actions show as before and Delete still removes the patient."
- id: S-3
  title: No medical history or contact details on other pages
  trace: [REQ-12, REQ-13]
  acceptance_criteria:
  - id: AC1
    text: "Given a patient with a blood group, allergies, chronic conditions, current medications and notes recorded, when staff open the patient list, the dashboard, the doctor page and the appointment list, then none of them shows any of that medical history."
  - id: AC2
    text: "Given a patient with an email, address and emergency contact recorded, when staff open the patient list, the dashboard, the doctor page and the appointment list, then none of them shows the email, address or emergency contact."
---
# Stories: HMS-41

## Stories

### S-1 Patient page shows when the patient was registered
Traces: REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7.
The value is the record creation time (`registeredAt`, decided in A-01), in the hospital time zone
Asia/Kolkata and the app's existing date-and-time format.
- AC1: Given an Active patient whose registeredAt is 2026-10-01T04:30:00Z, when staff open the
  patient page, then the details list shows a row "Registered on" directly after the "Date of
  birth" row, with the value "01 Oct 2026, 10:00".
- AC2: Given the browser runs in UTC and a patient whose registeredAt is 2026-10-01T20:00:00Z
  (Asia/Kolkata = UTC+05:30, so this is 01:30 local on 2 October, just after hospital midnight,
  while the UTC date is still 1 October), when staff open the patient page, then the
  "Registered on" row shows "02 Oct 2026, 01:30", not "01 Oct 2026, 20:00".
- AC3: Given the browser runs in UTC and a patient whose registeredAt is 2026-10-01T18:00:00Z
  (Asia/Kolkata = UTC+05:30, so this is 23:30 local on 1 October, just before hospital midnight),
  when staff open the patient page, then the "Registered on" row shows "01 Oct 2026, 23:30".
- AC4: Given an Inactive patient whose registeredAt is 2026-10-01T04:30:00Z, when staff open that
  patient's page, then the "Registered on" row is shown after "Date of birth" with the value
  "01 Oct 2026, 10:00".

### S-2 API, patient list, patient form and the rest of the patient page are unchanged
Traces: REQ-8, REQ-9, REQ-10, REQ-11.
- AC1: Given any patient, when a client calls the patient API for that patient, then the response
  has the same fields and values as before the change, with registeredAt still a UTC ISO instant.
- AC2: Given patients exist, when staff open the patient list, then its columns are still Code,
  Name, Age, Gender, Phone, Status and Next appointment, with no registration column.
- AC3: Given staff open the patient form to add or edit a patient, when they save it, then the
  form shows no registration field and sends the same request as before.
- AC4: Given a patient with appointments, when staff open the patient page, then the heading, the
  Date of birth, Gender, Phone, Email, Address and Emergency contact rows, the Medical history
  section and the Appointments table show as before, and Delete is not shown.
- AC5: Given a patient with no appointments, when staff open the patient page, then the Book
  appointment, Edit and Delete actions show as before and Delete still removes the patient.

### S-3 No medical history or contact details on other pages
Traces: REQ-12, REQ-13.
- AC1: Given a patient with a blood group, allergies, chronic conditions, current medications and
  notes recorded, when staff open the patient list, the dashboard, the doctor page and the
  appointment list, then none of them shows any of that medical history.

Resolves F-1: S-3 AC1 now seeds all five medical history fields, including chronic conditions and current medications.
- AC2: Given a patient with an email, address and emergency contact recorded, when staff open the
  patient list, the dashboard, the doctor page and the appointment list, then none of them shows
  the email, address or emergency contact.

## Known
- S-1: built from known REQ-1 to REQ-7 (ticket acceptance criteria 1 to 3 and answer A-01).
- S-2: built from known REQ-8 to REQ-11 (ticket acceptance criterion 4).
- S-3: built from known REQ-12 and REQ-13 (ticket acceptance criterion 5).

## Assumed
None.

## Unknown
None.

## Open questions
None.
