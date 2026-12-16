---
schema: change-plan.v1
run_id: run_01M9YY45ZRBKF906JDN1259ZT8
step: plan
attempt: 2
skill: change-plan@1.1.0
inputs:
  - path: artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md
    sha256: 6dc0e73515c9ff07001405bf842632d6f21ec06571e8d86d2e684949b667041b
  - path: context/intent-baseline.md
    sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215
  - path: context/glossary.md
    sha256: d37506fa79f3bbd7b3c58bc8fb65d64e13316e9b8b94b42a899f679176c8eb09
  - path: context/architecture.md
    sha256: 0a50deb741698618b8d5d1bb9fbc39231f8dac069e5d7cd4e5f145d16d325e4d
  - path: context/conventions.md
    sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8
  - path: context/generated/module-map.json
    sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d
  - path: context/generated/api-inventory.json
    sha256: 0a3635e6f8ac48b970653af93229d711a2d0a5f0988348880c231d64c9224960
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
claims:
  - id: C1
    text: "Every patient list item already carries `registeredAt` as a string."
    cites: ["sample-system:web/src/api/types.ts#L88"]
  - id: C2
    text: "registeredAt is the patient row's created_at sent as a UTC ISO instant via `toISOString`."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
  - id: C3
    text: "The Dashboard tile window starts at the hospital-local day `addDays(today, -6)` and ends at the end of today."
    cites: ["sample-system:api/src/services/dashboardService.ts#L111"]
  - id: C4
    text: "The tile count `new_patients` counts only Active patients by created_at in that window."
    cites: ["sample-system:api/src/services/dashboardService.ts#L121"]
  - id: C5
    text: "The patient list API orders rows newest first (`created_at DESC`)."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L120"]
  - id: C6
    text: "The Name cell holds only a `cell-link` Link to the patient page with the full name."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L84"]
  - id: C7
    text: "`todayIn` returns the YYYY-MM-DD date of an instant in a given time zone."
    cites: ["sample-system:web/src/lib/format.ts#L32"]
  - id: C8
    text: "`addDaysTo` returns the YYYY-MM-DD day n days after a day."
    cites: ["sample-system:web/src/lib/format.ts#L94"]
  - id: C9
    text: "The page already falls back to `Asia/Kolkata` when the settings zone is missing or invalid."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L16"]
  - id: C10
    text: "The shared pill style is the `.badge` rule of the redesign."
    cites: ["sample-system:web/src/styles.css#L517"]
  - id: C11
    text: "A visually hidden `.sr-only` class already exists for screen-reader text."
    cites: ["sample-system:web/src/styles.css#L98"]
  - id: C12
    text: "Status badges use the class `badge-${status.toLowerCase()}`."
    cites: ["sample-system:web/src/components/StatusBadge.tsx#L6"]
  - id: C13
    text: "The teal accent tint is `#E7F1F2` with text #0B4F56 and dot #0B6B74."
    cites: ["sample-system:web/src/styles.css#L216"]
  - id: C14
    text: "Status badge colours in use: Active `#E1F3E7`, Scheduled #E6EEFF, No-show #FDEDD6, Cancelled and Inactive #F1F2F4."
    cites: ["sample-system:web/src/styles.css#L518"]
  - id: C15
    text: "The last header of the patient table is `Next appointment`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L77"]
  - id: C16
    text: "The count line shows the list `total` as N patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L44"]
  - id: C17
    text: "Rows are rendered in response order by `list.data.items.map`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L81"]
  - id: C18
    text: "The search box is labelled `Search by name, code or phone`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L53"]
  - id: C19
    text: "The status filter is a Select with `STATUS_FILTER` options."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L58"]
  - id: C20
    text: "`Pagination` gets page, page_size and total from the list response."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L103"]
  - id: C21
    text: "Pagination prints first–last of total, each with `toLocaleString`."
    cites: ["sample-system:web/src/components/Pagination.tsx#L15"]
  - id: C22
    text: "The existing list tests use a `registeredAt` of 1 Oct 2026 for every row."
    cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
  - id: C23
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C24
    text: "A period such as `Last 7 days` is a run of whole hospital-local days ending today."
    cites: ["context/glossary.md#period"]
  - id: C25
    text: "Lists answer `20 per page`."
    cites: ["context/conventions.md#lists"]
  - id: C26
    text: "The page component `PatientsPage` is declared in web/src/pages/PatientsPage.tsx."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
  - id: C27
    text: "The patient list test file is `web/src/__tests__/PatientsPage.test.tsx`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]
  - id: C28
    text: "The patient list route is declared in `api/src/routes/patients.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
  - id: C29
    text: "The web workspace is the module rooted at `web/package.json`."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
  - id: C30
    text: "The settings default zone is `Asia/Kolkata`."
    cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: New tag after the name
    type: functional
    status: known
    statement: "On the patient list, a patient registered in the last 7 days shows a small `New` tag right after their name in the Name column."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L23-L24"]
  - id: REQ-2
    title: Name stays the link, tag outside it
    type: functional
    status: known
    statement: "The name stays a link to the patient page; the tag is `not part of the link`."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L84"]
  - id: REQ-3
    title: Same window as the Dashboard tile
    type: functional
    status: known
    statement: "A patient is new when the hospital-local date of `registeredAt` is today or one of the 6 days before, the same window as the Dashboard tile."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L26-L27", "sample-system:api/src/services/dashboardService.ts#L111", "context/glossary.md#period"]
  - id: REQ-4
    title: Hospital day near midnight
    type: constraint
    status: known
    statement: "Near midnight the hospital's day (`Asia/Kolkata`) counts, not the browser's or the UTC day, both for today and for the registration date."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L27-L28", "context/intent-baseline.md#constraints"]
  - id: REQ-5
    title: No tag before the window
    type: functional
    status: known
    statement: "Patients registered before that window show no tag."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L30"]
  - id: REQ-6
    title: Active and Inactive alike
    type: functional
    status: known
    statement: "Active and Inactive patients are treated the same: an Inactive patient registered in the window shows the tag too, although the tile counts only Active ones."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L30-L31", "runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-01"]
  - id: REQ-7
    title: Badge style in its own colour
    type: functional
    status: known
    statement: "The tag uses the existing `badge` style with the teal accent tint (background #E7F1F2, text #0B4F56, dot #0B6B74), a colour none of the effective status badges shows on screen."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L32", "runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-02", "sample-system:web/src/styles.css#L216", "sample-system:web/src/styles.css#L518-L523"]
  - id: REQ-8
    title: Accessible text
    type: non-functional
    status: known
    statement: "The tag has the accessible text `New patient` so a screen reader does not just read New."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L33"]
  - id: REQ-9
    title: Every page, any search or filter
    type: functional
    status: known
    statement: "The tag shows on every page of the list and with any search or status filter, since it depends only on each patient's `registration date`."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L34-L35"]
  - id: REQ-10
    title: Only the page, the styles and the list test change
    type: constraint
    status: known
    statement: "Only `web/src/pages/PatientsPage.tsx` and web/src/styles.css change, plus the patient list test."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L36-L37"]
  - id: REQ-11
    title: No API or database change
    type: constraint
    status: known
    statement: "`No API or database change` is made; the list response already sends registeredAt."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L37", "sample-system:web/src/api/types.ts#L88"]
  - id: REQ-12
    title: List behaviour unchanged
    type: constraint
    status: known
    statement: "The columns, sort order, search, filters, count and paging of the patient list are unchanged."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L37-L38", "sample-system:web/src/pages/PatientsPage.tsx#L71-L77", "sample-system:web/src/pages/PatientsPage.tsx#L81", "sample-system:web/src/pages/PatientsPage.tsx#L44", "sample-system:web/src/pages/PatientsPage.tsx#L53", "sample-system:web/src/pages/PatientsPage.tsx#L58", "sample-system:web/src/pages/PatientsPage.tsx#L103", "sample-system:web/src/components/Pagination.tsx#L15", "sample-system:api/src/repositories/patientRepo.ts#L120"]
  - id: REQ-13
    title: Existing list tests pass unchanged
    type: constraint
    status: known
    statement: "The `existing patient list tests pass unchanged`."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L38", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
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
    definition: "The small pill after a patient's name on the patient list that marks a patient whose hospital-local registration date is today or one of the 6 days before (the Dashboard's Last 7 days period), for Active and Inactive patients alike."
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-3]
    text: "Given the hospital zone Asia/Kolkata and now 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 16 Dec 2026, today = 16 Dec) and a patient whose registeredAt is 2026-12-10T06:30:00Z (12:00 local on 10 Dec, the 6th day before today), when the patient list renders, then the Name cell shows the patient's name followed by a New tag."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L28-L29"]
  - id: AC-2
    reqs: [REQ-3, REQ-5]
    text: "Given now 2026-12-16T06:30:00Z (12:00 local on 16 Dec) and a patient whose registeredAt is 2026-12-09T06:30:00Z (12:00 local on 9 Dec, the 7th day before today, one past the window), when the list renders, then that patient's Name cell shows only the name link and no New tag."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L28-L30"]
  - id: AC-3
    reqs: [REQ-4]
    text: "Given now 2026-12-16T06:30:00Z (16 Dec local) and a patient whose registeredAt is 2026-12-09T18:45:00Z, whose UTC date is 9 Dec but whose Asia/Kolkata time is 00:15 on 10 Dec (after local midnight, in the 00:00 to 05:29 band), when the list renders in a browser whose own zone is UTC, then the patient shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L27-L29", "context/intent-baseline.md#constraints"]
  - id: AC-4
    reqs: [REQ-4]
    text: "Given now 2026-12-15T19:00:00Z, whose UTC date is 15 Dec but whose Asia/Kolkata time is 00:30 on 16 Dec (after local midnight, so today = 16 Dec), and a patient whose registeredAt is 2026-12-09T12:00:00Z (17:30 local on 9 Dec), when the list renders in a browser whose own zone is UTC, then the patient shows no New tag (a UTC today of 15 Dec would wrongly include 9 Dec)."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L27-L29", "context/intent-baseline.md#constraints"]
  - id: AC-5
    reqs: [REQ-1, REQ-3]
    text: "Given now 2026-12-16T06:30:00Z (12:00 local on 16 Dec) and a patient whose registeredAt is 2026-12-16T03:00:00Z (08:30 local on 16 Dec, today), when the list renders, then the patient shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L26-L27"]
  - id: AC-6
    reqs: [REQ-2]
    text: "Given a tagged patient with id 1 and full name Test Patient 001, when the list renders, then the Name cell's only link points to /patients/1, its text is exactly Test Patient 001, and the New tag is a sibling after the link, not inside it."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L84"]
  - id: AC-7
    reqs: [REQ-6]
    text: "Given now 2026-12-16T06:30:00Z and an Inactive patient whose registeredAt is 2026-12-10T06:30:00Z (10 Dec local), when the list renders, then the Name cell shows the New tag and the Status cell still shows the Inactive status badge."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L30-L31", "runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-01", "sample-system:web/src/pages/PatientsPage.tsx#L88"]
  - id: AC-8
    reqs: [REQ-7]
    text: "Given a tagged patient, when the list renders, then the tag has the classes badge and badge-new and no status class, and .badge-new uses #E7F1F2, #0B4F56 and dot #0B6B74, none of which the effective status rules at styles.css lines 518 to 523 use."
    cites: ["runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-02", "sample-system:web/src/styles.css#L216", "sample-system:web/src/styles.css#L518-L523", "sample-system:web/src/components/StatusBadge.tsx#L6"]
  - id: AC-9
    reqs: [REQ-8]
    text: "Given a tagged patient, when the row is read by assistive technology, then the tag's accessible text is New patient (findable by that exact text), and the visible New text is hidden from assistive technology so it is not read on its own."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L32-L33", "sample-system:web/src/styles.css#L98"]
  - id: AC-10
    reqs: [REQ-9]
    text: "Given the URL ?q=Test&status=INACTIVE&page=2 and a response for page 2 holding an Inactive patient whose registeredAt is 10 Dec local while now is 16 Dec local, when the list renders, then that patient shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L34-L35", "runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-01"]
  - id: AC-11
    reqs: [REQ-10]
    text: "Given the implementation diff, when its changed files are listed, then they are only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L36-L37"]
  - id: AC-12
    reqs: [REQ-11]
    text: "Given the implementation diff, when it is checked for API and database paths, then no file under api/ or db/ changes and the GET /api/patients response keeps registeredAt as a UTC ISO instant."
    cites: ["artifacts/HMS-50/run_01M9YY45ZRBKF906JDN1259ZT8/ticket.md#L37", "sample-system:api/src/repositories/patientRepo.ts#L96"]
  - id: AC-13
    reqs: [REQ-12]
    text: "Given a page holding one tagged and one untagged patient, when the list renders, then the header row is Code, Name, Age, Gender, Phone, Status, Next appointment in that order, with no extra column."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L71-L77"]
  - id: AC-14
    reqs: [REQ-12]
    text: "Given a response whose items are P-000002 (registered 9 Dec local, untagged) followed by P-000001 (registered 10 Dec local, tagged), when the list renders, then the top row is P-000002 and the row below it is P-000001, in response order, so tagged rows are not moved up."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L81", "sample-system:api/src/repositories/patientRepo.ts#L120"]
  - id: AC-15
    reqs: [REQ-12]
    text: "Given the list shows a tagged patient, when the user types Test Patient 001 in the box labelled Search by name, code or phone, then the list is requested again with q=Test Patient 001 and the page parameter is dropped."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L53-L54", "sample-system:web/src/pages/PatientsPage.tsx#L32"]
  - id: AC-16
    reqs: [REQ-12]
    text: "Given the list shows a tagged patient, when the user picks Inactive in the Status filter, then the list is requested again with status=INACTIVE and the page parameter is dropped."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L58", "sample-system:web/src/pages/PatientsPage.tsx#L32"]
  - id: AC-17
    reqs: [REQ-12]
    text: "Given a response with total 12 and two rows of which one is tagged, when the list renders, then the count line reads 12 patients, taken from total and not from the rows or the tags."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L44"]
  - id: AC-18
    reqs: [REQ-12]
    text: "Given a response with page 1, page_size 20 and total 25 holding a tagged patient, when the list renders, then the pagination reads 1–20 of 25 and choosing Next requests page=2."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L103", "sample-system:web/src/components/Pagination.tsx#L15", "sample-system:web/src/components/Pagination.tsx#L19-L20", "context/conventions.md#lists"]
  - id: AC-19
    reqs: [REQ-13]
    text: "Given the existing cases in web/src/__tests__/PatientsPage.test.tsx (HMS-2 next appointment and LIVE-1 match count), when the suite runs after the change, then each existing case passes with its code unchanged."
    cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7", "context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]
components:
  - id: CO-1
    name: PatientsPage Name cell with New tag
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-12, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-13, AC-14, AC-15, AC-16, AC-17, AC-18]
    trade_off: "Computing the window in the browser from the hospital zone avoids any API change but trusts the browser clock; the API keeps no per-row flag."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "sample-system:web/src/pages/PatientsPage.tsx#L84", "sample-system:web/src/lib/format.ts#L32", "sample-system:web/src/lib/format.ts#L94", "runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-01"]
  - id: CO-2
    name: badge-new style rule
    module: module:sample-system:web
    change: changed
    serves: [REQ-7, REQ-8, REQ-10, AC-8, AC-9, AC-11]
    trade_off: "Reusing the accent tint keeps the palette small; it sits close to the Active green, so the dot colour and text colour carry the difference."
    cites: ["sample-system:web/src/styles.css#L517", "sample-system:web/src/styles.css#L216", "runs/run_01M9YY45ZRBKF906JDN1259ZT8/ide-answers.md#a-02"]
  - id: CO-3
    name: Patient list tests for the New tag
    module: module:sample-system:web
    change: changed
    serves: [REQ-10, REQ-13, AC-11, AC-19]
    trade_off: "New cases freeze the clock and add their own rows, so the existing cases and their 1 Oct registeredAt stay untouched."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
  - id: CO-4
    name: Patients API list (unchanged)
    module: module:sample-system:api
    change: existing
    serves: [REQ-11, AC-12]
    trade_off: "Left as is: registeredAt is already sent, so the ticket's no-API-change constraint holds."
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:api/src/repositories/patientRepo.ts#L96"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/patients
    change: existing
    component: CO-4
    serves: [REQ-11, AC-12]
    trade_off: "No change; the web reads the existing registeredAt field."
    fields:
      - name: registeredAt
        type: string
        nullable: false
        format: "UTC ISO-8601 instant from Date.toISOString (YYYY-MM-DDTHH:mm:ss.sssZ)"
        example: "2026-12-09T18:45:00.000Z"
        status: known
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:web/src/api/types.ts#L88", "sample-system:api/src/repositories/patientRepo.ts#L96"]
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Active and Inactive (proposed default)"
    decides: [REQ-6, AC-7, AC-10, CO-1]
    mismatch:
      text: "The Dashboard tile counts only Active patients registered in the window; the user decided the list tags Active and Inactive patients alike, as the ticket says, so the list can show more tags than the tile's number."
      cites: ["sample-system:api/src/services/dashboardService.ts#L121"]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Teal accent tint (proposed default)"
    decides: [REQ-7, AC-8, CO-2]
resolves:
  - id: F-1
    how: "AC-8 and REQ-7 now compare the badge-new colours only with the effective status badge rules at styles.css lines 518 to 523."
---
# Change plan: HMS-50

## Summary
HMS-50 asks for a small New tag after the name on the patient list for patients registered in the last 7 days, using the same hospital-local window as the Dashboard tile (today and the 6 days before, in Asia/Kolkata). The change is web-only: the list response already sends `registeredAt` (C1, C2), so only `web/src/pages/PatientsPage.tsx`, `web/src/styles.css` and the patient list test change. The main risks are the date boundary (counting the UTC or browser day instead of the hospital day, on either the now side or the registration side) and accidentally changing existing list behaviour (columns, order, search, filters, count, paging). The tile counts only Active patients (C4), while the tag covers Active and Inactive alike, as decided in A-01.

## Requirements
- REQ-1 New tag after the name (known): a patient registered in the last 7 days shows a small New tag right after their name in the Name column.
- REQ-2 Name stays the link, tag outside it (known): the name stays a link to the patient page; the tag is not part of the link.
- REQ-3 Same window as the Dashboard tile (known): new means the hospital-local date of registeredAt is today or one of the 6 days before.
- REQ-4 Hospital day near midnight (known): the Asia/Kolkata day counts, not the browser's or the UTC day, for both today and the registration date.
- REQ-5 No tag before the window (known): patients registered before the window show no tag.
- REQ-6 Active and Inactive alike (known): Inactive patients in the window are tagged too.
- REQ-7 Badge style in its own colour (known): the tag uses the existing badge style with the teal accent tint (#E7F1F2 / #0B4F56 / dot #0B6B74), a colour none of the effective status badges shows on screen.
- REQ-8 Accessible text (known): the tag's accessible text is New patient.
- REQ-9 Every page, any search or filter (known): the tag shows on every page and with any search or status filter.
- REQ-10 Only the page, the styles and the list test change (known).
- REQ-11 No API or database change (known).
- REQ-12 List behaviour unchanged (known): columns, sort order, search, filters, count and paging stay as they are.
- REQ-13 Existing list tests pass unchanged (known).

## Known
- REQ-1, REQ-2: ticket acceptance criterion 1; the Name cell today is a single `cell-link` Link (C6).
- REQ-3: ticket acceptance criterion 2; matches the tile window `addDays(today, -6)` to end of today (C3) and the glossary's Last 7 days period (C24).
- REQ-4: ticket acceptance criterion 2 and the baseline's Asia/Kolkata zone (C23).
- REQ-5: ticket acceptance criterion 3.
- REQ-6: ticket acceptance criterion 3, confirmed by A-01.
- REQ-7: ticket acceptance criterion 4; colour decided by A-02, values from the existing accent tint (C13), which no status badge uses (C14).
- REQ-8: ticket acceptance criterion 4.
- REQ-9: ticket acceptance criterion 5.
- REQ-10, REQ-11, REQ-12, REQ-13: ticket acceptance criterion 6; current behaviour read from the code (C15–C21, C5).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): Should Inactive patients get the tag, given that the tile counts only Active ones? Answer: "Active and Inactive (proposed default)". Decides REQ-6, AC-7, AC-10, CO-1. Mismatch: the Dashboard tile counts only Active patients registered in the window; the user decided the list tags Active and Inactive patients alike, as the ticket says, so the list can show more tags than the tile's number (dashboardService.ts line 121).
- A-02 (Q-02, answered by eng-3fd6): Which colour should badge-new use? Answer: "Teal accent tint (proposed default)". Decides REQ-7, AC-8, CO-2.

Glossary follow-ups:
- New tag (not in glossary): proposed definition "The small pill after a patient's name on the patient list that marks a patient whose hospital-local registration date is today or one of the 6 days before (the Dashboard's Last 7 days period), for Active and Inactive patients alike."

## Out of scope
- Changing the Dashboard tile to count Inactive patients too, or the list to match the tile's Active-only count: A-01 keeps the tile as is and tags both on the list.
- Any API, database or migration change: the ticket forbids it and registeredAt is already sent.
- Tagging new patients anywhere other than the patient list (global search, patient page, dashboard).
- A server-supplied "today" for the list: not available without an API change; the page uses the browser clock read in the hospital zone.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given the hospital zone Asia/Kolkata and now 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 16 Dec 2026, today = 16 Dec) and a patient whose registeredAt is 2026-12-10T06:30:00Z (12:00 local on 10 Dec, the 6th day before today), when the patient list renders, then the Name cell shows the patient's name followed by a New tag.
- AC-2 (REQ-3, REQ-5): Given now 2026-12-16T06:30:00Z (12:00 local on 16 Dec) and a patient whose registeredAt is 2026-12-09T06:30:00Z (12:00 local on 9 Dec, the 7th day before today, one past the window), when the list renders, then that patient's Name cell shows only the name link and no New tag.
- AC-3 (REQ-4): Given now 2026-12-16T06:30:00Z (16 Dec local) and a patient whose registeredAt is 2026-12-09T18:45:00Z, whose UTC date is 9 Dec but whose Asia/Kolkata time is 00:15 on 10 Dec (after local midnight, in the 00:00 to 05:29 band), when the list renders in a browser whose own zone is UTC, then the patient shows the New tag.
- AC-4 (REQ-4): Given now 2026-12-15T19:00:00Z, whose UTC date is 15 Dec but whose Asia/Kolkata time is 00:30 on 16 Dec (after local midnight, so today = 16 Dec), and a patient whose registeredAt is 2026-12-09T12:00:00Z (17:30 local on 9 Dec), when the list renders in a browser whose own zone is UTC, then the patient shows no New tag (a UTC today of 15 Dec would wrongly include 9 Dec).
- AC-5 (REQ-1, REQ-3): Given now 2026-12-16T06:30:00Z (12:00 local on 16 Dec) and a patient whose registeredAt is 2026-12-16T03:00:00Z (08:30 local on 16 Dec, today), when the list renders, then the patient shows the New tag.
- AC-6 (REQ-2): Given a tagged patient with id 1 and full name Test Patient 001, when the list renders, then the Name cell's only link points to /patients/1, its text is exactly Test Patient 001, and the New tag is a sibling after the link, not inside it.
- AC-7 (REQ-6): Given now 2026-12-16T06:30:00Z and an Inactive patient whose registeredAt is 2026-12-10T06:30:00Z (10 Dec local), when the list renders, then the Name cell shows the New tag and the Status cell still shows the Inactive status badge.
- AC-8 (REQ-7): Given a tagged patient, when the list renders, then the tag has the classes badge and badge-new and no status class, and .badge-new uses #E7F1F2, #0B4F56 and dot #0B6B74, none of which the effective status rules at styles.css lines 518 to 523 use.
- AC-9 (REQ-8): Given a tagged patient, when the row is read by assistive technology, then the tag's accessible text is New patient (findable by that exact text), and the visible New text is hidden from assistive technology so it is not read on its own.
- AC-10 (REQ-9): Given the URL ?q=Test&status=INACTIVE&page=2 and a response for page 2 holding an Inactive patient whose registeredAt is 10 Dec local while now is 16 Dec local, when the list renders, then that patient shows the New tag.
- AC-11 (REQ-10): Given the implementation diff, when its changed files are listed, then they are only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx.
- AC-12 (REQ-11): Given the implementation diff, when it is checked for API and database paths, then no file under api/ or db/ changes and the GET /api/patients response keeps registeredAt as a UTC ISO instant.
- AC-13 (REQ-12): Given a page holding one tagged and one untagged patient, when the list renders, then the header row is Code, Name, Age, Gender, Phone, Status, Next appointment in that order, with no extra column.
- AC-14 (REQ-12): Given a response whose items are P-000002 (registered 9 Dec local, untagged) followed by P-000001 (registered 10 Dec local, tagged), when the list renders, then the top row is P-000002 and the row below it is P-000001, in response order, so tagged rows are not moved up.
- AC-15 (REQ-12): Given the list shows a tagged patient, when the user types Test Patient 001 in the box labelled Search by name, code or phone, then the list is requested again with q=Test Patient 001 and the page parameter is dropped.
- AC-16 (REQ-12): Given the list shows a tagged patient, when the user picks Inactive in the Status filter, then the list is requested again with status=INACTIVE and the page parameter is dropped.
- AC-17 (REQ-12): Given a response with total 12 and two rows of which one is tagged, when the list renders, then the count line reads 12 patients, taken from total and not from the rows or the tags.
- AC-18 (REQ-12): Given a response with page 1, page_size 20 and total 25 holding a tagged patient, when the list renders, then the pagination reads 1–20 of 25 and choosing Next requests page=2.
- AC-19 (REQ-13): Given the existing cases in web/src/__tests__/PatientsPage.test.tsx (HMS-2 next appointment and LIVE-1 match count), when the suite runs after the change, then each existing case passes with its code unchanged.

## Overview
The Name cell of `PatientsPage` (C26) gains a tag after the existing `cell-link` Link (C6). A small helper in the same file decides "new": it reads the hospital zone from settings with the same `Asia/Kolkata` fallback the page already uses for the Next appointment column (C9, C30), takes today as `todayIn(zone)` (C7), takes the registration day as `todayIn(zone, new Date(registeredAt))`, and tags the row when that day is between `addDaysTo(today, -6)` (C8) and today, comparing YYYY-MM-DD strings. This mirrors the tile's window (C3) without any API change. The helper looks only at registeredAt, never at status, so Active and Inactive rows are treated alike (A-01). It runs per row on whatever page, search or filter the response holds (REQ-9).

The tag markup is `<span class="badge badge-new"><span aria-hidden="true">New</span><span class="sr-only">New patient</span></span>`, placed after the Link inside the same cell. The existing `.sr-only` class (C11) gives screen readers New patient, and the visible New is hidden from them. Default name choices (`badge-new`, the helper name) follow the `badge-<kind>` pattern of the status badges (C12). Trade-off: a visually hidden span works across screen readers more reliably than an aria-label on a non-interactive span, at the cost of one extra element.

`web/src/styles.css` adds `.badge-new` next to the status pills, using the teal accent tint (C13) chosen in A-02. It inherits the `.badge` base (C10). Trade-off: the tint is close to the Active green (C14), so the darker teal text and dot carry most of the contrast. The same tint appears in the older line 216 `.badge-active` rule, but line 518 overrides it, so no status badge shows it on screen.

Resolved finding F-1: AC-8 and REQ-7 now compare the badge-new colours only with the effective status badge rules at styles.css lines 518 to 523.

Regression partitions for REQ-12, each with and without a tagged row: columns (AC-13), sort order (AC-14), search (AC-15), status filter (AC-16), count (AC-17), paging (AC-18). The existing tests' rows use a 1 Oct 2026 registeredAt (C22). New cases freeze the clock and bring their own rows (CO-3), so the existing cases stay as they are (AC-19).

Main trade-off: "today" comes from the browser clock read in the hospital zone, while the tile uses the server clock. A badly set browser clock could tag one day differently from the tile. Sending a server "today" with the list would fix that but needs the API change the ticket rules out.

## Components
- CO-1 PatientsPage Name cell with New tag (module:sample-system:web), changed: serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-12, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-13, AC-14, AC-15, AC-16, AC-17, AC-18.
- CO-2 badge-new style rule (module:sample-system:web), changed: serves REQ-7, REQ-8, REQ-10, AC-8, AC-9, AC-11.
- CO-3 Patient list tests for the New tag (module:sample-system:web), changed: serves REQ-10, REQ-13, AC-11, AC-19.
- CO-4 Patients API list (module:sample-system:api), existing: serves REQ-11, AC-12.

Endpoints:
- EP-1 GET /api/patients — existing (CO-4; serves REQ-11, AC-12). Fields: registeredAt: string, not nullable, UTC ISO-8601 instant from Date.toISOString (YYYY-MM-DDTHH:mm:ss.sssZ), example 2026-12-09T18:45:00.000Z, known.
