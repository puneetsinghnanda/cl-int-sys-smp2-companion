---
schema: ut-result.v1
run_id: run_01M8NTJB48ZB6XSST70VDG5CC4
step: ut
attempt: 1
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/impl.md
    sha256: a9b394705424140c64d3bf8fdeed7aa7e3b00c352880be87325b67ef63bd3cec
  - path: artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/split.md
    sha256: 79c499e05464b0f088dd90641e0fd6e4ba1381e0d32474578af672936a8a9c7d
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: e42589762cade584c58b9e996939bf9a29beffc4
    head_sha: f66c98378746826fc0b24ca25329b710388e51b7
    diff_sha256: d0eb16404196cb63d05911bb4fafbe8056a2fbe73ff6a0d4225fdcaa6f22c510
    files:
      - api/test/appointment-doctor-details.test.ts
      - web/src/__tests__/AppointmentDetailPage.test.tsx
claims:
  - id: C1
    text: "API tests use `Vitest` and Supertest against a throwaway PostgreSQL; web tests use jsdom and Testing Library."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Without PostgreSQL binaries or `HMS_TEST_DATABASE_URL` the database tests are skipped."
    cites: ["context/test-strategy.md#database-for-tests"]
  - id: C3
    text: "Every test name starts with its requirement `ID`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C4
    text: "The verifier skips coverage because the project has `no coverage script`."
    cites: ["context/test-strategy.md#gaps"]
  - id: C5
    text: "The shared API fixture gives doctor 1 a fee of `feePaise: 50000`."
    cites: ["sample-system:api/test/helpers.ts#L37"]
  - id: C6
    text: "The API tests' fixed clock is `2026-10-19T02:30:00Z`, Monday 08:00 in Kolkata."
    cites: ["sample-system:api/test/helpers.ts#L10"]
  - id: C7
    text: "Neighbouring web page tests stub the network with `vi.stubGlobal('fetch'`."
    cites: ["sample-system:web/src/__tests__/DoctorDetailPage.test.tsx#L19"]
  - id: C8
    text: "The change under test starts the detail from `toSummary(row)` and widens only its doctor."
    cites: ["artifacts/HMS-31/run_01M8NTJB48ZB6XSST70VDG5CC4/impl.md#claim:C1"]
  - id: C9
    text: "The existing appointment API tests live in `api/test/appointments.test.ts`; HMS-31 gets its own file beside them."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/appointments.test.ts"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
---
# Unit tests: HMS-31

## Summary
Two new test files cover the change. The API test checks that `GET /api/appointments/:id` carries
the doctor's current specialization, department and fee (C8). The web test checks the three new rows
on the appointment page. Test names start with "HMS-31 REQ-n" (C3), and test data is invented: the
shared fixture (C5) and "Test ... 001" names. The API test uses a fixed clock (C6). Web tests stub
`fetch` (C7) and fake only `Date`.

Every changed function and endpoint has a normal-path test and an edge or error test:
- The repository's detail and the endpoint: an unknown id is still 404, and list rows keep the
  short doctor object.
- The page: a whole-rupee fee keeps both decimals, and a future appointment keeps its actions disabled.

The local type-check and lint pass. Test counts and coverage are not reported here: tsl records them
in checks.json when it runs the verifier (H3). The verifier skips coverage anyway (C4), and the API
tests skip without PostgreSQL (C2).

## Tests
`api/test/appointment-doctor-details.test.ts` (Vitest and Supertest, own database, C1):
- HMS-31 REQ-1/REQ-2/REQ-3: returns each doctor's own specialization, department and fee. Two
  doctors with different values, so a swapped field fails. Covers S-1 AC1, S-1 AC2.
- HMS-31 REQ-5: a Completed appointment shows the fee changed after it closed (50000 to 60000).
  Covers S-2 AC1.
- HMS-31 REQ-5: a Cancelled appointment shows the doctor's current department. Covers S-2 AC2.
- HMS-31 REQ-5: a No-show appointment shows the doctor's current specialization. Covers S-2 AC3.
- HMS-31 REQ-6: an Inactive doctor still has all three values, and no status is added to `doctor`.
  Covers S-2 AC4, S-2 AC5.
- HMS-31 REQ-11: an Inactive specialization, then an Inactive department, come back with status
  INACTIVE while the other stays ACTIVE. Covers S-3 AC1, S-3 AC2.
- HMS-31 REQ-8/REQ-9: the response has exactly the six doctor keys, and none of the fixture's phone
  numbers, email, allergy or note. Covers S-4 AC1, S-4 AC2.
- HMS-31 REQ-10: reason, cancellation reason and history are unchanged. Covers S-4 AC4.
- HMS-31 REQ-10: appointment list rows keep the short doctor object (id, code, fullName).
- HMS-31 REQ-10 error: an unknown appointment is still 404.

`web/src/__tests__/AppointmentDetailPage.test.tsx` (Vitest, jsdom, Testing Library, C1):
- HMS-31 REQ-1/REQ-2/REQ-3: Specialization, Department and Consultation fee follow Doctor, in that
  order, with the right names. Covers S-1 AC1, S-1 AC2.
- HMS-31 REQ-4: a fee of 15000050 paise shows "₹1,50,000.50" (lakh grouping; an en-US "₹150,000.50"
  fails). Covers S-1 AC3.
- HMS-31 REQ-4 edge: 50000 paise shows "₹500.00", not "₹500". Covers S-1 AC4.
- HMS-31 REQ-7: the doctor's name still links to /doctors/1. Covers S-1 AC5.
- HMS-31 REQ-5: a Completed appointment shows the fee the API returns now, "₹600.00". Covers S-2 AC1
  (page side).
- HMS-31 REQ-12: the Doctor row shows only the linked name, with no badge or Inactive marker. Covers
  S-2 AC5 (A-02).
- HMS-31 REQ-11: an Inactive specialization gets " (Inactive)" and the Active department does not.
  Covers S-3 AC1 (A-01).
- HMS-31 REQ-11: an Inactive department gets " (Inactive)" and the Active specialization does not.
  Covers S-3 AC2 (A-01).
- HMS-31 REQ-10: a started Scheduled appointment keeps all four actions enabled, and Mark completed
  still posts to /complete. Covers S-4 AC3.
- HMS-31 REQ-10: a Cancelled, once-rescheduled appointment keeps its cancellation reason, the closed
  notice and the history Booked, Rescheduled, Cancelled. Covers S-4 AC4.
- HMS-31 REQ-10 edge: a future Scheduled appointment keeps Mark completed and Mark no-show disabled,
  and its When, Patient and Reason for visit rows. Covers S-4 AC5.

Every AC of S-1 to S-4 is named above.

## Known
- S-1: AC1 to AC5 covered by API and web tests above.
- S-2: AC1 to AC5 covered; the API checks current values per closed status and for an Inactive doctor.
- S-3: AC1 and AC2 covered at the API (status) and on the page (suffix).
- S-4: AC1 to AC5 covered; contact details and medical history are checked against the fixture's values.

## Assumed
None

## Unknown
None

## Open questions
None
