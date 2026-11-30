---
schema: intent.v1
run_id: run_01M8NTJB48ZB6XSST70VDG5CC4
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md
    sha256: ffc5a5db0085a96bc752df5021764d54488a8e43f89d640885b7f381deaa581e
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The appointment page today shows the doctor as a link to the doctor page built from `a.doctor.fullName`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L59"]
  - id: C2
    text: "The appointment's doctor in the API response carries only id, code and `fullName`; no specialization, department or fee."
    cites: ["sample-system:web/src/api/types.ts#L51"]
  - id: C3
    text: "The doctors list shows the fee with `rupees(d.feePaise)`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L84"]
  - id: C4
    text: "The `rupees` helper prints ₹ with `minimumFractionDigits: 2` and maximum two decimals."
    cites: ["sample-system:web/src/lib/format.ts#L11"]
  - id: C5
    text: "The doctor page appends ` (Inactive)` to an Inactive specialization."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C6
    text: "The doctor page appends ` (Inactive)` to an Inactive department, using `d.department.status`."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L74"]
  - id: C7
    text: "The doctors list shows the plain `d.specialization.name` with no Inactive marker."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L82"]
  - id: C8
    text: "Fees are stored and sent as integer `paise`."
    cites: ["context/glossary.md#paise"]
  - id: C9
    text: "The hospital currency is `INR`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C10
    text: "`Medical history` appears only on the patient's own page."
    cites: ["context/intent-baseline.md#data-protection"]
  - id: C11
    text: "Doctors with appointments are made `Inactive`, never deleted, so an appointment's doctor can be Inactive."
    cites: ["context/intent-baseline.md#data-protection"]
  - id: C12
    text: "The doctor detail type includes contact fields `phone` and email that the appointment page must not add."
    cites: ["sample-system:web/src/api/types.ts#L37"]
  - id: C13
    text: "Completed, Cancelled and No-show appointments `never change`; showing the doctor's current details reads the doctor, not the appointment."
    cites: ["context/intent-baseline.md#closed-appointments"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Show the doctor's specialization
    type: functional
    status: known
    statement: "Below \"Doctor\", the appointment page shows a \"Specialization\" row with the appointment's doctor's specialization name."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L22"]
  - id: REQ-2
    title: Show the doctor's department
    type: functional
    status: known
    statement: "Below \"Doctor\", the appointment page shows a \"Department\" row with the appointment's doctor's department name."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L22"]
  - id: REQ-3
    title: Show the doctor's consultation fee
    type: functional
    status: known
    statement: "Below \"Doctor\", the appointment page shows a \"Consultation fee\" row with the appointment's doctor's fee."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L22"]
  - id: REQ-4
    title: Fee format matches the doctors list
    type: constraint
    status: known
    statement: "The fee is shown the same way as on the doctors list: ₹ with two decimals, as the `rupees` helper prints it."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L24", "sample-system:web/src/lib/format.ts#L11", "sample-system:web/src/pages/DoctorsPage.tsx#L84"]
  - id: REQ-5
    title: Current details for every appointment status
    type: functional
    status: known
    statement: "The three values are the doctor's current details for Scheduled, Completed, Cancelled and No-show appointments alike."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L25"]
  - id: REQ-6
    title: Details shown for an Inactive doctor
    type: functional
    status: known
    statement: "The three values are shown also when the appointment's doctor is Inactive."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L26", "context/intent-baseline.md#data-protection"]
  - id: REQ-7
    title: Doctor name still links to the doctor page
    type: constraint
    status: known
    statement: "The doctor's name on the appointment page still links to the doctor page."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L27", "sample-system:web/src/pages/AppointmentDetailPage.tsx#L59"]
  - id: REQ-8
    title: No doctor contact details added
    type: constraint
    status: known
    statement: "No contact details of the doctor (phone, email) are added to the appointment page."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L28", "sample-system:web/src/api/types.ts#L37"]
  - id: REQ-9
    title: No patient medical history added
    type: constraint
    status: known
    statement: "No medical history of the patient is added to the appointment page."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L28", "context/intent-baseline.md#data-protection"]
  - id: REQ-10
    title: Rest of the appointment page unchanged
    type: constraint
    status: known
    statement: "The rest of the appointment page, including its actions and history, is unchanged."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/ticket.md#L29"]
  - id: REQ-11
    title: Inactive marker on specialization and department
    type: functional
    status: known
    statement: "When the doctor's specialization or department is Inactive, the appointment page appends \" (Inactive)\" to its name, as the doctor page does."
    cites: ["runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-01", "sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: REQ-12
    title: No Inactive marker on the doctor's name
    type: constraint
    status: known
    statement: "When the doctor is Inactive, the Doctor row stays as today (linked name only, no Inactive marker)."
    cites: ["runs/run_01M8NTJB48ZB6XSST70VDG5CC4/ide-answers.md#a-02", "sample-system:web/src/pages/AppointmentDetailPage.tsx#L59"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Append (Inactive) (proposed default)"
    requirements: [REQ-11]
  - id: A-02
    kind: question
    about: Q-02
    answer: "No marker (proposed default)"
    requirements: [REQ-12]
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
  - {term: Completed, found: true}
  - {term: Cancelled, found: true}
  - {term: No-show, found: true}
  - {term: Paise, found: true}
  - {term: Medical history, found: true}
---
# Requirements review: HMS-31

## Summary
HMS-31 asks that the appointment page show the appointment's doctor's specialization, department and
consultation fee below "Doctor", so front-desk staff need not open the doctor page. Today the page shows
only the doctor's linked name (C1), and the appointment's doctor in the API response carries only id,
code and `fullName` (C2), so the API response must grow as well as the page. The fee must use the same
`rupees` format as the doctors list (C3, C4). Main risks: leaking doctor contact details or patient
medical history into the response, and changing the existing page while adding rows.

## Requirements
- REQ-1 Show the doctor's specialization (known): "Specialization" row below "Doctor".
- REQ-2 Show the doctor's department (known): "Department" row below "Doctor".
- REQ-3 Show the doctor's consultation fee (known): "Consultation fee" row below "Doctor".
- REQ-4 Fee format matches the doctors list (known): ₹ with two decimals, as `rupees` prints.
- REQ-5 Current details for every appointment status (known): also Completed, Cancelled, No-show.
- REQ-6 Details shown for an Inactive doctor (known).
- REQ-7 Doctor name still links to the doctor page (known).
- REQ-8 No doctor contact details added (known).
- REQ-9 No patient medical history added (known).
- REQ-10 Rest of the appointment page unchanged (known): actions and history included.
- REQ-11 Inactive marker on specialization and department (known): append " (Inactive)".
- REQ-12 No Inactive marker on the doctor's name (known): Doctor row stays as today.

## Known
- REQ-1, REQ-2, REQ-3: ticket acceptance criterion 1 (ticket.md#L22).
- REQ-4: ticket criterion 2 (ticket.md#L24); format confirmed in `web/src/lib/format.ts` (C4).
- REQ-5, REQ-6: ticket criterion 3 (ticket.md#L25-L26); doctors are made Inactive, not deleted (C11).
- REQ-7: ticket criterion 4 (ticket.md#L27); today's link at AppointmentDetailPage.tsx#L59 (C1).
- REQ-8, REQ-9: ticket criterion 5 (ticket.md#L28); baseline data protection (C10).
- REQ-10: ticket criterion 6 (ticket.md#L29).
- REQ-11: decided in the IDE (A-01), matching the doctor page (C5, C6).
- REQ-12: decided in the IDE (A-02).

## Assumed
None

## Unknown
None

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by the user): Should an Inactive specialization or department be marked on the
  appointment page? Answer: "Append (Inactive) (proposed default)". Decides REQ-11. No mismatch with the
  ticket or baseline.
- A-02 (Q-02, answered by the user): Should an Inactive doctor be marked next to the name? Answer:
  "No marker (proposed default)". Decides REQ-12. No mismatch with the ticket or baseline.

## Out of scope
- The ticket's background (ticket.md#L17-L19) describes today's pages (PRD APT-11, DOC-2, DOC-3); it is
  context, not a new ask.
- Showing the doctor's slot length, availability or No-shows count on the appointment page: not asked.
- Changes to the doctors list or doctor page: not asked.
