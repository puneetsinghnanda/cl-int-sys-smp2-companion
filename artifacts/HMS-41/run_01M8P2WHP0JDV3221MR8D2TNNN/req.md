---
schema: intent.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
step: req
attempt: 2
skill: requirement-review@1.6.0
inputs:
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md
  sha256: 070a63b8eda7594100f2c7df4553223995ce87208b18943c3563cadf951536e1
- path: context/intent-baseline.md
  sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
- path: context/glossary.md
  sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
- id: C1
  text: "The patient API already builds `registeredAt` for each patient."
  cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
- id: C2
  text: "`registeredAt` is the patient record's `created_at` sent as an ISO instant."
  cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
- id: C3
  text: "The web app's patient type already carries `registeredAt`."
  cites: ["sample-system:web/src/api/types.ts#L86"]
- id: C4
  text: "The patient page is the `PAT-3` page with details, medical history and appointments."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L13"]
- id: C5
  text: "The patient page details list has a `Date of birth` row."
  cites: ["sample-system:web/src/pages/PatientDetailPage.tsx#L49"]
- id: C6
  text: "The app formats a date and time with the `dateTime` helper, which takes a time zone."
  cites: ["sample-system:web/src/lib/format.ts#L21"]
- id: C7
  text: "`dateTime` formats with the `en-IN` locale in the given time zone."
  cites: ["sample-system:web/src/lib/format.ts#L22"]
- id: C8
  text: "The hospital time zone is `Asia/Kolkata`."
  cites: ["context/intent-baseline.md#constraints"]
- id: C9
  text: "`Medical history` appears only on the patient's own page."
  cites: ["context/intent-baseline.md#data-protection"]
- id: C10
  text: "The ticket states no page shows `registeredAt` today."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L16-L17"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: []
unknown: []
requirements:
- id: REQ-1
  title: Registered on row
  type: functional
  status: known
  statement: "The details list on the patient page (`PAT-3`) has a new row labelled `Registered on`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L20"]
- id: REQ-2
  title: Row position
  type: functional
  status: known
  statement: "The `Registered on` row comes directly after the `Date of birth` row."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L20-L21"]
- id: REQ-3
  title: Value is the record creation time
  type: functional
  status: known
  statement: "The row shows the patient's `registeredAt`, the time the patient record was created, as the API already sends it."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L16-L17", "runs/run_01M8P2WHP0JDV3221MR8D2TNNN/ide-answers.md#a-01"]
- id: REQ-4
  title: Date and time shown
  type: functional
  status: known
  statement: "The row shows both the registration date and the registration time (`date and time`)."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L22"]
- id: REQ-5
  title: Hospital time zone
  type: functional
  status: known
  statement: "The date and time are shown in the hospital time zone, `Asia/Kolkata`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L22-L24", "context/intent-baseline.md#constraints"]
- id: REQ-6
  title: Same format as appointment times
  type: functional
  status: known
  statement: "The value uses the format the app already uses for appointment times, so `2026-10-01T04:30:00Z` shows as `01 Oct 2026, 10:00`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L22-L24"]
- id: REQ-7
  title: Hospital day near midnight
  type: functional
  status: known
  statement: "Near midnight the date shown is the hospital's day, not the browser's day or the `UTC day`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L25"]
- id: REQ-8
  title: API unchanged
  type: constraint
  status: known
  statement: "The `API` is unchanged."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L26"]
- id: REQ-9
  title: Patient list unchanged
  type: constraint
  status: known
  statement: "The `patient list` is unchanged."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L26"]
- id: REQ-10
  title: Patient form unchanged
  type: constraint
  status: known
  statement: "The `patient form` is unchanged."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L26"]
- id: REQ-11
  title: Rest of patient page unchanged
  type: constraint
  status: known
  statement: "Apart from the new row, the `rest of the patient page` is unchanged."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L26"]
- id: REQ-12
  title: No medical history elsewhere
  type: constraint
  status: known
  statement: "The change adds no `medical history` to any other page."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L27", "context/intent-baseline.md#data-protection"]
- id: REQ-13
  title: No contact details elsewhere
  type: constraint
  status: known
  statement: "The change adds no `contact details` to any other page."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/ticket.md#L27"]
unknowns: []
questions: []
answers:
- id: A-01
  kind: question
  about: Q-01
  answer: "Yes, record creation time (proposed default)"
  requirements: [REQ-3]
glossary:
- {term: Front-desk staff, found: true}
- {term: Medical history, found: true}
- {term: Registration date, found: false}
---
# Requirements review: HMS-41

## Summary
HMS-41 asks for a new "Registered on" row on the patient page (PAT-3), placed after Date of birth,
showing the patient's `registeredAt` date and time in the hospital time zone. The API already sends
the value (patientRepo.ts line 96, from `created_at`) and the web type already has it, so this is a
web-only change. The main risk is the time zone: the value must use the hospital zone (Asia/Kolkata)
and the existing `dateTime` format, so a registration just after midnight IST shows the hospital's
day. Everything else (API, patient list, patient form, rest of the page) must stay unchanged.

## Requirements
- REQ-1 Registered on row (known): the patient page details list has a new row "Registered on".
- REQ-2 Row position (known): the row comes directly after the Date of birth row.
- REQ-3 Value is the record creation time (known): the row shows `registeredAt`, the record's creation time.
- REQ-4 Date and time shown (known): the row shows both date and time.
- REQ-5 Hospital time zone (known): shown in Asia/Kolkata.
- REQ-6 Same format as appointment times (known): `2026-10-01T04:30:00Z` shows as `01 Oct 2026, 10:00`.
- REQ-7 Hospital day near midnight (known): the date is the hospital's day, not the browser's or UTC.
- REQ-8 API unchanged (known).
- REQ-9 Patient list unchanged (known).
- REQ-10 Patient form unchanged (known).
- REQ-11 Rest of patient page unchanged (known).
- REQ-12 No medical history elsewhere (known): the change adds no medical history to any other page.
- REQ-13 No contact details elsewhere (known): the change adds no contact details to any other page.

## Known
- REQ-1, REQ-2: ticket acceptance criterion 1.
- REQ-3: ticket context lines plus answer A-01 (registration = record creation time).
- REQ-4, REQ-5, REQ-6: ticket acceptance criterion 2; time zone also in the baseline constraints.
- REQ-7: ticket acceptance criterion 3.
- REQ-8 to REQ-11: ticket acceptance criterion 4.
- REQ-12: ticket acceptance criterion 5 and the baseline data-protection rule.
- REQ-13: ticket acceptance criterion 5.

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): the glossary has no "registration date"; should "Registered on"
  show `registeredAt`, the patient record's creation time? Answer: "Yes, record creation time
  (proposed default)". Decides REQ-3. No mismatch with the ticket or baseline.

## Out of scope
- Showing the registration date on the patient list, the patient form or any other page (ticket
  acceptance criterion 4 keeps them unchanged).
- Any new registration field or API change (A-01 uses the existing `registeredAt`).
