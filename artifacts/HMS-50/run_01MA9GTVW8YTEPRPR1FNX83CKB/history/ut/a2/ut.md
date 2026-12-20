---
schema: ut-result.v1
run_id: run_01MA9GTVW8YTEPRPR1FNX83CKB
step: ut
attempt: 2
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/impl.md, sha256: f32bb8b2b3a0d24e818abef41c417418efd79c0f1b723b13b9c814d9649f6d45}
  - {path: artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md, sha256: deba3df54d223b13d70a1223c96000f88a925d1f2c4d16f886846c8f1f305042}
  - {path: context/test-strategy.md, sha256: 5e2aaa484c80db824e24ead30ca1d3d6e0b6d7e9a5fb80e690e6a1b8463982b5}
  - {path: context/generated/test-layout.json, sha256: 325663739821a413251951aea918a7212b3f9ca4cbc85eab4add31f1d509b095}
pack_sha: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
claims:
  - {id: C1, text: "The change under test is the PatientsPage Name cell with the `isNewPatient` helper.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/impl.md#claim:C1"]}
  - {id: C2, text: "`todayIn` turns an instant into its YYYY-MM-DD day in a given zone, so the tests pick instants on either side of a hospital midnight.", cites: ["sample-system:web/src/lib/format.ts#L32"]}
  - {id: C3, text: "`addDaysTo` gives the window start, so the boundary tests use the day 6 days before today and the day before that.", cites: ["sample-system:web/src/lib/format.ts#L94"]}
  - {id: C4, text: "Web tests run with the browser zone set by `process.env.TZ` to UTC, so a test that passes on a hospital-day rule fails a browser-zone rule.", cites: ["sample-system:web/vitest.config.mts#L4"]}
  - {id: C5, text: "Without a provider, settings default to the zone `Asia/Kolkata`.", cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]}
  - {id: C6, text: "The zone tests wrap the page in `SettingsProvider` to set another hospital zone.", cites: ["sample-system:web/src/hooks/useSettings.tsx#L7"]}
  - {id: C7, text: "The Settings shape carries `timeZone`, which the zone tests set to UTC, an invalid name or an empty string.", cites: ["sample-system:web/src/api/types.ts#L13"]}
  - {id: C8, text: "The web Vitest config already uses `process.env`, so Node types are loaded and the test reads styles.css from disk with node:fs readFileSync.", cites: ["sample-system:web/vitest.config.mts#L4"]}
  - {id: C24, text: "In attempt 1 the stylesheet imported with ?raw came through empty, so the colour assertion got `expected undefined to be '#E7F1F2'`.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/verifier/ut/a1/test.log#L67"]}
  - {id: C25, text: "The badge-new rule in effect sets background `#E7F1F2` and text #0B4F56.", cites: ["sample-system:web/src/styles.css#L526"]}
  - {id: C9, text: "Status badges take their class from `status.toLowerCase()`, so the colour test checks badge-active, badge-inactive, badge-scheduled, badge-completed, badge-cancelled and badge-no_show.", cites: ["sample-system:web/src/components/StatusBadge.tsx#L6"]}
  - {id: C10, text: "The Active badge in effect uses background `#E1F3E7`.", cites: ["sample-system:web/src/styles.css#L518"]}
  - {id: C11, text: "The Inactive badge in effect uses background `#F1F2F4`.", cites: ["sample-system:web/src/styles.css#L523"]}
  - {id: C12, text: "The teal accent tint is background `#E7F1F2` with text #0B4F56.", cites: ["sample-system:web/src/styles.css#L314"]}
  - {id: C13, text: "Every pill draws its dot with `.badge::before`, so the no-dot test checks that badge-new hides it.", cites: ["sample-system:web/src/styles.css#L215"]}
  - {id: C14, text: "The tag colour test follows the answer `Teal accent`.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-01"]}
  - {id: C15, text: "The dot test follows the answer `No dot`.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-02"]}
  - {id: C16, text: "The clock and zone tests follow the answer `Browser clock, hospital zone`.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: C17, text: "Each new test name starts with its requirement id, as every requirement needs a test whose name `starts with its ID`.", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C18, text: "Web tests use Vitest with `jsdom` and Testing Library.", cites: ["context/test-strategy.md#layers"]}
  - {id: C19, text: "The verifier `skips coverage`, so this run reports none.", cites: ["context/test-strategy.md#gaps"]}
  - {id: C20, text: "The patient list tests live in `web/src/__tests__/PatientsPage.test.tsx`, which this step extends.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
  - {id: C21, text: "Existing patient list tests register their patients at `2026-10-01T04:30:00Z`, outside the fixed test window.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md#claim:C25"]}
  - {id: C22, text: "An invalid or missing settings zone falls back to `Asia/Kolkata`.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/impl.md#claim:C8"]}
  - {id: C23, text: "The list sends `registeredAt` as a non-nullable UTC ISO instant.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md#item:EP-1"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: [AS-1]
unknown:
  - {id: U-1, blocking: false}
  - {id: U-2, blocking: false}
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: "Should the patient list guard against a registeredAt that is not a valid date, or is the API contract enough?"
    why: "hospitalDay catches a bad zone, but its fallback calls todayIn again with the same Invalid Date, which throws, so one malformed row would break the whole list render."
    evidence: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/plan.md#item:EP-1", "artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/impl.md#claim:C8", "sample-system:web/src/lib/format.ts#L32"]
    options: ["Leave as is: the API always sends an ISO instant", "Add a guard in a follow-up ticket so a bad date shows no tag"]
    default: "Leave as is: the API always sends an ISO instant"
code:
  - repo: sample-system
    base_sha: 6437b9d6372d95f6b24a64471137d18cf07c03a5
    head_sha: ab16a7bab8d605794adafc60bb0e3436c0ac757e
    diff_sha256: f5d3e43b0c2e5bfe0bcd718ff673c958e37660d39584a4428d40309f6a6762b6
    files: [web/src/__tests__/PatientsPage.test.tsx]
resolves:
  - {id: H3, how: "The two style tests now read styles.css from disk with readFileSync, because Vitest replaced the ?raw CSS import with an empty string."}
---
# Unit tests: HMS-50

## Summary
This step extends web/src/__tests__/PatientsPage.test.tsx (C20), the Vitest, jsdom and Testing Library suite (C18). The suite already held the 13 New-tag cases that the implement step wrote. This step adds 8 cases for the gaps: the in-effect colours and the hidden dot from styles.css (AC-9, A-01, A-02), exact boundary seconds on both sides of the window, a registration on a later hospital day than today, the zone taken from settings, and the fallback to Asia/Kolkata for an invalid or empty zone (C22). It also adds a mixed list in which only the rows inside the window carry the tag. Today comes from a fixed fake browser clock, per A-03 (C16). The browser zone in tests is UTC (C4), so every hospital-day case would fail under a browser-zone or UTC-day rule. Each new test name starts with its requirement id (C17).

Retry of attempt 1 (H3): the two style tests failed because the stylesheet came through empty (C24). The CSS itself is right (C25), so the test was at fault, not the code. The two style tests now read styles.css from disk with readFileSync, because Vitest replaced the ?raw CSS import with an empty string. Node types are already loaded for the web project (C8). ruleValue now also checks that the text it read contains .badge-new, so an empty stylesheet fails loudly and can no longer let the dot test's "no display rule" checks pass by accident. No other test changed. Local type-check and lint passed. tsl records the tests and coverage in checks.json when it runs the verifier (H3). The verifier skips coverage for this project (C19). No production code was changed.

## Tests
web/src/__tests__/PatientsPage.test.tsx, describe "PatientsPage New tag (HMS-50)". These cases were added by the implement step and are kept unchanged:
- "HMS-50 REQ-1, REQ-3: a patient registered on the 7th hospital day back shows the New tag after the name": 10 Dec 12:00 local with today 16 Dec shows the tag right after the link. REQ-1, REQ-3, AC-1.
- "HMS-50 REQ-1, REQ-3: a patient registered today shows the New tag": 16 Dec 08:30 local shows the tag. REQ-1, REQ-3, AC-5.
- "HMS-50 REQ-5: a patient registered the day before the window shows no tag": 9 Dec 12:00 local shows no tag. REQ-5, REQ-3, AC-2.
- "HMS-50 REQ-4: registration just after hospital midnight counts by the hospital day, not the UTC day": 2026-12-09T19:00:00Z (10 Dec 00:30 local) shows the tag. REQ-4, REQ-3, AC-3.
- "HMS-50 REQ-4: today is the hospital's day on the browser clock, not the UTC day": with the clock at 2026-12-16T19:00:00Z, 10 Dec shows no tag. It fails if today were the UTC or browser-zone day, the options A-03 did not choose. REQ-4, REQ-5, AC-4.
- "HMS-50 REQ-6: an Inactive patient in the window shows the tag and keeps the Inactive badge": REQ-6, AC-6.
- "HMS-50 REQ-2: the name stays the only link and the tag sits outside it": patient 5 has one link to /patients/5 whose text is exactly the name, and the tag is not inside it. REQ-2, AC-7.
- "HMS-50 REQ-8: the tag reads \"New patient\" to screen readers and shows \"New\"": REQ-8, AC-8.
- "HMS-50 REQ-7: the tag uses the badge style with the badge-new class": REQ-7, AC-9 (classes).
- "HMS-50 REQ-9, REQ-12, REQ-11: with a search, status filter and page the tag shows and the request is unchanged": ?q=Test&status=INACTIVE&page=2 shows the tag and sends exactly one request with those parameters. REQ-9, REQ-11, REQ-12, AC-10, AC-13.
- "HMS-50 REQ-12: columns, cells and row order stay the same with tagged and untagged rows": seven columns in order, seven cells per row, and the untagged row stays first. REQ-12, AC-11, AC-14.
- "HMS-50 REQ-12: the count line still reads the total": total 12 reads 12 patients. REQ-12, AC-12.
- "HMS-50 REQ-12: paging is unchanged with a tagged row on the page": 21–40 of 50, both buttons enabled, and Next requests page=3. REQ-12, AC-17.

These cases are added in this step:
- "HMS-50 REQ-7: the badge-new rule in effect is the teal accent tint #E7F1F2 / #0B4F56, unlike every status badge": the last badge-new rule in styles.css sets background #E7F1F2 and text #0B4F56 (C25), the teal accent tint (C12). Active is #E1F3E7 (C10), Inactive is #F1F2F4 (C11), and no status badge in effect uses #E7F1F2 (C9). It fails if another colour than the Teal accent of A-01 was used (C14). REQ-7, AC-9.
- "HMS-50 REQ-7: the badge-new rule hides the leading status dot": badge-new::before is display none, and Active and Inactive keep their dot (C13). It fails if the dot was kept, the option A-02 did not choose (C15). REQ-7, AC-9.
- "HMS-50 REQ-3 edge: the last second before the window (23:59:59 local on 9 Dec) shows no tag": 2026-12-09T18:29:59Z shows no tag, while 2026-12-09T18:30:00Z (10 Dec 00:00 local) shows it (C2, C3). REQ-3, REQ-5, AC-2, AC-3.
- "HMS-50 REQ-3 edge: a registration on a later hospital day than today (browser clock behind) shows no tag": 17 Dec shows no tag, and 16 Dec 23:59:59 local, still today, shows it. REQ-3, AC-5.
- "HMS-50 REQ-4: the hospital zone comes from settings, so a UTC hospital puts 9 Dec 19:00Z before the window": with settings zone UTC, the AC-3 instant falls on 9 Dec and shows no tag, so the zone is read from settings and not hard-coded (C6, C7). REQ-4, AC-3.
- "HMS-50 REQ-4 error: an invalid settings zone falls back to Asia/Kolkata": with zone Not/A_Zone, 10 Dec 00:30 local shows the tag and 9 Dec 12:00 local does not (C22). REQ-4, AC-3, AC-2.
- "HMS-50 REQ-4 error: an empty settings zone falls back to Asia/Kolkata": with the clock at 17 Dec 00:30 local, 10 Dec shows no tag and 11 Dec 00:30 local shows it. A UTC fallback would tag both. REQ-4, AC-4.
- "HMS-50 REQ-1, REQ-5: in one list only the rows inside the window carry the tag": with rows for today, 9 Dec, 10 Dec and 1 Oct, only the first and third are tagged. REQ-1, REQ-5, AC-1, AC-2, AC-5.

Existing cases in the same file that check AC-16 (their patients register at 2026-10-01T04:30:00Z, C21), with their code unedited:
- "HMS-2: shows \"-\" when the patient has no upcoming Scheduled appointment": REQ-13, AC-16.
- "HMS-2: an upcoming appointment still shows its doctor, linked to the appointment": REQ-13, AC-16.
- "REQ-1, REQ-5: shows every match from total, not only the rows on this page", "REQ-2: the count follows a change of the search text", "REQ-1: a failed list request shows the error and no count line", "REQ-1: one match reads \"1 patient\"" and "REQ-3, REQ-4: no match shows \"0 patients\" and keeps the empty message" (LIVE-1 IDs): REQ-13, AC-16.

AC-15 is not a unit-test property; see U-2.

## Known
- REQ-1, REQ-3, REQ-5: the tag shows from 00:00 local on the day 6 days before today through the end of today, and not outside that range (AC-1, AC-2, AC-5 and the boundary cases, C2, C3).
- REQ-2: the name stays the only link and the tag sits after it (AC-7).
- REQ-4: both days are hospital days from the browser clock in the settings zone, falling back to Asia/Kolkata (C4, C5, C22, A-03 via C16).
- REQ-6: an Inactive patient is tagged and keeps the Inactive badge (AC-6).
- REQ-7: badge plus badge-new, the teal tint in effect and no dot (C10 to C15).
- REQ-8: the visible New is aria-hidden and the sr-only text reads New patient (AC-8).
- REQ-9: the tag shows with a search, a status filter and page 2 (AC-10).
- REQ-10: this step changes only the test file (code[].files). The implement step's diff covers the two production files; see U-2.
- REQ-11: one GET /api/patients request and no other request for the tag (AC-13, C23).
- REQ-12: columns, cells, row order, count line, request and paging are unchanged with tagged rows (AC-11 to AC-14, AC-17).
- REQ-13: the existing HMS-2 and LIVE-1 cases are unedited (C21). Only the import lines at the top of the file gained names for the new cases.

## Assumed
- AS-1: AC-9 colours and the dot are checked by reading styles.css from disk as text (C8) and taking the value of the last plain rule for each exact selector. jsdom does not lay out pseudo-elements (C18). Trade-off: rules inside media queries and specificity are ignored. That holds for the badge rules, which are plain top-level class selectors (C10, C11).

## Unknown
- U-1: a registeredAt that is not a valid date would throw in hospitalDay, because its fallback calls todayIn again with the same Invalid Date, and the list would fail to render. The API contract sends a non-nullable ISO instant (C23), so no test is written for it. Question Q-01: should the page guard against it?
- U-2: AC-15 (the diff touches only PatientsPage.tsx, styles.css and the test file) is a property of the change's diff, not of runtime behaviour, so it cannot be unit-tested. The run's code[] checks it (H5). This step's own diff touches only web/src/__tests__/PatientsPage.test.tsx. No question for the user.

## Open questions
- Q-01 (non-blocking, ask the tech lead): should the patient list guard against a registeredAt that is not a valid date, or is the API contract enough? Default: leave as is, because the API always sends an ISO instant.
