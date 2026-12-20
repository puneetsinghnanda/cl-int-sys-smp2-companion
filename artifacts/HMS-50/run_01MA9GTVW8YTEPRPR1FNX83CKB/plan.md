---
schema: change-plan.v1
run_id: run_01MA9GTVW8YTEPRPR1FNX83CKB
step: plan
attempt: 2
skill: change-plan@1.1.0
inputs:
  - {path: artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md, sha256: 3eb111466dfce141a45679a2db1a29e2762621b78e31e5fe1bb2eba1efba8677}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: d37506fa79f3bbd7b3c58bc8fb65d64e13316e9b8b94b42a899f679176c8eb09}
  - {path: context/architecture.md, sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d}
  - {path: context/conventions.md, sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8}
  - {path: context/generated/module-map.json, sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d}
  - {path: context/generated/api-inventory.json, sha256: 0a3635e6f8ac48b970653af93229d711a2d0a5f0988348880c231d64c9224960}
pack_sha: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
claims:
  - {id: C1, text: "Every patient list item already carries `registeredAt` as a string.", cites: ["sample-system:web/src/api/types.ts#L88"]}
  - {id: C2, text: "The API fills registeredAt from the patient row's `created_at` as an ISO instant.", cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]}
  - {id: C3, text: "The dashboard tile figure `new_patients` counts patients by created_at from the start of the window to the end of today.", cites: ["sample-system:api/src/services/dashboardService.ts#L121"]}
  - {id: C4, text: "The dashboard window starts at the local day `addDays(today, -6)`, so it covers today and the 6 days before.", cites: ["sample-system:api/src/services/dashboardService.ts#L111"]}
  - {id: C5, text: "`todayIn` returns the YYYY-MM-DD date of an instant in a given time zone.", cites: ["sample-system:web/src/lib/format.ts#L32"]}
  - {id: C6, text: "`addDaysTo` returns the YYYY-MM-DD day n days after a given day.", cites: ["sample-system:web/src/lib/format.ts#L94"]}
  - {id: C7, text: "PatientsPage already reads the hospital zone with `useSettings`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L24"]}
  - {id: C8, text: "Settings default to the zone `Asia/Kolkata` until GET /api/settings answers.", cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]}
  - {id: C9, text: "PatientsPage falls back to `Asia/Kolkata` when the settings zone is missing or invalid.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L13-L19"]}
  - {id: C10, text: "The Name cell is a single link with class `cell-link` to the patient page.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L84"]}
  - {id: C11, text: "Status badges render as `badge` plus a class named after the status.", cites: ["sample-system:web/src/components/StatusBadge.tsx#L6"]}
  - {id: C12, text: "The shared pill style is the `.badge` class.", cites: ["sample-system:web/src/styles.css#L213"]}
  - {id: C13, text: "The Active status badge in effect uses background `#E1F3E7`.", cites: ["sample-system:web/src/styles.css#L518"]}
  - {id: C14, text: "The Inactive status badge in effect uses background `#F1F2F4`.", cites: ["sample-system:web/src/styles.css#L523"]}
  - {id: C15, text: "The accent tint for a selected option is background `#E7F1F2` with text #0B4F56.", cites: ["sample-system:web/src/styles.css#L314", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-01"]}
  - {id: C16, text: "The warning badge already hides the dot with `badge-warning::before`.", cites: ["sample-system:web/src/styles.css#L223", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-02"]}
  - {id: C17, text: "A visually hidden text class `sr-only` already exists.", cites: ["sample-system:web/src/styles.css#L98"]}
  - {id: C18, text: "The hospital time zone is `Asia/Kolkata`.", cites: ["context/intent-baseline.md#constraints"]}
  - {id: C19, text: "Today uses the hospital time zone `HOSPITAL_TZ`, not UTC.", cites: ["context/architecture.md#time-and-slots"]}
  - {id: C20, text: "The list has seven columns ending with `Next appointment`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L71-L77"]}
  - {id: C21, text: "The count line reads the response total as `patients`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L44"]}
  - {id: C22, text: "The list request sends q, status and `page` from the URL.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L26"]}
  - {id: C23, text: "Rows are rendered in response order with `list.data.items.map`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L81"]}
  - {id: C24, text: "The patient list test file is `web/src/__tests__/PatientsPage.test.tsx`.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
  - {id: C25, text: "Existing patient list tests register their patients at `2026-10-01T04:30:00Z`.", cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]}
  - {id: C26, text: "The patient list endpoint is served from `api/src/routes/patients.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]}
  - {id: C27, text: "The web module is rooted at `web/package.json`.", cites: ["context/generated/module-map.json#module:sample-system:web"]}
  - {id: C28, text: "The page component `PatientsPage` is declared in web/src/pages/PatientsPage.tsx.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C29, text: "A period is a run of whole `hospital-local days` ending today.", cites: ["context/glossary.md#period"]}
  - {id: C30, text: "The page reads today from the `Browser clock, hospital zone` choice: todayIn on the browser clock with the settings zone.", cites: ["runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: C31, text: "The list passes the response page, page_size and total to the `Pagination` control.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L103"]}
  - {id: C32, text: "The Pagination control shows the visible range of the total, like `1–20 of 50`, with Previous and Next.", cites: ["sample-system:web/src/components/Pagination.tsx#L8"]}
resolves:
  - {id: F-1, how: "AC-17 now checks the paging partition of REQ-12 on its own: the Pagination control keeps its page, page size and total with a tagged row on the page."}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: New tag after the name, type: functional, status: known, statement: "On the patient list, a patient registered in the last 7 days shows a small `New` tag right after their name in the Name column.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L23-L24"]}
  - {id: REQ-2, title: Name stays the only link, type: constraint, status: known, statement: "The name stays a link to the patient page and the tag is not part of the link.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L84"]}
  - {id: REQ-3, title: Same window as the Dashboard tile, type: functional, status: known, statement: "A patient counts as new when the registration date in the hospital time zone is today or one of the 6 days before, the same window as the Dashboard tile.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L26-L27", "sample-system:api/src/services/dashboardService.ts#L111"]}
  - {id: REQ-4, title: Hospital day near midnight, type: constraint, status: known, statement: "Both today and the registration date are hospital-local days in Asia/Kolkata, read from the browser clock; neither the browser's own zone nor the UTC day decides them.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L27-L29", "context/intent-baseline.md#constraints", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: REQ-5, title: No tag before the window, type: functional, status: known, statement: "Patients registered before that window show no tag.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L30"]}
  - {id: REQ-6, title: Active and Inactive alike, type: functional, status: known, statement: "Active and Inactive patients are treated the same: the tag depends only on the registration date.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L30-L31"]}
  - {id: REQ-7, title: Badge style in teal without a dot, type: non-functional, status: known, statement: "The tag uses the existing `badge` style in the teal accent tint (background #E7F1F2, text #0B4F56), which no status badge uses, and shows no leading dot.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L32", "sample-system:web/src/styles.css#L314", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-01", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-02"]}
  - {id: REQ-8, title: Accessible text, type: non-functional, status: known, statement: "The tag has the accessible text `New patient`, so a screen reader does not read just New.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L32-L33"]}
  - {id: REQ-9, title: Every page and filter, type: functional, status: known, statement: "The tag shows on every page of the list and with any search or status filter.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L34-L35"]}
  - {id: REQ-10, title: Files that change, type: constraint, status: known, statement: "Only `web/src/pages/PatientsPage.tsx` and web/src/styles.css change, plus the patient list test.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L36-L37"]}
  - {id: REQ-11, title: No API or database change, type: constraint, status: known, statement: "No API or database change is made; the tag uses the `registeredAt` the list response already sends.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L19-L20", "artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L37"]}
  - {id: REQ-12, title: List behaviour unchanged, type: constraint, status: known, statement: "The columns, sort order, search, filters, count and paging of the patient list are unchanged, for rows with and without the tag.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L37-L38", "sample-system:web/src/pages/PatientsPage.tsx#L71-L77", "sample-system:web/src/pages/PatientsPage.tsx#L44", "sample-system:web/src/pages/PatientsPage.tsx#L26", "sample-system:web/src/pages/PatientsPage.tsx#L81", "sample-system:web/src/pages/PatientsPage.tsx#L103"]}
  - {id: REQ-13, title: Existing tests pass unchanged, type: constraint, status: known, statement: "The existing patient list tests pass unchanged.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L38", "context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
unknowns: []
questions: []
glossary:
  - {term: New tag, found: false, definition: "A small badge after a patient's name on the patient list, shown when the patient's hospital-local registration date is today or one of the 6 days before (the same window as the Dashboard tile's newly registered count)."}
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
  - {term: Dashboard, found: true}
  - {term: Tile, found: true}
  - {term: Period, found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: "Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-10T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 10 Dec), when the patient list loads, then that patient's Name cell shows the New tag right after the name.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L28-L29"]}
  - {id: AC-2, reqs: [REQ-5, REQ-3], text: "Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-09T06:30:00Z (12:00 local on 9 Dec, the day before the window starts), when the patient list loads, then that patient's row shows no New tag.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L28-L30"]}
  - {id: AC-3, reqs: [REQ-4, REQ-3], text: "Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-09T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 local on 10 Dec, just after local midnight while the UTC date is still 9 Dec), when the patient list loads, then that patient shows the New tag.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L27-L29", "context/intent-baseline.md#constraints"]}
  - {id: AC-4, reqs: [REQ-4, REQ-5], text: "Given the browser clock reads 2026-12-16T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 local on 17 Dec, after local midnight while the UTC date is still 16 Dec) and a patient registered at 2026-12-10T06:30:00Z (12:00 local on 10 Dec), when the patient list loads, then that patient shows no New tag, because the hospital's today is 17 Dec and the window starts on 11 Dec.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L27-L28", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: AC-5, reqs: [REQ-1, REQ-3], text: "Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-16T03:00:00Z (08:30 local on 16 Dec, today itself), when the patient list loads, then that patient shows the New tag.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L26-L27"]}
  - {id: AC-6, reqs: [REQ-6], text: "Given today is 16 Dec 2026 in Asia/Kolkata and an Inactive patient registered at 2026-12-12T06:30:00Z (12:00 local on 12 Dec), when the patient list loads, then that patient shows the New tag, and the Status column still shows the Inactive badge.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L30-L31", "sample-system:web/src/components/StatusBadge.tsx#L6"]}
  - {id: AC-7, reqs: [REQ-2], text: "Given a patient with id 5 who shows the New tag, when the Name cell is inspected, then the cell holds one link to /patients/5 whose text is exactly the patient's full name, and the tag is an element after that link, outside it.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L84"]}
  - {id: AC-8, reqs: [REQ-8], text: "Given a patient who shows the New tag, when the tag is read by a screen reader (its accessible text), then it reads New patient and not New alone, while the visible text is New.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L32-L33", "sample-system:web/src/styles.css#L98"]}
  - {id: AC-9, reqs: [REQ-7], text: "Given an Active patient who shows the New tag, when its styles are checked, then the tag has class badge plus badge-new, its background is #E7F1F2 and its text #0B4F56 (the Active badge background is #E1F3E7 and the Inactive one #F1F2F4), and it shows no leading dot.", cites: ["sample-system:web/src/styles.css#L314", "sample-system:web/src/styles.css#L518", "sample-system:web/src/styles.css#L523", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-01", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-02"]}
  - {id: AC-10, reqs: [REQ-9], text: "Given today is 16 Dec 2026 in Asia/Kolkata and the list URL is ?q=Test&status=INACTIVE&page=2 with a response row registered at 2026-12-12T06:30:00Z (12:00 local on 12 Dec), when the patient list loads, then that row shows the New tag.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L34-L35"]}
  - {id: AC-11, reqs: [REQ-12], text: "Given a response with one patient who shows the New tag and one who does not, when the patient list loads, then the header still shows exactly the seven columns Code, Name, Age, Gender, Phone, Status and Next appointment, in that order, and both rows have seven cells.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L71-L77"]}
  - {id: AC-12, reqs: [REQ-12], text: "Given a response whose total is 12 and whose page holds a patient who shows the New tag, when the patient list loads, then the count line reads 12 patients, taken from the total as before.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L44"]}
  - {id: AC-13, reqs: [REQ-12, REQ-11], text: "Given the list URL is ?q=Test&status=INACTIVE&page=2, when the patient list loads, then it sends one GET /api/patients request with exactly q=Test, status=INACTIVE and page=2, as before, and no other request is made for the tag.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L26", "sample-system:web/src/api/client.ts#L74"]}
  - {id: AC-14, reqs: [REQ-12], text: "Given today is 16 Dec 2026 in Asia/Kolkata and a response that lists a patient registered at 2026-10-01T04:30:00Z before a patient registered at 2026-12-12T06:30:00Z, when the patient list loads, then the rows keep the response order, so the untagged patient stays first.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L81"]}
  - {id: AC-15, reqs: [REQ-10, REQ-11], text: "Given the implemented change, when its diff is listed, then it touches only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, with no file under api/ or db/.", cites: ["artifacts/HMS-50/run_01MA9GTVW8YTEPRPR1FNX83CKB/ticket.md#L36-L37"]}
  - {id: AC-16, reqs: [REQ-13], text: "Given the existing cases in web/src/__tests__/PatientsPage.test.tsx (patients registered at 2026-10-01T04:30:00Z), when the web tests run after the change, then every existing case passes with its code unedited.", cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7", "context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
  - {id: AC-17, reqs: [REQ-12], text: "Given a response with page 2, page_size 20 and total 50 whose rows include a patient who shows the New tag, when the patient list loads, then the Pagination control still shows the range 21–40 of 50 (page 2 at 20 per page: first row (2 − 1) × 20 + 1 = 21, last row 2 × 20 = 40) with Previous and Next both enabled, and choosing Next sets page=3 in the URL as before.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L103", "sample-system:web/src/pages/PatientsPage.tsx#L28-L33", "sample-system:web/src/components/Pagination.tsx#L8-L20", "context/conventions.md#lists"]}
components:
  - {id: CO-1, name: "PatientsPage Name cell and isNewPatient helper", module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-17], trade_off: "The window is computed in the page from the browser clock (no extra request), so a wrong browser clock shifts the window; the user chose this over reading the server's dashboard today.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "sample-system:web/src/lib/format.ts#L32", "sample-system:web/src/lib/format.ts#L94", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-03"]}
  - {id: CO-2, name: "badge-new style", module: "module:sample-system:web", change: changed, serves: [REQ-7, REQ-10, AC-9, AC-15], trade_off: "Reuses the accent tint already in the palette instead of a new colour; the old, overridden .badge-active rule used the same tint, which a reader of the stylesheet may notice.", cites: ["sample-system:web/src/styles.css#L213", "sample-system:web/src/styles.css#L314", "sample-system:web/src/styles.css#L223", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-01", "runs/run_01MA9GTVW8YTEPRPR1FNX83CKB/ide-answers.md#a-02"]}
  - {id: CO-3, name: "Patient list tests for the New tag", module: "module:sample-system:web", change: changed, serves: [REQ-10, REQ-13, AC-15, AC-16], trade_off: "New cases are appended with a fixed clock; existing cases are left untouched, so they keep running on the real clock with patients registered long before any current window.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/patients, change: existing, component: CO-1, serves: [REQ-11, AC-13], trade_off: "No API change: the existing registeredAt is enough, so the tag rule lives in the web app only.", fields: [{name: registeredAt, type: string, nullable: false, format: "UTC ISO-8601 instant from created_at", example: "2026-12-10T06:30:00.000Z", status: known}], cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:web/src/api/types.ts#L88", "sample-system:api/src/repositories/patientRepo.ts#L96"]}
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Teal accent (proposed default)", decides: [REQ-7, AC-9, CO-2, C15]}
  - {id: A-02, kind: question, about: Q-02, answer: "No dot (proposed default)", decides: [REQ-7, AC-9, CO-2, C16]}
  - {id: A-03, kind: question, about: Q-03, answer: "Browser clock, hospital zone (proposed default)", decides: [REQ-4, AC-4, CO-1, C30]}
---
# Change plan: HMS-50

## Summary
HMS-50 asks the patient list to show a small "New" tag after the name of each patient registered in
the last 7 days, using the same hospital-local window as the Dashboard tile. The change stays in the
web app: the list response already carries `registeredAt` (C1), filled from the same `created_at` the
tile counts (C2, C3). The main risks are the date boundary near midnight (hospital day versus browser
or UTC day), keeping the name the only link, and leaving every existing list behaviour and test as it is.

## Requirements
- REQ-1 New tag after the name (known): a patient registered in the last 7 days shows a small `New` tag right after their name in the Name column.
- REQ-2 Name stays the only link (known): the name stays a link to the patient page and the tag is not part of the link.
- REQ-3 Same window as the Dashboard tile (known): new means the hospital-local registration date is today or one of the 6 days before.
- REQ-4 Hospital day near midnight (known): today and the registration date are Asia/Kolkata days read from the browser clock, never the browser's own zone or the UTC day.
- REQ-5 No tag before the window (known): patients registered before the window show no tag.
- REQ-6 Active and Inactive alike (known): the tag depends only on the registration date.
- REQ-7 Badge style in teal without a dot (known): existing `badge` style, teal accent tint (#E7F1F2 / #0B4F56), no leading dot.
- REQ-8 Accessible text (known): the tag's accessible text is "New patient".
- REQ-9 Every page and filter (known): the tag shows on every page and with any search or status filter.
- REQ-10 Files that change (known): only web/src/pages/PatientsPage.tsx and web/src/styles.css, plus the patient list test.
- REQ-11 No API or database change (known): the existing `registeredAt` is used.
- REQ-12 List behaviour unchanged (known): columns, sort order, search, filters, count and paging stay as they are.
- REQ-13 Existing tests pass unchanged (known).

## Known
- REQ-1, REQ-2: ticket acceptance criterion 1 (ticket L23-L25).
- REQ-3, REQ-4: ticket criterion 2 (L26-L29), the baseline zone Asia/Kolkata, and A-03 for the browser clock.
- REQ-5, REQ-6: ticket criterion 3 (L30).
- REQ-7: ticket criterion 4 (L32) with A-01 (colour) and A-02 (no dot).
- REQ-8: ticket criterion 4 (L33).
- REQ-9: ticket criterion 5 (L34-L35).
- REQ-10, REQ-11, REQ-12, REQ-13: ticket criterion 6 (L36-L38) and the ticket note that the list already sends registeredAt (L19-L20).

## Assumed
None

## Unknown
None

## Open questions
No open questions.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): which colour should the tag use? Answer: "Teal accent (proposed default)". Decides REQ-7, AC-9, CO-2, C15. No mismatch: the ticket asks only for a colour different from the status badges.
- A-02 (Q-02, answered by eng-3fd6): should the tag keep the badge dot? Answer: "No dot (proposed default)". Decides REQ-7, AC-9, CO-2, C16. No mismatch.
- A-03 (Q-03, answered by eng-3fd6): where does the list get today? Answer: "Browser clock, hospital zone (proposed default)". Decides REQ-4, AC-4, CO-1, C30. No mismatch: the ticket forbids API changes and asks for the hospital's day.

Glossary follow-ups:
- New tag (not in the glossary): a small badge after a patient's name on the patient list, shown when the patient's hospital-local registration date is today or one of the 6 days before (the same window as the Dashboard tile's newly registered count).

## Out of scope
- The Dashboard tile itself: it counts Active patients only (C3), while the list tags Active and Inactive patients alike (REQ-6). The ticket keeps the tile as it is.
- Tagging patients anywhere else (global search, patient page): the ticket names the patient list only.
- A filter or sort by "new": not asked; REQ-12 keeps filters and sort unchanged.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-10T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 10 Dec), when the patient list loads, then that patient's Name cell shows the New tag right after the name.
- AC-2 (REQ-5, REQ-3): Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-09T06:30:00Z (12:00 local on 9 Dec, the day before the window starts), when the patient list loads, then that patient's row shows no New tag.
- AC-3 (REQ-4, REQ-3): Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-09T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 local on 10 Dec, just after local midnight while the UTC date is still 9 Dec), when the patient list loads, then that patient shows the New tag.
- AC-4 (REQ-4, REQ-5): Given the browser clock reads 2026-12-16T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 local on 17 Dec, after local midnight while the UTC date is still 16 Dec) and a patient registered at 2026-12-10T06:30:00Z (12:00 local on 10 Dec), when the patient list loads, then that patient shows no New tag, because the hospital's today is 17 Dec and the window starts on 11 Dec.
- AC-5 (REQ-1, REQ-3): Given today is 16 Dec 2026 in Asia/Kolkata and a patient registered at 2026-12-16T03:00:00Z (08:30 local on 16 Dec, today itself), when the patient list loads, then that patient shows the New tag.
- AC-6 (REQ-6): Given today is 16 Dec 2026 in Asia/Kolkata and an Inactive patient registered at 2026-12-12T06:30:00Z (12:00 local on 12 Dec), when the patient list loads, then that patient shows the New tag, and the Status column still shows the Inactive badge.
- AC-7 (REQ-2): Given a patient with id 5 who shows the New tag, when the Name cell is inspected, then the cell holds one link to /patients/5 whose text is exactly the patient's full name, and the tag is an element after that link, outside it.
- AC-8 (REQ-8): Given a patient who shows the New tag, when the tag is read by a screen reader (its accessible text), then it reads New patient and not New alone, while the visible text is New.
- AC-9 (REQ-7): Given an Active patient who shows the New tag, when its styles are checked, then the tag has class badge plus badge-new, its background is #E7F1F2 and its text #0B4F56 (the Active badge background is #E1F3E7 and the Inactive one #F1F2F4), and it shows no leading dot.
- AC-10 (REQ-9): Given today is 16 Dec 2026 in Asia/Kolkata and the list URL is ?q=Test&status=INACTIVE&page=2 with a response row registered at 2026-12-12T06:30:00Z (12:00 local on 12 Dec), when the patient list loads, then that row shows the New tag.
- AC-11 (REQ-12): Given a response with one patient who shows the New tag and one who does not, when the patient list loads, then the header still shows exactly the seven columns Code, Name, Age, Gender, Phone, Status and Next appointment, in that order, and both rows have seven cells.
- AC-12 (REQ-12): Given a response whose total is 12 and whose page holds a patient who shows the New tag, when the patient list loads, then the count line reads 12 patients, taken from the total as before.
- AC-13 (REQ-12, REQ-11): Given the list URL is ?q=Test&status=INACTIVE&page=2, when the patient list loads, then it sends one GET /api/patients request with exactly q=Test, status=INACTIVE and page=2, as before, and no other request is made for the tag.
- AC-14 (REQ-12): Given today is 16 Dec 2026 in Asia/Kolkata and a response that lists a patient registered at 2026-10-01T04:30:00Z before a patient registered at 2026-12-12T06:30:00Z, when the patient list loads, then the rows keep the response order, so the untagged patient stays first.
- AC-15 (REQ-10, REQ-11): Given the implemented change, when its diff is listed, then it touches only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, with no file under api/ or db/.
- AC-16 (REQ-13): Given the existing cases in web/src/__tests__/PatientsPage.test.tsx (patients registered at 2026-10-01T04:30:00Z), when the web tests run after the change, then every existing case passes with its code unedited.
- AC-17 (REQ-12): Given a response with page 2, page_size 20 and total 50 whose rows include a patient who shows the New tag, when the patient list loads, then the Pagination control still shows the range 21–40 of 50 (page 2 at 20 per page: first row (2 − 1) × 20 + 1 = 21, last row 2 × 20 = 40) with Previous and Next both enabled, and choosing Next sets page=3 in the URL as before.

## Overview
The page gains a small helper, `isNewPatient(registeredAt, timeZone, now)`, in web/src/pages/PatientsPage.tsx.
It takes the hospital zone from `useSettings` (C7, default Asia/Kolkata, C8), falls back to Asia/Kolkata
when the zone is invalid, as `startsAt` already does (C9), and computes `today = todayIn(zone, now)` and
`day = todayIn(zone, new Date(registeredAt))` (C5). The patient is new when
`addDaysTo(today, -6) <= day <= today` (C6), comparing YYYY-MM-DD strings. That is the same local window
the dashboard uses (C4) over the same column (C2, C3). Per A-03, `now` is the browser clock.
Trade-off: no extra request, but a wrong browser clock shifts the window.

In the Name cell, the tag is rendered after the existing `cell-link` link (C10), never inside it:
`<span className="badge badge-new"><span aria-hidden="true">New</span><span className="sr-only">New patient</span></span>`.
The visible text is New, and screen readers get "New patient" from the existing `sr-only` class (C17).
Trade-off: a hidden-text span rather than `aria-label` on a plain span, which some screen readers ignore.

web/src/styles.css gains one rule, `.badge-new`, on top of `.badge` (C12): the teal accent tint #E7F1F2 /
#0B4F56 (A-01, C15), which differs from the Active (C13) and Inactive (C14) badges, and the dot is hidden
the way `.badge-warning` already hides it (A-02, C16).

Partitions of REQ-12 (unchanged behaviour): rows with the tag and rows without it. The columns (C20),
the count line (C21), the request parameters (C22), the row order (C23) and the paging control (C31, C32)
stay the same in both. AC-11 to AC-14 and AC-17 each check one of these with a tagged row present.
AC-17 now checks the paging partition of REQ-12 on its own: the Pagination control keeps its page, page size and total with a tagged row on the page. Existing tests register patients long before any
current window (C25), so they never see the tag and pass unedited (REQ-13).

## Components
- CO-1 PatientsPage Name cell and isNewPatient helper (changed, module:sample-system:web, web/src/pages/PatientsPage.tsx): serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-17. Trade-off: browser clock in the hospital zone, no extra request (A-03).
- CO-2 badge-new style (changed, module:sample-system:web, web/src/styles.css): serves REQ-7, REQ-10, AC-9, AC-15. Trade-off: reuses the palette's accent tint rather than a new colour (A-01, A-02).
- CO-3 Patient list tests for the New tag (changed, module:sample-system:web, web/src/__tests__/PatientsPage.test.tsx): serves REQ-10, REQ-13, AC-15, AC-16. Trade-off: new cases use a fixed clock and existing cases are left untouched.

Endpoints:
- GET /api/patients — existing (CO-1; serves REQ-11, AC-13). Fields used, unchanged: `registeredAt` (string, not nullable, UTC ISO-8601 instant from created_at, example 2026-12-10T06:30:00.000Z, known).
