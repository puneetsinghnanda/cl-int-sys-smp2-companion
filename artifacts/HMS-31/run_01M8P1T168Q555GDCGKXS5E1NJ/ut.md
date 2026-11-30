---
schema: ut-result.v1
run_id: run_01M8P1T168Q555GDCGKXS5E1NJ
step: ut
attempt: 1
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/impl.md
    sha256: 37231fcd3443df1100b7e9687700e5a2e582052bb545ade3ba706ade26cbbd53
  - path: artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/split.md
    sha256: a5897a01e734f02f941f436bca27b64d0dbb8606486a21238ee639324f02b8dd
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 24480d05ddc10998baca66c37fdd17d7d2f4efcb
    head_sha: bf0454b33c00c23c86dfaaa46bd8c191e3c45388
    diff_sha256: ae8306d14d1981830191ceab30ec8e91d847aa794f0c386e7e8306d93b53bf5b
    files:
      - api/test/appointments-doctor-details.test.ts
      - web/src/__tests__/AppointmentDetailPage.test.tsx
claims:
  - id: C1
    text: "API tests use Vitest and `Supertest` against a throwaway PostgreSQL; web tests use Testing Library."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Test names start with the requirement ID, as the strategy's `Requirement IDs` rule asks."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C3
    text: "The verifier skips coverage because the project has `no coverage script`."
    cites: ["context/test-strategy.md#gaps"]
  - id: C4
    text: "The shared fixture gives doctor 1 `feePaise: 50000`, General Medicine and Outpatient."
    cites: ["sample-system:api/test/helpers.ts#L37"]
  - id: C5
    text: "The fixture's second specialization is `Cardiology`, used to move doctor 1."
    cites: ["sample-system:api/test/helpers.ts#L34"]
  - id: C6
    text: "A reference entry is set Inactive with a PATCH of `status: 'INACTIVE'`."
    cites: ["sample-system:api/test/reference.test.ts#L40"]
  - id: C7
    text: "Neighbouring API tests each use `freshDatabase()` so other tests do not move their data."
    cites: ["sample-system:api/test/doctors-no-shows.test.ts#L15"]
  - id: C8
    text: "Neighbouring web page tests stub `fetch` and render the page in a MemoryRouter."
    cites: ["sample-system:web/src/__tests__/DoctorDetailPage.test.tsx#L19"]
  - id: C9
    text: "Settings come from context with the default zone `Asia/Kolkata`, so the web test needs no settings request."
    cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]
  - id: C10
    text: "The changed service method is `get`, which every write also returns through."
    cites: ["artifacts/HMS-31/run_01M8P1T168Q555GDCGKXS5E1NJ/impl.md#claim:C9"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
---
# Unit tests: HMS-31

## Summary
Two new test files cover the change, in the layers the test strategy names (C1). Every test name
starts with HMS-31 and its REQ id (C2).
- **API** (`api/test/appointments-doctor-details.test.ts`): uses its own database (C7) and the
  shared fixture (C4, C5). It checks that `GET /api/appointments/:id` and the write responses that
  return the detail through `get` (C10) carry the doctor's current specialization, department and
  fee, and no phone or email.
  - After doctor 1 moves to Cardiology, Surgery and a fee of 150000 paise, all four statuses show
    the new values. A booking-time copy fails this test.
  - An Inactive department comes back as INACTIVE (C6).
  - An Inactive doctor keeps their details.
  - An unknown id is still 404.
- **Web** (`web/src/__tests__/AppointmentDetailPage.test.tsx`): stubs `fetch` like the neighbouring
  page tests (C8) and uses the default zone from settings (C9).
  - The three rows come right after Doctor.
  - The fee is ₹1,500.00, not ₹1500.00 and not the paise number.
  - The " (Inactive)" marker goes on exactly one of the two values.
  - The doctor link still opens the doctor page.
  - The actions behave as before when the appointment has started and when it has not.
  - A Cancelled appointment keeps its reason, closed message and history.

Local type-check and lint pass on both files. Tests have not run yet: tsl runs them in the verifier
(H3) and records the counts in checks.json. Coverage is not reported, because the project has no
coverage script (C3).

## Tests
api/test/appointments-doctor-details.test.ts
- HMS-31 REQ-1/REQ-2/REQ-3: the detail carries General Medicine, Outpatient and 50000 paise for doctor 1. Covers S-1 AC1, S-1 AC2, S-1 AC3.
- HMS-31 REQ-9: the doctor object has exactly id, code, fullName, specialization, department and feePaise; no phone or email. Covers S-4 AC1.
- HMS-31 REQ-10: the detail of the patient with allergies carries no medical history. Covers S-4 AC2.
- HMS-31 REQ-13: the doctor name, status, reason, cancellation reason and history of a Cancelled appointment are unchanged. Covers S-4 AC4.
- HMS-31 REQ-5: after the doctor's specialization, department and fee all change, Scheduled, Completed, Cancelled and No-show appointments show the new values. Covers S-2 AC1, S-2 AC2, S-2 AC3, S-2 AC4.
- HMS-31 REQ-7: an Inactive department comes back with status INACTIVE while the specialization stays ACTIVE. Covers S-3 AC2.
- HMS-31 (EP-4): book and cancel responses carry the same doctor fields and no phone. Normal path for the write endpoints.
- HMS-31 REQ-6: an Inactive doctor still has their specialization, department and fee on the appointment. Covers S-2 AC5.
- HMS-31 error: an unknown appointment is still 404. Error path for `get`.

web/src/__tests__/AppointmentDetailPage.test.tsx
- HMS-31 REQ-1/REQ-2/REQ-3: the details list reads When, Doctor, Specialization, Department, Consultation fee, Patient, Reason for visit. Covers S-1 AC1, S-1 AC2.
- HMS-31 REQ-4: the fee of 150000 paise shows as ₹1,500.00, not ₹1500.00 and not 150000. Covers S-1 AC3.
- HMS-31 REQ-8: the doctor name links to /doctors/1. Covers S-1 AC4.
- HMS-31 REQ-7: an Inactive specialization shows " (Inactive)" and the Active department does not. Covers S-3 AC1.
- HMS-31 REQ-7: an Inactive department shows " (Inactive)" and the Active specialization does not. Covers S-3 AC2.
- HMS-31 REQ-5: Completed, Cancelled and No-show appointments show the doctor details they are given (three cases). Covers S-2 AC2, S-2 AC3, S-2 AC4.
- HMS-31 REQ-9/REQ-10: no phone, email or medical history text appears. Covers S-4 AC1, S-4 AC2.
- HMS-31 REQ-11: a started Scheduled appointment has Reschedule, Cancel appointment, Mark completed and Mark no-show enabled. Covers S-4 AC3.
- HMS-31 REQ-11 edge: before the start, Mark completed and Mark no-show are disabled with "Available once the start time has passed", while Reschedule and Cancel appointment stay enabled. Covers S-4 AC5.
- HMS-31 REQ-12/REQ-13: a Cancelled appointment shows its reason, cancellation reason, closed message and Booked then Cancelled history, with no buttons. Covers S-4 AC4.

## Known
- S-1: covered by API and web tests for each criterion, including the en-IN grouping of the fee.
- S-2: covered by the API test that moves the doctor after booking, for all four statuses and an Inactive doctor; the web test checks the page shows what it is given for each closed status.
- S-3: covered by web tests for each marker and an API test that the status reaches the response.
- S-4: covered by API tests for contact details and medical history, and web tests for both action partitions and the closed partition.

## Assumed
None.

## Unknown
None.

## Open questions
None.
