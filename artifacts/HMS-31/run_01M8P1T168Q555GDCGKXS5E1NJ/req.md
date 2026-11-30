---
schema: intent.v1
run_id: run_01M8P1T168Q555GDCGKXS5E1NJ
step: req
attempt: 1
skill: requirement-review@1.6.0
inputs:
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md
    sha256: 21c4b7cc28291a7c6c9b96807d79113d90baf671e05f3770e43cf76c941f73fb
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The appointment page today shows the doctor under the label `Doctor`, as a link to the doctor page."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L58"]
  - id: C2
    text: "The doctor page appends ` (Inactive)` to an Inactive specialization or department."
    cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: C3
    text: "The doctors list prints the fee with `rupees(d.feePaise)`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L84"]
  - id: C4
    text: "The `rupees` helper prints ₹ with `minimumFractionDigits: 2`."
    cites: ["sample-system:web/src/lib/format.ts#L11"]
  - id: C5
    text: "The appointment response today carries only the doctor's `id: number; code: string; fullName: string`, no specialization, department or fee."
    cites: ["sample-system:web/src/api/types.ts#L51"]
  - id: C6
    text: "The doctor summary already carries the fee as `feePaise`."
    cites: ["sample-system:web/src/api/types.ts#L39"]
  - id: C7
    text: "`Medical history` appears only on the patient's own page."
    cites: ["context/intent-baseline.md#data-protection"]
  - id: C8
    text: "The hospital currency is `INR`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C9
    text: "Completed, Cancelled and No-show appointments `never change`."
    cites: ["context/intent-baseline.md#closed-appointments"]
  - id: C10
    text: "A doctor has one specialization, one department and a fee in `integer paise`."
    cites: ["context/data-model.md#doctors"]
  - id: C11
    text: "An Inactive doctor, department or specialization is `kept for history`."
    cites: ["context/glossary.md#inactive"]
  - id: C12
    text: "The appointment page's actions include `Reschedule`."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L74"]
  - id: C13
    text: "The appointment page ends with a `History` section."
    cites: ["sample-system:web/src/pages/AppointmentDetailPage.tsx#L88"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Show the doctor's specialization
    type: functional
    status: known
    statement: "Below `Doctor`, the appointment page shows `Specialization` with the name of the appointment doctor's one specialization."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L22-L23", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-02"]
  - id: REQ-2
    title: Show the doctor's department
    type: functional
    status: known
    statement: "Below `Doctor`, the appointment page shows `Department` with the name of the appointment doctor's one department."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L22-L23", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-02"]
  - id: REQ-3
    title: Show the doctor's consultation fee
    type: functional
    status: known
    statement: "Below `Doctor`, the appointment page shows `Consultation fee` with the appointment doctor's fee."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L22-L23", "runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-02"]
  - id: REQ-4
    title: Fee format matches the doctors list
    type: constraint
    status: known
    statement: "The fee is shown the same way as on the doctors list: `₹ with two decimals`."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L24", "context/intent-baseline.md#constraints"]
  - id: REQ-5
    title: Current doctor details for every appointment status
    type: functional
    status: known
    statement: "The three values are the doctor's `current details`, for Scheduled, Completed, Cancelled and No-show appointments alike."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L25-L26"]
  - id: REQ-6
    title: Values shown when the doctor is Inactive
    type: functional
    status: known
    statement: "The three values are shown also when the doctor is `Inactive`."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L26"]
  - id: REQ-7
    title: Mark an Inactive specialization or department
    type: functional
    status: known
    statement: "When the doctor's specialization or department is Inactive, its name is followed by ` (Inactive)`, as on the doctor page."
    cites: ["runs/run_01M8P1T168Q555GDCGKXS5E1NJ/ide-answers.md#a-01", "sample-system:web/src/pages/DoctorDetailPage.tsx#L72"]
  - id: REQ-8
    title: Doctor name still links to the doctor page
    type: functional
    status: known
    statement: "The doctor's name still `links to the doctor page`."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L27"]
  - id: REQ-9
    title: No doctor contact details added
    type: constraint
    status: known
    statement: "No `contact details` of the doctor (phone, email) are added to the appointment page."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L28"]
  - id: REQ-10
    title: No patient medical history added
    type: constraint
    status: known
    statement: "No `medical history` of the patient is added to the appointment page."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L28", "context/intent-baseline.md#data-protection"]
  - id: REQ-11
    title: Appointment actions unchanged
    type: constraint
    status: known
    statement: "The appointment page's `actions` are unchanged."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L29"]
  - id: REQ-12
    title: Appointment history unchanged
    type: constraint
    status: known
    statement: "The appointment page's `history` is unchanged."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L29"]
  - id: REQ-13
    title: Rest of the appointment page unchanged
    type: constraint
    status: known
    statement: "Apart from the three new values, `the rest of the appointment page` (time, doctor, patient, reason for visit, cancellation reason) is unchanged."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L29", "artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/ticket.md#L17-L18"]
unknowns: []
questions: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Append (Inactive) (proposed default)"
    requirements: [REQ-7]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Use data model meaning (proposed default)"
    requirements: [REQ-1, REQ-2, REQ-3]
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Specialization, found: false}
  - {term: Department, found: false}
  - {term: Consultation fee, found: false}
  - {term: Completed, found: true}
  - {term: Cancelled, found: true}
  - {term: No-show, found: true}
  - {term: Inactive, found: true}
  - {term: Medical history, found: true}
  - {term: Paise, found: true}
---
# Requirements review: HMS-31

## Summary
Front-desk staff want the appointment page to show the doctor's specialization, department and
consultation fee below the doctor's name, so they can answer patients without opening the doctor page.
Today the appointment response carries only the doctor's id, code and name (C5), so the doctor's
details must reach the page; the doctor summary already carries `feePaise` (C6). The values are the
doctor's current details for every appointment status and also for an Inactive doctor; closed
appointments never change (C9), so this is display-only and must not alter the appointment. The main
risks are leaking doctor contact details or patient medical history onto the page (C7), and drifting
from the doctors list's fee format (C3, C4).

## Requirements
- REQ-1 Show the doctor's specialization (known): below Doctor, show "Specialization".
- REQ-2 Show the doctor's department (known): below Doctor, show "Department".
- REQ-3 Show the doctor's consultation fee (known): below Doctor, show "Consultation fee".
- REQ-4 Fee format matches the doctors list (known): ₹ with two decimals.
- REQ-5 Current doctor details for every appointment status (known).
- REQ-6 Values shown when the doctor is Inactive (known).
- REQ-7 Mark an Inactive specialization or department (known): name followed by " (Inactive)".
- REQ-8 Doctor name still links to the doctor page (known).
- REQ-9 No doctor contact details added (known).
- REQ-10 No patient medical history added (known).
- REQ-11 Appointment actions unchanged (known).
- REQ-12 Appointment history unchanged (known).
- REQ-13 Rest of the appointment page unchanged (known).

## Known
- REQ-1, REQ-2, REQ-3: ticket acceptance criterion 1; meaning of the terms decided by A-02 (data model).
- REQ-4: ticket acceptance criterion 2; doctors list uses `rupees` with two decimals (C3, C4); currency INR (C8).
- REQ-5, REQ-6: ticket acceptance criterion 3.
- REQ-7: decided by A-01, matching the doctor page (C2).
- REQ-8: ticket acceptance criterion 4; the link exists today (C1).
- REQ-9, REQ-10: ticket acceptance criterion 5; baseline data protection (C7).
- REQ-11, REQ-12, REQ-13: ticket acceptance criterion 6; actions and history exist today (C12, C13).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-dffd): mark an Inactive specialization or department on the appointment page? Answer: "Append (Inactive) (proposed default)". Decides REQ-7. No mismatch with the ticket or baseline.
- A-02 (Q-02, answered by eng-dffd): Specialization, Department and Consultation fee are not in the glossary; use the data model's meaning? Answer: "Use data model meaning (proposed default)". Decides REQ-1, REQ-2, REQ-3. No mismatch.

## Out of scope
- Showing the doctor's own Active/Inactive status on the appointment page: the ticket asks only that the values still show for an Inactive doctor (REQ-6), not for a new marker.
- Showing the details the doctor had at booking time: the ticket asks for current details (REQ-5).
- Adding the three terms to the glossary: a context change for the glossary owner, not this ticket.
- API and UI design for carrying the details to the page: left to the design step.
