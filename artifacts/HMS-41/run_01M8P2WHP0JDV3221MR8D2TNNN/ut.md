---
schema: ut-result.v1
run_id: run_01M8P2WHP0JDV3221MR8D2TNNN
step: ut
attempt: 2
skill: unit-test@1.5.0
inputs:
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/impl.md
  sha256: e10a5a7133d9b70d425608535143962e01b7dce434b0c13f73c04c5a5837a9d6
- path: artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/split.md
  sha256: be06086fbee785ad065e91dfd1640b36eeaeb92e89d6f9535ccc1924cedd9147
- path: context/test-strategy.md
  sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
- path: context/generated/test-layout.json
  sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
- repo: sample-system
  base_sha: 19f2089ab88ff4ac1f742e76ec8464f718b70444
  head_sha: 3a1b339839c319d46e4954d1ef2d4d909d443e28
  diff_sha256: 665b1de4a604fcb523c6c3dfe7769f83dfde48ad0a1c2da18096978cbb79b733
  files:
  - web/src/__tests__/PatientDetailPage.test.tsx
  - web/src/__tests__/PatientsPage.test.tsx
claims:
- id: C1
  text: "Web tests use `Testing Library` with Vitest and jsdom."
  cites: ["context/test-strategy.md#layers"]
- id: C2
  text: "Every test name starts with its requirement `ID`."
  cites: ["context/test-strategy.md#requirement-ids"]
- id: C3
  text: "Before this run the patient page had no web test; the gaps list covers only the `patient list` among patient pages."
  cites: ["context/test-strategy.md#gaps"]
- id: C4
  text: "The change touched only `PatientDetailPage`."
  cites: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/impl.md#claim:C1"]
- id: C5
  text: "The settings default time zone in web tests is `Asia/Kolkata`."
  cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]
- id: C6
  text: "Tests can supply other settings through `SettingsProvider`."
  cites: ["sample-system:web/src/hooks/useSettings.tsx#L7"]
- id: C7
  text: "The verifier skips `coverage`, so no run reports it."
  cites: ["context/test-strategy.md#gaps"]
resolves:
- id: F-1
  how: "A new test clicks Delete, confirms, and checks the DELETE request and the return to the patient list."
- id: F-2
  how: "A new error-path test renders a failed patient request and checks the error shows with no Registered on row."
trace: [REQ-1, REQ-2, REQ-3, REQ-5, REQ-6, REQ-7, REQ-9, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-5, REQ-6, REQ-7, REQ-9, REQ-11, REQ-12, REQ-13]
assumed: []
unknown:
- {id: U-1, blocking: false}
questions:
- id: Q-01
  blocking: false
  ask: tech lead
  text: "Are regression tests wanted for files this change does not touch (patient API, patient form, dashboard, doctor page, appointment list)?"
  why: "S-2 AC1, S-2 AC3 and the non-list parts of S-3 AC1 and AC2 concern files outside the diff; their behaviour cannot change in this run."
  evidence: ["artifacts/HMS-41/run_01M8P2WHP0JDV3221MR8D2TNNN/impl.md#claim:C1", "context/test-strategy.md#gaps"]
  options: ["No: the diff proves they are unchanged (proposed default)", "Yes: add tests for those pages in a follow-up"]
  default: "No: the diff proves they are unchanged"
---
# Unit tests: HMS-41

## Summary
New web tests (Vitest, jsdom, Testing Library) cover the "Registered on" row on the patient page and
the unchanged parts of the patient page and the patient list. The patient page had no web tests, so a
new file `web/src/__tests__/PatientDetailPage.test.tsx` holds 9 tests; 3 tests are added to the
existing `web/src/__tests__/PatientsPage.test.tsx`. Data is invented (Test Patient 001,
user@example.com) and fetch is stubbed, so there are no network calls. Local typecheck and lint
pass. Test counts and coverage come only from the verifier: tsl records them in checks.json when it
runs the verifier (H3); the project has no coverage script, so coverage is not reported.

## Tests
web/src/__tests__/PatientDetailPage.test.tsx (new):
- HMS-41 REQ-1/REQ-2/REQ-6: an Active patient registered at 2026-10-01T04:30:00Z shows "Registered on"
  as a dt directly after Date of birth, with "01 Oct 2026, 10:00". Covers S-1 AC1.
- HMS-41 REQ-5/REQ-7: registeredAt 2026-10-01T20:00:00Z (01:30 on 2 Oct in Asia/Kolkata) shows
  "02 Oct 2026, 01:30", not the UTC "01 Oct 2026, 20:00". Covers S-1 AC2.
- HMS-41 REQ-7: registeredAt 2026-10-01T18:00:00Z (23:30 on 1 Oct local) shows "01 Oct 2026, 23:30".
  Covers S-1 AC3.
- HMS-41 REQ-3: an Inactive patient still shows the row after Date of birth. Covers S-1 AC4.
- HMS-41 REQ-5 edge: with settings time zone UTC the value is "01 Oct 2026, 04:30", proving the page
  uses the settings zone rather than a fixed one (supports S-1 AC2 and S-1 AC3).
- HMS-41 REQ-11: a patient with appointments shows exactly the rows Date of birth, Registered on,
  Gender, Phone, Email, Address, Emergency contact, the Medical history and Appointments sections and
  the appointment, and no Delete button. Covers S-2 AC4.
- HMS-41 REQ-11: a patient without appointments still shows Book appointment, Edit and Delete.
  Covers S-2 AC5.
- HMS-41 REQ-11: clicking Delete and confirming sends DELETE /api/patients/1 and returns to the
  patient list. Covers S-2 AC5.
- HMS-41 REQ-11 error: a failed patient request (404) shows the error message and neither the
  Registered on nor the Date of birth row (error path of the changed page).

Resolves F-1: A new test clicks Delete, confirms, and checks the DELETE request and the return to the patient list.
Resolves F-2: A new error-path test renders a failed patient request and checks the error shows with no Registered on row.

web/src/__tests__/PatientsPage.test.tsx (3 tests added):
- HMS-41 REQ-9: the list's column headers are still Code, Name, Age, Gender, Phone, Status, Next
  appointment, with no registration column or value. Covers S-2 AC2.
- HMS-41 REQ-12: a list item that carries blood group, allergies, chronic conditions, current
  medications and notes shows none of them. Covers S-3 AC1 (patient list part).
- HMS-41 REQ-13: a list item that carries email, address and emergency contact shows none of them.
  Covers S-3 AC2 (patient list part).

Not unit-tested here (see U-1): S-2 AC1 (patient API), S-2 AC3 (patient form), and the dashboard,
doctor page and appointment list parts of S-3 AC1 and S-3 AC2.

## Known
- REQ-1, REQ-2, REQ-6: row label, position and format asserted exactly.
- REQ-3: Active and Inactive patients both show the value from registeredAt.
- REQ-5, REQ-7: both sides of hospital midnight and a non-default settings zone asserted.
- REQ-9: patient list headers asserted.
- REQ-11: rest of the patient page asserted for patients with and without appointments.
- REQ-12, REQ-13: patient list asserted not to show medical history or contact details.

## Assumed
None.

## Unknown
- U-1 (non-blocking): S-2 AC1, S-2 AC3 and the dashboard, doctor page and appointment list parts of
  S-3 AC1 and S-3 AC2 have no new unit test, because the change touches only
  web/src/pages/PatientDetailPage.tsx and those files are unchanged. Q-01 asks whether regression
  tests are still wanted. REQ-4 (date and time shown) and REQ-8, REQ-10 are covered only through the
  above: REQ-4 by the exact "date, time" values in S-1 AC1 to AC4; REQ-8 and REQ-10 by the diff.

## Open questions
- Q-01 (non-blocking, tech lead): are regression tests wanted for the untouched patient API, patient
  form, dashboard, doctor page and appointment list? Proposed default: no, the diff proves they are
  unchanged.
