---
schema: change-plan.v1
run_id: run_01M9YSZGW0M1C2FME08JYJK7EQ
step: plan
attempt: 1
skill: change-plan@1.2.0
inputs:
  - path: artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md
    sha256: 63e93bb1bb1150acf2c938506bfea9ac874112a148579a30fb79a8ce789b30a6
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
  - path: context/generated/api-inventory.json
    sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The Name cell renders the patient name `p.fullName` as a link to the patient page."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L73"]
  - id: C2
    text: "Every list item already carries `registeredAt`."
    cites: ["sample-system:web/src/api/types.ts#L85-L86", "artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L19-L20"]
  - id: C3
    text: "`registeredAt` is built from the server's `created_at` column."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
  - id: C4
    text: "The page reads the hospital zone from `useSettings`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L22"]
  - id: C5
    text: "The settings default zone is `Asia/Kolkata`."
    cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]
  - id: C6
    text: "`todayIn` returns today's date as YYYY-MM-DD in a given zone from the browser clock."
    cites: ["sample-system:web/src/lib/format.ts#L31-L34", "context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:todayIn"]
  - id: C7
    text: "The shared `.badge` base rule exists in styles.css."
    cites: ["sample-system:web/src/styles.css#L75"]
  - id: C8
    text: "Status badge colours are defined by rules such as `.badge-inactive`."
    cites: ["sample-system:web/src/styles.css#L76-L81"]
  - id: C9
    text: "A screen-reader-only helper class `.sr-only` exists."
    cites: ["sample-system:web/src/styles.css#L36"]
  - id: C10
    text: "The `--focus` colour is #1a73e8."
    cites: ["sample-system:web/src/styles.css#L12", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-02"]
  - id: C11
    text: "The `--surface` colour is #ffffff."
    cites: ["sample-system:web/src/styles.css#L3"]
  - id: C12
    text: "At the pinned commit the dashboard patient tile reads `Total patients`, not the redesigned tile the ticket names."
    cites: ["sample-system:web/src/pages/DashboardPage.tsx#L40-L42", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: C13
    text: "`lastDays` defines the hospital-local window ending today, the dashboard period rule."
    cites: ["sample-system:api/src/lib/periods.ts#L15-L18"]
  - id: C14
    text: "The list API orders patients by `created_at DESC`."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L119-L120"]
  - id: C15
    text: "The page passes q, status and page to `api.patients`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L24-L25"]
  - id: C16
    text: "The table header lists seven columns ending with `Next appointment`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L60-L66"]
  - id: C17
    text: "The count line is built from `list.data.total`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54-L56"]
  - id: C18
    text: "Paging uses the `Pagination` component with page, page_size and total."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L90"]
  - id: C19
    text: "The patient list tests live in `web/src/__tests__/PatientsPage.test.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
  - id: C20
    text: "The patient list page is `web/src/pages/PatientsPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
  - id: C21
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C22
    text: "The web app talks to the API only through `web/src/api/client.ts`."
    cites: ["context/architecture.md#components"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: New tag after the name
    type: functional
    status: known
    statement: "A patient registered in the window shows a small \"New\" tag right after their name in the `Name column`."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L23-L24"]
  - id: REQ-2
    title: Name stays a link, tag outside it
    type: functional
    status: known
    statement: "The name stays a `link to the patient page`; the tag is not part of the link."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L73"]
  - id: REQ-3
    title: Window in hospital-local days
    type: functional
    status: known
    statement: "The window is: the registration date in the `hospital time zone` is today or one of the 6 days before; near midnight the hospital's day counts, not the browser's or UTC day."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L26-L29", "context/intent-baseline.md#constraints", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: REQ-4
    title: No tag before the window
    type: functional
    status: known
    statement: "Patients registered before the window show `no tag`."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L30"]
  - id: REQ-5
    title: Status does not matter
    type: functional
    status: known
    statement: "`Active and Inactive` patients are treated the same."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L30"]
  - id: REQ-6
    title: Badge style, distinct colour
    type: functional
    status: known
    statement: "The tag uses the existing `badge` style plus a `badge-new` class: background --focus #1a73e8, text --surface #ffffff, unlike every status badge."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L32", "sample-system:web/src/styles.css#L75-L81", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-02"]
  - id: REQ-7
    title: Accessible text
    type: functional
    status: known
    statement: "The tag's accessible text is `New patient`, so a screen reader does not just read \"New\"."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L32-L33"]
  - id: REQ-8
    title: Every page and filter
    type: functional
    status: known
    statement: "The tag shows on `every page` of the list and with any search or status filter."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L34-L35"]
  - id: REQ-9
    title: Files changed
    type: constraint
    status: known
    statement: "Only `web/src/pages/PatientsPage.tsx` and web/src/styles.css change, plus the patient list test."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L36-L37"]
  - id: REQ-10
    title: No API or database change
    type: constraint
    status: known
    statement: "`No API or database change` is made."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37"]
  - id: REQ-11
    title: Columns unchanged
    type: constraint
    status: known
    statement: "The `columns` stay Code, Name, Age, Gender, Phone, Status, Next appointment."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L60-L66"]
  - id: REQ-12
    title: Sort order unchanged
    type: constraint
    status: known
    statement: "The `sort order` stays the API's newest first; the page does not reorder rows."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37", "sample-system:api/src/repositories/patientRepo.ts#L119-L120"]
  - id: REQ-13
    title: Search unchanged
    type: constraint
    status: known
    statement: "The `search` input keeps sending q and resetting the page."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L26-L31", "sample-system:web/src/pages/PatientsPage.tsx#L41"]
  - id: REQ-14
    title: Status filter unchanged
    type: constraint
    status: known
    statement: "The status `filters` keep sending status and resetting the page."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L43-L47"]
  - id: REQ-15
    title: Count unchanged
    type: constraint
    status: known
    statement: "The `count` line still reads the total of the response."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L54-L56"]
  - id: REQ-16
    title: Paging unchanged
    type: constraint
    status: known
    statement: "`paging` keeps using page, page_size and total of the response."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L38", "sample-system:web/src/pages/PatientsPage.tsx#L90"]
  - id: REQ-17
    title: Existing tests pass unchanged
    type: constraint
    status: known
    statement: "The `existing patient list tests pass unchanged`."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L38"]
  - id: REQ-18
    title: Registration date after today shows the tag
    type: functional
    status: known
    statement: "A patient whose hospital-local registration date is after the browser's hospital-local today (server clock ahead) also shows the tag; `registeredAt` comes from the server clock."
    cites: ["runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-03", "sample-system:api/src/repositories/patientRepo.ts#L96"]
unknowns: []
questions: []
glossary:
  - term: Front-desk staff
    found: true
  - term: Inactive
    found: true
  - term: Period
    found: true
  - term: Tile
    found: true
  - term: New tag
    found: false
    definition: "A badge on the patient list after the name of a patient whose registration date, in the hospital time zone, is today or one of the 6 days before."
  - term: Registration date
    found: false
    definition: "The hospital-local date of a patient's registeredAt (the patient row's created_at)."
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-3]
    text: "Given the hospital zone is Asia/Kolkata and the browser clock is 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 16 Dec 2026), and a patient has registeredAt 2026-12-10T06:30:00.000Z (12:00 local on 10 Dec, the 6th day before today), when the patient list renders, then that patient's Name cell shows the name link followed by a New tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L26-L29", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: AC-2
    reqs: [REQ-4, REQ-3]
    text: "Given the same clock (12:00 local on 16 Dec) and a patient with registeredAt 2026-12-09T06:30:00.000Z (12:00 local on 9 Dec, the 7th day before today), when the list renders, then that row shows no tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L28-L30", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: AC-3
    reqs: [REQ-3]
    text: "Given the same clock and a patient with registeredAt 2026-12-09T18:45:00.000Z (UTC date 9 Dec; +05:30 gives 00:15 local on 10 Dec, just after local midnight), when the list renders in a browser set to UTC, then the row shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L27-L28", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: AC-4
    reqs: [REQ-3, REQ-4]
    text: "Given the browser clock is 2026-12-16T19:00:00Z (UTC date 16 Dec; +05:30 gives 00:30 local on 17 Dec, so hospital today is 17 Dec and the window starts on 11 Dec) and a patient has registeredAt 2026-12-10T06:30:00.000Z (12:00 local on 10 Dec), when the list renders, then the row shows no tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L26-L28", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: AC-5
    reqs: [REQ-1, REQ-3]
    text: "Given the clock is 12:00 local on 16 Dec and a patient has registeredAt 2026-12-16T03:00:00.000Z (08:30 local on 16 Dec, today), when the list renders, then the row shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L26-L27", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01"]
  - id: AC-6
    reqs: [REQ-5]
    text: "Given the clock is 12:00 local on 16 Dec and an INACTIVE patient has registeredAt 2026-12-12T06:30:00.000Z (12:00 local on 12 Dec), when the list renders, then the Name cell shows the New tag and the Status cell still shows the Inactive status badge."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L30", "sample-system:web/src/pages/PatientsPage.tsx#L77"]
  - id: AC-7
    reqs: [REQ-2]
    text: "Given a tagged patient with id 5 and fullName Test Patient 005, when the list renders, then the Name cell holds exactly one link, its href is /patients/5, its text is exactly Test Patient 005, and the tag is after the link, not inside it."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L73"]
  - id: AC-8
    reqs: [REQ-6]
    text: "Given a tagged row, when it renders, then the tag element has the classes badge and badge-new and no status class, and the .badge-new rule sets background #1a73e8 and text #ffffff, a pair no .badge-* rule in styles.css uses."
    cites: ["sample-system:web/src/styles.css#L75-L81", "sample-system:web/src/styles.css#L3-L12", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-02"]
  - id: AC-9
    reqs: [REQ-7]
    text: "Given one tagged and one untagged row, when the list renders, then the tagged row's tag is announced to assistive technology as exactly \"New patient\" (the visible word is not announced on its own), and the untagged row has no \"New patient\" text."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L32-L33"]
  - id: AC-10
    reqs: [REQ-8]
    text: "Given the URL has page=2 and the response for page 2 holds a patient registered 12:00 local on 11 Dec (clock 12:00 local on 16 Dec), when the list renders, then that row shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L34-L35"]
  - id: AC-11
    reqs: [REQ-8]
    text: "Given the URL has q=Test and status=ACTIVE and the response holds a matching patient registered 12:00 local on 15 Dec (clock 12:00 local on 16 Dec), when the list renders, then that row shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L34-L35"]
  - id: AC-12
    reqs: [REQ-9]
    text: "Given the change is complete, when its diff is listed, then the only changed files are web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L36-L37"]
  - id: AC-13
    reqs: [REQ-10]
    text: "Given the change is complete, when its diff is inspected, then no file under api/, db/ or web/src/api/ changes and the page still calls api.patients with only q, status and page."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L24-L25"]
  - id: AC-14
    reqs: [REQ-11]
    text: "Given a page with one tagged and one untagged patient, when it renders, then the header row has exactly seven headers in this order: Code, Name, Age, Gender, Phone, Status, Next appointment."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L60-L66"]
  - id: AC-15
    reqs: [REQ-12]
    text: "Given the response lists an untagged patient before a tagged one, when the list renders, then the rows appear in the response's order and the tagged patient is not moved up."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L119-L120", "sample-system:web/src/pages/PatientsPage.tsx#L70"]
  - id: AC-16
    reqs: [REQ-13]
    text: "Given a page with one tagged and one untagged patient, when the user types Test into the \"Search by name, code or phone\" input, then the page requests /api/patients with q=Test and no page parameter."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L26-L31", "sample-system:web/src/pages/PatientsPage.tsx#L41"]
  - id: AC-17
    reqs: [REQ-14]
    text: "Given a page with one tagged and one untagged patient, when the user selects Inactive in the Status select, then the page requests /api/patients with status=INACTIVE and no page parameter."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L43-L47", "sample-system:web/src/pages/PatientsPage.tsx#L26-L31"]
  - id: AC-18
    reqs: [REQ-15]
    text: "Given the response has total 12 and two items, one of them tagged, when the list renders, then the count line reads 12 patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54-L56"]
  - id: AC-19
    reqs: [REQ-16]
    text: "Given the response is page 1 with page_size 20 and total 25 and holds a tagged patient, when the user moves to the next page, then the page requests page=2 and keeps q and status."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L90", "sample-system:web/src/pages/PatientsPage.tsx#L26-L31", "context/conventions.md#lists"]
  - id: AC-20
    reqs: [REQ-17]
    text: "Given the existing HMS-2 and LIVE-1 tests in web/src/__tests__/PatientsPage.test.tsx, when the web tests run after the change, then each passes with its body unchanged."
    cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L38", "context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
  - id: AC-21
    reqs: [REQ-18]
    text: "Given the browser clock is 2026-12-16T18:25:00Z (+05:30 gives 23:55 local on 16 Dec, so hospital today is 16 Dec) and a patient has registeredAt 2026-12-16T18:35:00.000Z (+05:30 gives 00:05 local on 17 Dec, the day after today), when the list renders, then the row shows the New tag."
    cites: ["runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-03", "sample-system:api/src/repositories/patientRepo.ts#L96"]
components:
  - id: CO-1
    name: PatientsPage Name cell with New tag (local isNewPatient helper)
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-7, REQ-8, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-18, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-14, AC-15, AC-16, AC-17, AC-18, AC-19, AC-21]
    trade_off: "Helper stays in PatientsPage.tsx (ticket's file limit) instead of lib/format.ts; uses todayIn and the settings zone with the existing Asia/Kolkata fallback; today comes from the browser clock since the API must not change."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "sample-system:web/src/lib/format.ts#L31-L34", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-01", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-03"]
  - id: CO-2
    name: badge-new rule in styles.css
    module: module:sample-system:web
    change: changed
    serves: [REQ-6, REQ-9, AC-8, AC-12]
    trade_off: "Reuses --focus and --surface variables so no new colour value is introduced; contrast is about 4.5:1."
    cites: ["sample-system:web/src/styles.css#L75", "runs/run_01M9YSZGW0M1C2FME08JYJK7EQ/ide-answers.md#a-02"]
  - id: CO-3
    name: Patient list tests (new cases added, existing untouched)
    module: module:sample-system:web
    change: changed
    serves: [REQ-9, REQ-17, AC-12, AC-20]
    trade_off: "New tests fix the clock with fake timers so the window cases are deterministic."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
  - id: CO-4
    name: Patient list API
    module: module:sample-system:api
    change: existing
    serves: [REQ-10, REQ-12, AC-13, AC-15]
    trade_off: "Unchanged; registeredAt already returned."
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/patients
    change: existing
    component: CO-4
    serves: [REQ-10, AC-13]
    trade_off: "No contract change; the page reads the existing field."
    fields:
      - {name: registeredAt, type: string, nullable: false, format: "UTC ISO-8601 instant (toISOString)", example: "2026-12-10T06:30:00.000Z", status: known}
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:api/src/repositories/patientRepo.ts#L96"]
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Ticket AC2 rule (proposed default)"
    decides: [REQ-3, AC-1, AC-2, AC-3, AC-4, AC-5, CO-1, C12]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Filled blue (proposed default)"
    decides: [REQ-6, AC-8, CO-2, C10]
  - id: A-03
    kind: question
    about: Q-03
    answer: "Show the tag (proposed default)"
    decides: [REQ-18, AC-21, CO-1]
    mismatch:
      text: "Ticket says the window is today or one of the 6 days before; the user decided a registration date after hospital-local today also shows the tag."
      cites: ["artifacts/HMS-50/run_01M9YSZGW0M1C2FME08JYJK7EQ/ticket.md#L26-L27"]
---
# Change plan: HMS-50

## Summary
HMS-50 asks for a "New" tag after the name of each patient registered in the last 7 hospital-local days on the patient list, with accessible text "New patient" and a badge colour distinct from the status badges. Only the patient list page, styles.css and its test change; the API already sends `registeredAt`. Main risks: computing the date in UTC or the browser zone instead of Asia/Kolkata, and breaking existing columns, paging or tests. The Dashboard tile the ticket refers to does not exist at the pinned commit, so the window follows the ticket's own rule (A-01).

## Requirements
- REQ-1 New tag after the name — known — a patient in the window shows a "New" tag right after the name in the Name column.
- REQ-2 Name stays a link, tag outside it — known.
- REQ-3 Window in hospital-local days — known — today or one of the 6 days before, hospital day counts.
- REQ-4 No tag before the window — known.
- REQ-5 Status does not matter — known — Active and Inactive the same.
- REQ-6 Badge style, distinct colour — known — `badge badge-new`, background #1a73e8, text #ffffff.
- REQ-7 Accessible text — known — "New patient".
- REQ-8 Every page and filter — known.
- REQ-9 Files changed — known — PatientsPage.tsx, styles.css, patient list test only.
- REQ-10 No API or database change — known.
- REQ-11 Columns unchanged — known.
- REQ-12 Sort order unchanged — known.
- REQ-13 Search unchanged — known.
- REQ-14 Status filter unchanged — known.
- REQ-15 Count unchanged — known.
- REQ-16 Paging unchanged — known.
- REQ-17 Existing tests pass unchanged — known.
- REQ-18 Registration date after today shows the tag — known (A-03).

## Known
- REQ-1 to REQ-17: stated in the ticket (lines 23-38); REQ-3 confirmed by A-01, REQ-6 colour by A-02.
- REQ-18: decided by A-03.

## Assumed
None

## Unknown
None. (Self-check hint about appointment statuses SCHEDULED, COMPLETED, CANCELLED, NO_SHOW not named in AC-14: not a gap, as the patient list only shows patient record statuses and the Next appointment column is unchanged.)

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by the engineer): which window, given the redesigned Dashboard tile is absent → "Ticket AC2 rule (proposed default)". Decides REQ-3, AC-1, AC-2, AC-3, AC-4, AC-5, CO-1, C12.
- A-02 (Q-02, answered by the engineer): tag colour → "Filled blue (proposed default)". Decides REQ-6, AC-8, CO-2, C10.
- A-03 (Q-03, answered by the engineer): registration date after today (clock skew) → "Show the tag (proposed default)". Decides REQ-18, AC-21, CO-1. Mismatch: ticket says the window is today or one of the 6 days before; the user decided a registration date after hospital-local today also shows the tag.

Glossary follow-ups:
- New tag: a badge on the patient list after the name of a patient whose registration date, in the hospital time zone, is today or one of the 6 days before.
- Registration date: the hospital-local date of a patient's registeredAt (the patient row's created_at).

## Out of scope
- Adding the "+N registered in the last 7 days" line to the Dashboard tile (UX-1): left out by A-01.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): registered 12:00 local on 10 Dec, clock 12:00 local on 16 Dec → New tag after the name link.
- AC-2 (REQ-4, REQ-3): registered 12:00 local on 9 Dec → no tag.
- AC-3 (REQ-3): registeredAt 2026-12-09T18:45Z = 00:15 local on 10 Dec, browser in UTC → tag.
- AC-4 (REQ-3, REQ-4): clock 2026-12-16T19:00Z = 00:30 local on 17 Dec; registered 10 Dec → no tag.
- AC-5 (REQ-1, REQ-3): registered 08:30 local today → tag.
- AC-6 (REQ-5): Inactive patient registered 12 Dec → tag, Inactive status badge kept.
- AC-7 (REQ-2): one link to /patients/5 with name only; tag outside the link.
- AC-8 (REQ-6): classes badge and badge-new, no status class; .badge-new background #1a73e8, text #ffffff.
- AC-9 (REQ-7): tag announced as exactly "New patient"; untagged row has none.
- AC-10 (REQ-8): page 2 patient registered 11 Dec → tag.
- AC-11 (REQ-8): q=Test, status=ACTIVE, patient registered 15 Dec → tag.
- AC-12 (REQ-9): only the three named files change.
- AC-13 (REQ-10): nothing under api/, db/, web/src/api/ changes; api.patients called with q, status, page only.
- AC-14 (REQ-11): seven headers Code, Name, Age, Gender, Phone, Status, Next appointment.
- AC-15 (REQ-12): rows keep the response order; tagged patients not moved up.
- AC-16 (REQ-13): typing Test requests q=Test with no page parameter.
- AC-17 (REQ-14): selecting Inactive requests status=INACTIVE with no page parameter.
- AC-18 (REQ-15): total 12 → "12 patients".
- AC-19 (REQ-16): next page requests page=2 keeping q and status.
- AC-20 (REQ-17): existing HMS-2 and LIVE-1 tests pass unchanged.
- AC-21 (REQ-18): registered 00:05 local on 17 Dec while browser today is 16 Dec → tag.

## Overview
PatientsPage.tsx gains a small helper that turns `registeredAt` into its hospital-local date (zone from `useSettings`, falling back to Asia/Kolkata as `startsAt` does) and compares it with `todayIn(zone)` minus 6 days; a date on or after the window start (including after today, A-03) gets the tag. The Name cell renders the existing link, then a `badge badge-new` span holding an aria-hidden "New" and an `.sr-only` "New patient". styles.css gets one `.badge-new` rule. Trade-offs: the helper stays in the page because of the ticket's file limit; "today" comes from the browser clock because the API must not change. Regression partitions: each unchanged aspect (columns, order, search, filter, count, paging) is checked on a page mixing a tagged and an untagged row, which covers both row partitions in one Given.

## Components
- CO-1 PatientsPage Name cell with New tag — changed — serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-7, REQ-8, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-18, AC-1 to AC-7, AC-9, AC-10, AC-11, AC-14 to AC-19, AC-21.
- CO-2 badge-new rule in styles.css — changed — serves REQ-6, REQ-9, AC-8, AC-12.
- CO-3 Patient list tests — changed — serves REQ-9, REQ-17, AC-12, AC-20.
- CO-4 Patient list API — existing — serves REQ-10, REQ-12, AC-13, AC-15.

Endpoints:
- EP-1 GET /api/patients — existing — field registeredAt: string, not nullable, UTC ISO-8601 instant, example 2026-12-10T06:30:00.000Z (known).
