---
schema: ut-result.v1
run_id: run_01M9W84R30VVZPTZKP41FWFW36
step: ut
attempt: 1
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/impl.md, sha256: da21d7c13ef0d4903c422f6ed747b5d5bafb7d8dead5af4d55be8aa8094fb992}
  - {path: artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/plan.md, sha256: 4985db95495f34cc935f3dd384ade1942903b392bfc0fbe3aef3cc840b76f297}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: b77120933ba3b2b4dd7d46a0fc755c765b199d85
    head_sha: 29d43d956db2cea4dfac8a33e14c605fde454ca7
    diff_sha256: 3f37d3039ffc332cfa4d6548d51f2221bbeaf390c6180647742eae65d7df7ffc
    files:
      - web/src/__tests__/DashboardPage.test.tsx
      - web/src/__tests__/DoctorDetailPage.test.tsx
      - web/src/__tests__/HMS49Forms.test.tsx
      - web/src/__tests__/HMS49States.test.tsx
      - web/src/__tests__/Picker.test.tsx
      - web/src/__tests__/SlotPicker.test.tsx
      - web/src/__tests__/format.test.ts
      - web/src/__tests__/styles.test.ts
claims:
  - {id: C1, text: "Web tests use `Testing Library` with Vitest and jsdom.", cites: ["context/test-strategy.md#layers"]}
  - {id: C2, text: "Every requirement has at least one test whose name starts with its `ID`; these tests start with HMS-49 REQ-n.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C3, text: "The verifier skips `coverage`, so this run reports none.", cites: ["context/test-strategy.md#gaps"]}
  - {id: C4, text: "AC-27 expects dashboard tile values of `1,47,700`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/plan.md#item:AC-27"]}
  - {id: C5, text: "AC-20 expects the patients total as `1,47,700 patients`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/plan.md#item:AC-20"]}
  - {id: C6, text: "The change touched files only in the `web` module.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/impl.md#claim:C15"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions: []
---
# Unit tests: HMS-49

## Summary
The tests cover the HMS-49 web changes:
- dashboard groups, labels, zero values and en-IN values
- form sections and the error summary
- the picker and the slot markers
- skeleton loading
- empty lists, counts and plurals
- the stylesheet rules for one tile row, contrast, the focus ring and target size

Every test uses Vitest with jsdom and Testing Library (C1), and every name starts with `HMS-49 REQ-n` (C2). The data is invented: Test Doctor 001, Test Patient 002 and user@example.com.

The local type-check and lint pass. tsl records the run's test results in checks.json when it runs the verifier (H3). There are no coverage figures, because the verifier skips coverage in this project (C3). AC-25 and AC-26 are checks on the diff, not unit tests; see U-1.

## Tests
web/src/__tests__/DashboardPage.test.tsx
- The "All time" group holds Patients, Doctors and Upcoming, each linking as before — REQ-1, REQ-3, `AC-1`
- With Period Today, the second group is headed "Today", holds the four tiles in order, and has no "(Today)" suffix — REQ-2, REQ-3, `AC-2`
- Last 7 days renames the heading and moves the No-shows link, while Appointments today stays on today — REQ-2, REQ-21, `AC-3`
- Cancelled 0 gets `tile-zero` and Completed 9 does not — REQ-5, `AC-5`
- Upcoming 1477 reads "1,477" and Patients 147700 reads "1,47,700", not "147,700" — REQ-16, `AC-27`
- The existing DSH-1..6 test now finds "Patients" by its short label — REQ-3, `AC-1`

web/src/__tests__/styles.test.ts
- From 1280 px the groups take 3fr 4fr, with 3 and 4 tile columns — REQ-4, `AC-4`
- Edge: below 1280 px the groups stack — REQ-4, `AC-4`
- The zero value is muted and meets AA on the surface — REQ-5, REQ-18, `AC-5`
- Past slots use `--muted` (not `--faint`), disabled slots are not faded, and slot, selected and summary colour pairs meet AA — REQ-18, `AC-22`
- Edge: the old faint past-slot colour fails AA — REQ-18, `AC-22`
- The `:focus-visible` ring is kept and no rule removes outlines — REQ-19, `AC-23`
- `button.link` and `td a` are at least 24 px; picker options are `--control-h` tall; sidebar links have 8 px padding — REQ-20, `AC-24`

web/src/__tests__/HMS49Forms.test.tsx
- The patient edit form has Personal details (with Status), Contact, Emergency contact and Medical history, each holding its fields, with the label before the control — REQ-6, REQ-7, `AC-6`
- Edge: a new patient form has no Status field — REQ-7, `AC-6`
- The doctor form has Profile, Contact and Practice — REQ-6, REQ-7, `AC-7`
- The book form has Who, When (with Time) and Details — REQ-6, REQ-7, `AC-8`
- Submitting an empty book form lists the three "Choose…" errors under the fields and in the summary; the summary link focuses the patient search — REQ-8, REQ-9, `AC-9`
- A patient form 400 with a phone field error shows the error under Phone (aria-describedby) and as the summary link "#field-phone", with no banner; the link focuses Phone — REQ-8, REQ-9, `AC-10`
- A book form 409 with no field errors shows the banner and no summary — REQ-9, `AC-11`
- Edge: the doctor form's availability error links to the availability section and focuses it — REQ-9, `AC-10`

web/src/__tests__/Picker.test.tsx
- A search field (searchbox with an id) with `picker-option` rows, not links, and choosing one calls onChange — REQ-10, REQ-11, REQ-20, `AC-12`
- A chosen value shows its label and "Change", which clears the choice — REQ-11, `AC-13`
- A search with no matches shows "No matches" — REQ-11, `AC-14`
- Edge: a field error still shows under the picker — REQ-9, `AC-9`

web/src/__tests__/SlotPicker.test.tsx
- The past slot shows "Past", the booked slot "Booked" with the time struck through (both disabled), the selected slot a ✓ with aria-pressed, and a plain free slot no marker. The accessible name stays the time — REQ-12, `AC-15`
- Edge: with nothing selected there is no check mark — REQ-12, `AC-15`

web/src/__tests__/HMS49States.test.tsx
- The appointments, doctors and patients lists show skeleton rows while loading; "Loading…" appears only as screen-reader-only polite text — REQ-13, `AC-16`
- The doctor detail page and the patient edit form show a skeleton block while loading — REQ-14, `AC-17`
- A search with no patients shows "No patients match." and leaves no skeleton row — REQ-15, `AC-18`
- The appointments list shows "1,477 appointments" (no "(s)") and "1 appointment" — REQ-16, REQ-17, `AC-19`
- The patients list shows "1,47,700 patients", not "147,700 patients" — REQ-16, `AC-20`

web/src/__tests__/format.test.ts
- `countOf` gives 1477, 1 and 0 appointments — REQ-16, REQ-17, `AC-19`
- `formatCount(147700)` is "1,47,700" — REQ-16, `AC-20`
- Edge: 999 has no separator and 1000 reads "1,000"; an irregular plural can be given — REQ-16, REQ-17

web/src/__tests__/DoctorDetailPage.test.tsx
- One appointment outside availability reads "1 appointment falls outside … Reschedule or cancel it.", with no "(s)" — REQ-17, `AC-21`
- Edge: two appointments read "2 appointments fall outside … them." — REQ-17, `AC-21`

## Known
- REQ-1, REQ-2, REQ-3, REQ-5, REQ-16: covered by the DashboardPage tests (AC-1, AC-2, AC-3, AC-5, AC-27).
- REQ-4, REQ-18, REQ-19, REQ-20: covered by the stylesheet text checks (AC-4, AC-22, AC-23, AC-24), because jsdom has no layout engine.
- REQ-6, REQ-7, REQ-8, REQ-9: covered by HMS49Forms (AC-6 to AC-11).
- REQ-10, REQ-11: covered by the Picker tests (AC-12, AC-13, AC-14).
- REQ-12: covered by the SlotPicker tests (AC-15).
- REQ-13, REQ-14, REQ-15: covered by HMS49States (AC-16, AC-17, AC-18).
- REQ-17: covered by format, HMS49States and DoctorDetailPage (AC-19, AC-21).

## Assumed
None.

## Unknown
- U-1 (non-blocking): AC-25 (REQ-21) and AC-26 (REQ-22) check the diff (no route, API, db or package change), which a unit test cannot see. The impl step's code[] lists only `web/src` files (C6), and the verifier's file list is the check. REQ-21's behaviour side is also covered by AC-3, AC-13 and AC-14. Should these two criteria be confirmed at the PR gate rather than by unit tests?
- Note on the self-check hint for AC-5 and AC-22: the value it finds, "2.2", is the WCAG version in "WCAG 2.2 AA", not test data. The tests check the AA text contrast minimum directly with the stylesheet's existing contrast function.

## Open questions
None new. The plan's non-blocking question about the availability editor's place (runs/run_01M9W84R30VVZPTZKP41FWFW36/open-questions.md#q-01) is still open for the tech lead.
