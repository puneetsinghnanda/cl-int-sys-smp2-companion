---
schema: ut-result.v1
run_id: run_01M9YY45ZRBKF906JDN1259ZT8
step: ut
attempt: 2
skill: unit-test@1.6.0
inputs:
  - path: artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/impl.md
    sha256: b0f09bc4282aa281dfebd0373665e6ce15afb91c38d2b0f9f7c21afd35d1c8bb
  - path: artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md
    sha256: 7fc2e052830d97274ac55ed9e0985f43e12aeea4424f3413a1257def27bbd333
  - path: context/test-strategy.md
    sha256: 5e2aaa484c80db824e24ead30ca1d3d6e0b6d7e9a5fb80e690e6a1b8463982b5
  - path: context/generated/test-layout.json
    sha256: 325663739821a413251951aea918a7212b3f9ca4cbc85eab4add31f1d509b095
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
code:
  - repo: sample-system
    base_sha: 526b59406cc6e6a718a59a23e3f318ea8667eebb
    head_sha: 723f22d0f00034cae167d894f1a1f604dcec38b4
    diff_sha256: 2f82c44077bae19ba3a9413cc78fbea855b188cb8440e52341e95fc914c95f22
    files:
      - web/src/__tests__/PatientsPage.test.tsx
claims:
  - id: C1
    text: "Web tests use Vitest with jsdom and `Testing Library`."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "Each test name starts with its requirement ID, as the strategy says: a test `whose name starts with its ID`."
    cites: ["context/test-strategy.md#requirement-ids"]
  - id: C3
    text: "The patient list's existing tests live in `web/src/__tests__/PatientsPage.test.tsx`, which this step extends."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]
  - id: C4
    text: "The verifier `skips coverage`, so no coverage figure is reported."
    cites: ["context/test-strategy.md#gaps"]
  - id: C5
    text: "Inactive patients are tagged as decided (`Active and Inactive`); the REQ-6 test fails if only Active rows were tagged."
    cites: ["runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-01"]
  - id: C6
    text: "The tag colour was decided as the `Teal accent tint`; jsdom does not load styles.css, so the tests check the badge-new class, not the colour values."
    cites: ["runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-02"]
  - id: C7
    text: "AC-11 limits the diff to three files, including `web/src/styles.css`; that is a property of the diff, not of rendered behaviour."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md#item:AC-11"]
  - id: C8
    text: "AC-12 requires that no file under `api/` or db/ changes; that is a property of the diff, not of rendered behaviour."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/plan.md#item:AC-12"]
  - id: C9
    text: "The change adds the New tag in the Name cell of `web/src/pages/PatientsPage.tsx`."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/impl.md#changes"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-12, REQ-13]
assumed: []
unknown:
  - id: U-1
    blocking: false
  - id: U-2
    blocking: false
questions: []
resolves:
  - id: F-1
    how: "Three tests now cover a UTC settings zone, an invalid settings zone falling back to Asia/Kolkata, and an unparsable registeredAt."
---
# Unit tests: HMS-50

## Summary
The HMS-50 block in `web/src/__tests__/PatientsPage.test.tsx` (C3) now has 18 tests. It renders the page with Testing Library (C1) and fakes only `Date`: 12:00 on 16 Dec 2026 local, or 00:30 on 16 Dec local for the midnight case. Fetch returns fake rows (Test Patient 001 and so on). The 8 tests from the implement step cover the window ends, local midnight, the link, Inactive rows and the tag markup. This step adds 7 tests for the reviewer's open minor finding: the tag on page 2 with a search and the Inactive filter (AC-10), and each regression partition (columns, order, search, status filter, count, paging) checked with a tagged row present (AC-13 to AC-18). The shared render helper now takes a start URL, a page, a total and an optional settings zone (through SettingsProvider), and returns the last requested URL.

Resolved finding F-1: Three tests now cover a UTC settings zone, an invalid settings zone falling back to Asia/Kolkata, and an unparsable registeredAt. Every test name starts with its requirement ID (C2). The local type-check and lint passed. No production code changed. Test counts are not reported here: tsl records them in checks.json when it runs the verifier (H3). No coverage figure exists because the verifier skips coverage (C4).

## Tests
web/src/__tests__/PatientsPage.test.tsx, new HMS-50 tests:
- A patient registered on the 6th day before today shows New right after the name link (REQ-1, REQ-3): AC-1.
- A patient registered today shows the tag (REQ-1, REQ-3): AC-5.
- A patient registered on the 7th day before today shows no tag (REQ-5): AC-2.
- 18:45 UTC on 9 Dec is 00:15 on 10 Dec local and is tagged; a UTC-date implementation would miss it (REQ-4): AC-3.
- At 19:00 UTC on 15 Dec it is already 16 Dec local, so a 9 Dec registration is not tagged; a UTC "today" would tag it (REQ-4): AC-4.
- With the settings zone set to UTC, 18:45 UTC on 9 Dec stays 9 Dec and is not tagged, so the zone really comes from settings and a hard-coded Asia/Kolkata would fail (REQ-4): AC-3.
- With an invalid settings zone, the page falls back to Asia/Kolkata and 18:45 UTC on 9 Dec is tagged (REQ-4 edge): AC-3.
- An unparsable registeredAt shows no tag, and the row and the next tagged row still render (REQ-5 error): AC-2.
- The name stays the only link, pointing to /patients/1 with only the name, and the tag is outside it (REQ-2): AC-6.
- An Inactive patient in the window is tagged and keeps the Inactive badge (REQ-6, C5): AC-7.
- The tag has the classes badge and badge-new and no status class; its accessible text New patient is sr-only and the visible New is aria-hidden (REQ-7, REQ-8, C6): AC-8, AC-9.
- On page 2 with q=Test and status=INACTIVE, an Inactive patient registered on 10 Dec is tagged (REQ-9): AC-10.
- With a tagged and an untagged row, the headers are still Code, Name, Age, Gender, Phone, Status, Next appointment (REQ-12): AC-13.
- A response ordered P-000002 (untagged) then P-000001 (tagged) keeps that order (REQ-12): AC-14.
- Typing in the search box from page 2 requests q=Test+Patient+001 with page=1 (REQ-12): AC-15.
- Choosing Inactive in the Status filter from page 2 requests status=INACTIVE with page=1 (REQ-12): AC-16.
- With total 12 and two rows, one tagged, the count line reads 12 patients (REQ-12): AC-17.
- With page 1, page size 20 and total 25, paging reads 1–20 of 25 and Next requests page=2 (REQ-12): AC-18.

web/src/__tests__/PatientsPage.test.tsx, existing tests kept unchanged:
- HMS-2 and LIVE-1 cases (no-appointment dash, linked next appointment, count from total, count after search, failed request, one match, no match) still run on their 1 Oct 2026 rows (REQ-13): AC-19.

## Known
- REQ-1, REQ-3: tests for the 6th day before today and for today.
- REQ-2: link target, link text and tag placement test.
- REQ-4: two local-midnight tests, one on the registration side and one on the today side, plus the UTC-zone and invalid-zone fallback tests.
- REQ-5: 7th-day test and the unparsable-registeredAt test.
- REQ-6: Inactive row test, which follows A-01 (C5).
- REQ-7, REQ-8: class and accessible-text test (C6).
- REQ-9: page 2 with search and filter test.
- REQ-12: six partition tests, each with a tagged row.
- REQ-13: existing cases kept unchanged.

## Assumed
None.

## Unknown
- U-1 (non-blocking): AC-11 (REQ-10) is about which files the diff touches (C7), which a unit test cannot observe. It is checked by the run's diff file list in the change artifact. No question.
- U-2 (non-blocking): AC-12 (REQ-11) is about no file under api/ or db/ changing (C8), which a unit test cannot observe. It is checked by the same diff file list. No question.
- Note on AC-8: its numbers 518 and 523 are styles.css line numbers, not rendered values. jsdom does not apply styles.css (C6), so the test checks the badge-new class and the absence of status classes, and the colour values stay a code-review check.

## Open questions
None.
