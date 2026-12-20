---
schema: change-plan.v1
run_id: run_01MA9KM87G40A67PTWAE8FQNH8
step: plan
attempt: 2
skill: change-plan@1.1.0
inputs:
  - path: artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md
    sha256: fe95b435aea0491c8bd007646fbee8ac5de38116fa2106539b70206a5be7391d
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
    text: "The patient list page is the component `PatientsPage` in web/src/pages/PatientsPage.tsx."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L23"]
  - id: C2
    text: "The Name cell renders the full name as a link with class `cell-link` to /patients/<id>."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L84"]
  - id: C3
    text: "Every patient list item already carries `registeredAt` in the web types."
    cites: ["sample-system:web/src/api/types.ts#L88"]
  - id: C4
    text: "The API fills registeredAt from the patient row with `created_at.toISOString()`, a UTC ISO instant."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
  - id: C5
    text: "The Dashboard tile figure `new_patients` counts Active patients whose created_at falls from the start of the window to the end of today."
    cites: ["sample-system:api/src/services/dashboardService.ts#L121"]
  - id: C6
    text: "The tile window starts at the hospital-local day `addDays(today, -6)`, so it covers today and the 6 days before."
    cites: ["sample-system:api/src/services/dashboardService.ts#L111"]
  - id: C7
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C8
    text: "The web helper `todayIn` returns the YYYY-MM-DD date of an instant in a given time zone."
    cites: ["sample-system:web/src/lib/format.ts#L32"]
  - id: C9
    text: "The web helper `addDaysTo` returns the YYYY-MM-DD date n days after a given date."
    cites: ["sample-system:web/src/lib/format.ts#L94"]
  - id: C10
    text: "PatientsPage reads the hospital time zone from `useSettings`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L24"]
  - id: C11
    text: "PatientsPage already falls back to `Asia/Kolkata` when the settings zone is missing or invalid."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L14-L19"]
  - id: C12
    text: "Status badges render with the classes `badge-${status.toLowerCase()}` next to badge."
    cites: ["sample-system:web/src/components/StatusBadge.tsx#L6"]
  - id: C13
    text: "The effective status badge colours are set in the later rule block starting at `.badge-active`."
    cites: ["sample-system:web/src/styles.css#L518-L523"]
  - id: C14
    text: "The accent teal tint pair, background #E7F1F2 with text `#0B4F56`, is already used together by .picker-option.active."
    cites: ["sample-system:web/src/styles.css#L314"]
  - id: C15
    text: "styles.css already has a visually hidden utility class `.sr-only`."
    cites: ["sample-system:web/src/styles.css#L98"]
  - id: C16
    text: "The patient list has seven column headers, the last being `Next appointment`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L71-L77"]
  - id: C17
    text: "The API orders the patient list by `created_at DESC, id DESC`."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L120"]
  - id: C18
    text: "The page renders one row per item in response order with `list.data.items.map`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L81"]
  - id: C19
    text: "Changing the search text or the status filter drops the page parameter with `next.delete('page')`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L32"]
  - id: C20
    text: "The count line above the list is built from `list.data.total`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L44"]
  - id: C21
    text: "The Next button of the pagination calls `onPage(page + 1)`."
    cites: ["sample-system:web/src/components/Pagination.tsx#L19"]
  - id: C22
    text: "The existing patient list tests include the `HMS-2` next appointment block in web/src/__tests__/PatientsPage.test.tsx."
    cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L25"]
  - id: C23
    text: "GET /api/patients exists, served from `api/src/routes/patients.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
  - id: C24
    text: "The web app is the module rooted at `web/package.json`."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
  - id: C25
    text: "The glossary defines the period `Last 7 days` as whole hospital-local days ending today, the rule the dashboard tiles use."
    cites: ["context/glossary.md#period"]
  - id: C26
    text: "A list response holds only items, page, `page_size` and total, so it carries no hospital 'today'."
    cites: ["context/conventions.md#lists"]
  - id: C27
    text: "The existing test fixture registers every patient at `2026-10-01T04:30:00Z`."
    cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
  - id: C28
    text: "The web app already turns an instant into a hospital-local date with `todayIn(timeZone, new Date(iso))`."
    cites: ["sample-system:web/src/lib/format.ts#L84"]
  - id: C29
    text: "The API code is the module rooted at `api/package.json`."
    cites: ["context/generated/module-map.json#module:sample-system:api"]
  - id: C30
    text: "The user chose the `Accent teal tint` for the New tag."
    cites: ["runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-01"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: New tag after the name
    type: functional
    status: known
    statement: "On the patient list, a patient registered in the last 7 days shows a small `New` tag right after their name in the Name column."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L23-L24"]
  - id: REQ-2
    title: Name stays the only link
    type: functional
    status: known
    statement: "The patient's name stays a `link` to the patient page, and the tag is not part of that link."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L84"]
  - id: REQ-3
    title: Same window as the Dashboard tile
    type: functional
    status: known
    statement: "'The last 7 days' means the registration date in the hospital time zone is today or one of the `6 days` before, the same window as the Dashboard tile."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L26-L27", "context/glossary.md#period"]
  - id: REQ-4
    title: Hospital day counts near midnight
    type: constraint
    status: known
    statement: "Near midnight the hospital's day in `Asia/Kolkata` counts, both for the registration date and for today, not the browser's day or the UTC day."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L27-L29", "context/intent-baseline.md#constraints"]
  - id: REQ-5
    title: No tag before the window
    type: functional
    status: known
    statement: "Patients registered `before that window` show no tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L30"]
  - id: REQ-6
    title: Active and Inactive treated the same
    type: functional
    status: known
    statement: "Active and `Inactive` patients are treated the same: an Inactive patient registered in the window also shows the tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L30", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-02"]
  - id: REQ-7
    title: Badge style in accent teal tint
    type: functional
    status: known
    statement: "The tag uses the existing `badge` style in the accent teal tint (background #E7F1F2, text #0B4F56), a colour different from the status badges."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L32", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-01", "sample-system:web/src/styles.css#L314"]
  - id: REQ-8
    title: Accessible text New patient
    type: functional
    status: known
    statement: "The tag has the accessible text `New patient`: the visible 'New' is aria-hidden, and the accessible text sits in an sr-only span."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L33", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-03"]
  - id: REQ-9
    title: Tag on every page and filter
    type: functional
    status: known
    statement: "The tag shows on `every page` of the list and with any search or status filter, because it depends only on each patient's registration date."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L34-L35"]
  - id: REQ-10
    title: Only the web page and stylesheet change
    type: constraint
    status: known
    statement: "Only `web/src/pages/PatientsPage.tsx` and web/src/styles.css change (plus the patient list test); no API or database change is made."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L36-L37"]
  - id: REQ-11
    title: Columns unchanged
    type: constraint
    status: known
    statement: "The `columns` of the patient list are unchanged: Code, Name, Age, Gender, Phone, Status, Next appointment, in that order."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37-L38", "sample-system:web/src/pages/PatientsPage.tsx#L71-L77"]
  - id: REQ-12
    title: Sort order unchanged
    type: constraint
    status: known
    statement: "The `sort order` of the patient list is unchanged: the API orders by created_at DESC, id DESC, and the page renders the rows in response order."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:api/src/repositories/patientRepo.ts#L120", "sample-system:web/src/pages/PatientsPage.tsx#L81"]
  - id: REQ-13
    title: Search unchanged
    type: constraint
    status: known
    statement: "The `search` of the patient list is unchanged: changing the text sends a new list request with q and drops the page parameter."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L28-L33"]
  - id: REQ-14
    title: Status filter unchanged
    type: constraint
    status: known
    statement: "The status `filters` of the patient list are unchanged: changing the status sends a new list request with status and drops the page parameter."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L28-L33"]
  - id: REQ-15
    title: Count line unchanged
    type: constraint
    status: known
    statement: "The `count` line of the patient list is unchanged: it shows the response total, not the number of tagged rows."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L44"]
  - id: REQ-16
    title: Paging unchanged
    type: constraint
    status: known
    statement: "The `paging` of the patient list is unchanged: the Pagination control gets the response page, page_size and total, and Next asks for the following page."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L38", "sample-system:web/src/pages/PatientsPage.tsx#L103", "sample-system:web/src/components/Pagination.tsx#L19"]
  - id: REQ-17
    title: Existing tests pass unchanged
    type: constraint
    status: known
    statement: "The existing patient list `tests pass unchanged`."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L38", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L25"]
unknowns: []
questions: []
glossary:
  - term: Front-desk staff
    found: true
  - term: Dashboard
    found: true
  - term: Tile
    found: true
  - term: Period
    found: true
  - term: Inactive
    found: true
  - term: New tag
    found: false
    definition: "A small badge after a patient's name on the patient list, shown when the patient's registration date in the hospital time zone falls in the Last 7 days period (today and the 6 days before)."
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-3]
    text: "Given the browser clock is 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 16 Dec 2026, which makes today 16 Dec) and a patient with registeredAt 2026-12-10T06:30:00Z (12:00 local on 10 Dec, the oldest day of the window), when the patient list renders, then that patient's Name cell shows the full name followed by a tag reading \"New\"."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L28-L29", "context/intent-baseline.md#constraints"]
  - id: AC-2
    reqs: [REQ-5, REQ-3]
    text: "Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and a patient with registeredAt 2026-12-09T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 9 Dec, the day before the window), when the patient list renders, then that patient's Name cell shows only the full name, with no \"New\" tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L28-L30"]
  - id: AC-3
    reqs: [REQ-1, REQ-3]
    text: "Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and a patient with registeredAt 2026-12-16T03:00:00Z (Asia/Kolkata = UTC+05:30, so 08:30 local on 16 Dec, today), when the patient list renders, then that patient's Name cell shows the \"New\" tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L26-L27"]
  - id: AC-4
    reqs: [REQ-4]
    text: "Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and a patient with registeredAt 2026-12-09T18:45:00Z (Asia/Kolkata = UTC+05:30, so 00:15 local on 10 Dec: the UTC date is 9 Dec but the local date is 10 Dec, just after local midnight in the 00:00 to 05:29 band), when the patient list renders, then that patient's Name cell shows the \"New\" tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L27-L28", "context/intent-baseline.md#constraints"]
  - id: AC-5
    reqs: [REQ-4]
    text: "Given the browser clock is 2026-12-15T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 local on 16 Dec: the hospital's today is 16 Dec while the UTC date is still 15 Dec) and a patient with registeredAt 2026-12-09T12:00:00Z (17:30 local on 9 Dec), when the patient list renders, then that patient's Name cell shows no \"New\" tag, because the window is 10 Dec to 16 Dec and not the UTC-based 9 Dec to 15 Dec."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L27-L29", "context/intent-baseline.md#constraints"]
  - id: AC-6
    reqs: [REQ-2]
    text: "Given the tagged patient of AC-1 has id 1, when its Name cell is inspected, then the cell holds exactly one link, with href /patients/1, whose text is exactly the patient's full name, and the \"New\" tag is a sibling after that link, not inside it."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L24-L25", "sample-system:web/src/pages/PatientsPage.tsx#L84"]
  - id: AC-7
    reqs: [REQ-6]
    text: "Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and an Inactive patient with registeredAt 2026-12-10T06:30:00Z (12:00 local on 10 Dec), when the patient list renders, then that patient's Name cell shows the \"New\" tag and its Status cell still shows the Inactive status badge."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L30", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-02", "sample-system:web/src/pages/PatientsPage.tsx#L88"]
  - id: AC-8
    reqs: [REQ-7]
    text: "Given a tagged patient as in AC-1, when the tag element and web/src/styles.css are inspected, then the tag has the classes badge and badge-new, and the .badge-new rule (placed after the status badge block) sets background #E7F1F2 and colour #0B4F56, which differ from the effective colours of every status badge in that block (Active #E1F3E7, Inactive #F1F2F4, Scheduled #E6EEFF and the others)."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L32", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-01", "sample-system:web/src/styles.css#L518-L524", "sample-system:web/src/styles.css#L314"]
  - id: AC-9
    reqs: [REQ-8]
    text: "Given a tagged patient as in AC-1, when the tag is inspected, then its visible text \"New\" is inside an element with aria-hidden=\"true\", and the tag also contains an element with class sr-only whose text is exactly \"New patient\", so assistive technology reads \"New patient\" and not just \"New\"."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L33", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-03", "sample-system:web/src/styles.css#L98"]
  - id: AC-10
    reqs: [REQ-9]
    text: "Given the list is opened with page=2 in the URL, the browser clock is 2026-12-16T06:30:00Z and the page 2 response holds a patient with registeredAt 2026-12-10T06:30:00Z (12:00 local on 10 Dec), when the patient list renders, then that patient's Name cell shows the \"New\" tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L34-L35"]
  - id: AC-11
    reqs: [REQ-9]
    text: "Given the list is opened with a search text in q and status=INACTIVE in the URL, the browser clock is 2026-12-16T06:30:00Z and the response holds a matching patient with registeredAt 2026-12-11T06:30:00Z (12:00 local on 11 Dec), when the patient list renders, then that patient's Name cell shows the \"New\" tag."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L34-L35", "sample-system:web/src/pages/PatientsPage.tsx#L26"]
  - id: AC-12
    reqs: [REQ-10]
    text: "Given the change set of this run, when its changed files are listed, then they are only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, with no file under api/ or db/."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L36-L37"]
  - id: AC-13
    reqs: [REQ-11]
    text: "Given a page whose response holds one patient inside the window and one registered 2026-10-01T04:30:00Z (outside it), when the patient list renders, then the header row shows the seven columns Code, Name, Age, Gender, Phone, Status, Next appointment in that order, and both rows, tagged and untagged, have seven cells each."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37-L38", "sample-system:web/src/pages/PatientsPage.tsx#L71-L77", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
  - id: AC-14
    reqs: [REQ-12]
    text: "Given a response whose items are, in this order, a patient registered 2026-10-01T04:30:00Z (untagged) and then one registered 2026-12-10T06:30:00Z (tagged, with the clock at 2026-12-16T06:30:00Z), when the patient list renders, then the rows appear in that same response order, untagged first: the page neither re-sorts the rows nor groups the tagged ones."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L81", "sample-system:api/src/repositories/patientRepo.ts#L120"]
  - id: AC-15
    reqs: [REQ-13]
    text: "Given the list is open at page=2 and shows a tagged patient, when the search text is changed, then a new list request is sent with the new q and without page, as before the change."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L28-L33"]
  - id: AC-16
    reqs: [REQ-14]
    text: "Given the list is open at page=2 and shows a tagged patient, when the Status filter is changed to Inactive, then a new list request is sent with the chosen status and without page, as before the change."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L28-L33"]
  - id: AC-17
    reqs: [REQ-15]
    text: "Given a response with total 12 and two items, one of them tagged, when the patient list renders, then the count line reads \"12 patients\", from total and not from the rows or tags shown."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L44", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L64"]
  - id: AC-18
    reqs: [REQ-16]
    text: "Given a page 1 response with page_size 20, total 25 and one tagged patient, when the patient list renders and Next is selected, then the pagination first reads \"1–20 of 25\" (first = 1, last = the smaller of 25 and page 1 times page_size 20) and selecting Next sends a list request with page=2."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L38", "sample-system:web/src/components/Pagination.tsx#L19", "sample-system:web/src/pages/PatientsPage.tsx#L103"]
  - id: AC-19
    reqs: [REQ-17]
    text: "Given the existing test blocks in web/src/__tests__/PatientsPage.test.tsx (the HMS-2 next appointment block and the LIVE-1 match count block), when the web test suite runs after the change, then every one of them passes with its code unchanged."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/ticket.md#L38", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L25", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L52"]
components:
  - id: CO-1
    name: Patient list page (PatientsPage) renders the New tag in the Name cell
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, AC-1, AC-2, AC-3, AC-6, AC-7, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-16, AC-17, AC-18]
    trade_off: "The tag goes inline in the Name cell after the link instead of in a new column, so the column set stays unchanged (REQ-11); the name cell gets slightly wider for new patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L23", "sample-system:web/src/pages/PatientsPage.tsx#L84", "context/generated/module-map.json#module:sample-system:web", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-03"]
  - id: CO-2
    name: New-patient window check (a local function isNewPatient in web/src/pages/PatientsPage.tsx)
    module: module:sample-system:web
    change: new
    serves: [REQ-3, REQ-4, REQ-5, REQ-6, AC-1, AC-2, AC-3, AC-4, AC-5, AC-7]
    trade_off: "Kept in PatientsPage.tsx, not in format.ts, because REQ-10 allows only that file and styles.css. It computes today in the hospital zone from the browser clock, because the list response carries no today; it ignores status (A-02), so it can differ from the tile's Active-only count."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L14-L19", "context/conventions.md#lists", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-02"]
  - id: CO-3
    name: Badge modifier .badge-new in web/src/styles.css
    module: module:sample-system:web
    change: changed
    serves: [REQ-7, REQ-10, AC-8, AC-12]
    trade_off: "Reuses the accent teal tint (A-01) instead of new colours; it sits fairly close to the Active green, so the rule goes after the status badge block and keeps the badge dot for a consistent look."
    cites: ["sample-system:web/src/styles.css#L517", "sample-system:web/src/styles.css#L314", "runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-01"]
  - id: CO-4
    name: Date helpers todayIn and addDaysTo in web/src/lib/format.ts
    module: module:sample-system:web
    change: existing
    serves: [REQ-3, REQ-4, AC-1, AC-4, AC-5]
    trade_off: "Reused as they are, so the local-date rule matches the rest of the web app; format.ts itself does not change."
    cites: ["sample-system:web/src/lib/format.ts#L32", "sample-system:web/src/lib/format.ts#L94", "sample-system:web/src/lib/format.ts#L84"]
  - id: CO-5
    name: Patient list tests in web/src/__tests__/PatientsPage.test.tsx
    module: module:sample-system:web
    change: changed
    serves: [REQ-10, REQ-17, AC-12, AC-19]
    trade_off: "New tests are appended in their own describe block with a fixed fake Date; the existing HMS-2 and LIVE-1 blocks are not edited, at the cost of a small duplicated render helper."
    cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L25", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L52"]
  - id: CO-6
    name: Patient list API (GET /api/patients and PatientRepo.list)
    module: module:sample-system:api
    change: existing
    serves: [REQ-10, REQ-12, AC-12, AC-14]
    trade_off: "Left untouched: registeredAt already comes in every item, so no isNew field is added and the window rule lives only in the web app."
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:api/src/repositories/patientRepo.ts#L96", "context/generated/module-map.json#module:sample-system:api"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/patients
    change: existing
    component: CO-6
    serves: [REQ-1, REQ-10, AC-1, AC-12]
    trade_off: "Used as is; the web app derives the tag from the existing registeredAt field instead of a new server-computed flag."
    fields:
      - name: registeredAt
        type: string
        nullable: false
        format: "ISO-8601 UTC instant from Date.toISOString()"
        example: "2026-12-10T06:30:00.000Z"
        status: known
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:api/src/repositories/patientRepo.ts#L96", "sample-system:web/src/api/types.ts#L88"]
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Accent teal tint (proposed default)"
    decides: [REQ-7, AC-8, CO-3, C30]
  - id: A-02
    kind: question
    about: Q-02
    answer: "Tag Active and Inactive (proposed default)"
    decides: [REQ-6, AC-7, CO-2]
    mismatch:
      text: "The Dashboard tile counts only Active patients registered in the window; the user decided the New tag covers both Active and Inactive patients, as the ticket says."
      cites: ["sample-system:api/src/services/dashboardService.ts#L121"]
  - id: A-03
    kind: question
    about: Q-03
    answer: "aria-hidden \"New\" + sr-only text (proposed default)"
    decides: [REQ-8, AC-9, CO-1]
resolves:
  - id: F-1
    how: "C14, REQ-7, AC-8 and CO-3 now cite styles.css L314, where .picker-option.active holds both #E7F1F2 and #0B4F56."
---
# Change plan: HMS-50

## Summary
HMS-50 asks for a small "New" tag after the name on the patient list when the patient registered in the last 7 days. That is the same window as the Dashboard tile: the registration date in the hospital time zone (Asia/Kolkata) is today or one of the 6 days before. The tag must stay outside the name link, use the existing badge style in a colour of its own, read "New patient" to screen readers, and need no API or database change, since every list item already carries `registeredAt` (C3, C4). The main risks:
- taking the UTC date or the browser's date instead of the hospital day near midnight;
- an off-by-one at the window's oldest day;
- breaking the columns, order, filters, count or paging of the list, or its existing tests.

## Requirements
- REQ-1 New tag after the name (known): a patient registered in the last 7 days shows a small "New" tag right after their name in the Name column.
- REQ-2 Name stays the only link (known): the name stays a link to the patient page, and the tag is not part of that link.
- REQ-3 Same window as the Dashboard tile (known): the registration date in the hospital zone is today or one of the 6 days before.
- REQ-4 Hospital day counts near midnight (known): both the registration date and today are taken in Asia/Kolkata, not the browser's day or the UTC day.
- REQ-5 No tag before the window (known): patients registered before the window show no tag.
- REQ-6 Active and Inactive treated the same (known): an Inactive patient in the window also shows the tag.
- REQ-7 Badge style in accent teal tint (known): the existing badge style with background #E7F1F2 and text #0B4F56, a colour different from the status badges.
- REQ-8 Accessible text New patient (known): the visible "New" is aria-hidden, and an sr-only span holds "New patient".
- REQ-9 Tag on every page and filter (known): the tag shows on every page and with any search or status filter.
- REQ-10 Only the web page and stylesheet change (known): only PatientsPage.tsx and styles.css change (plus the patient list test); no API or database change.
- REQ-11 Columns unchanged (known): Code, Name, Age, Gender, Phone, Status, Next appointment.
- REQ-12 Sort order unchanged (known): the API orders by created_at DESC, id DESC, and the page renders rows in response order.
- REQ-13 Search unchanged (known): changing the text sends a new request with q and drops page.
- REQ-14 Status filter unchanged (known): changing the status sends a new request with status and drops page.
- REQ-15 Count line unchanged (known): it shows the response total.
- REQ-16 Paging unchanged (known): Pagination gets page, page_size and total, and Next asks for the following page.
- REQ-17 Existing tests pass unchanged (known).

## Known
- REQ-1, REQ-2: ticket acceptance criterion 1 (lines 23 to 25).
- REQ-3, REQ-4: ticket acceptance criterion 2 (lines 26 to 29), the Period entry of the glossary, and the hospital zone in the baseline constraints.
- REQ-5: ticket acceptance criterion 3 (line 30).
- REQ-6: ticket line 30, confirmed in the IDE (A-02).
- REQ-7: ticket line 32; the colour was chosen in the IDE (A-01), with values from styles.css.
- REQ-8: ticket line 33; the markup was chosen in the IDE (A-03).
- REQ-9: ticket acceptance criterion 5 (lines 34 to 35).
- REQ-10 to REQ-17: ticket acceptance criterion 6 (lines 36 to 38), with today's behaviour read from PatientsPage.tsx, Pagination.tsx and patientRepo.ts.

## Assumed
None. All three open choices were answered in the IDE.

## Unknown
None. (The self-check hint that AC-13 names no appointment status, such as SCHEDULED, COMPLETED, CANCELLED or NO_SHOW, is not a gap. AC-13 checks the patient list's columns, and the New tag depends only on registeredAt, never on appointment status.)

## Open questions
No open questions.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): which colour `.badge-new` should use → "Accent teal tint (proposed default)". Decides REQ-7, AC-8, CO-3 and C30. No mismatch.
- A-02 (Q-02, answered by eng-3fd6): whether Inactive patients in the window get the tag → "Tag Active and Inactive (proposed default)". Decides REQ-6, AC-7 and CO-2. Mismatch: the Dashboard tile counts only Active patients (dashboardService.ts line 121), while the user decided the tag covers both Active and Inactive patients, as the ticket says.
- A-03 (Q-03, answered by eng-3fd6): how to build the accessible text → "aria-hidden "New" + sr-only text (proposed default)". Decides REQ-8, AC-9 and CO-1. No mismatch.

Glossary follow-ups:
- New tag (not in glossary): a small badge after a patient's name on the patient list, shown when the patient's registration date in the hospital time zone falls in the Last 7 days period (today and the 6 days before).

## Out of scope
- Changing the Dashboard tile, for example to count Inactive patients too. The ticket only reuses its window.
- Adding an isNew flag or a hospital "today" to the API response. The ticket forbids API changes (REQ-10).
- Showing the tag anywhere else: the patient page, global search or the booking picker. The ticket names only the patient list.
- Re-rendering an open list exactly at hospital midnight. The tag is computed at each render, which the ticket does not ask to change.
- No instruction-like text, credentials or personal data were found in the inputs.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given the browser clock is 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 16 Dec 2026, which makes today 16 Dec) and a patient with registeredAt 2026-12-10T06:30:00Z (12:00 local on 10 Dec, the oldest day of the window), when the patient list renders, then that patient's Name cell shows the full name followed by a tag reading "New".
- AC-2 (REQ-5, REQ-3): Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and a patient with registeredAt 2026-12-09T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 local on 9 Dec, the day before the window), when the patient list renders, then that patient's Name cell shows only the full name, with no "New" tag.
- AC-3 (REQ-1, REQ-3): Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and a patient with registeredAt 2026-12-16T03:00:00Z (Asia/Kolkata = UTC+05:30, so 08:30 local on 16 Dec, today), when the patient list renders, then that patient's Name cell shows the "New" tag.
- AC-4 (REQ-4): Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and a patient with registeredAt 2026-12-09T18:45:00Z (Asia/Kolkata = UTC+05:30, so 00:15 local on 10 Dec: the UTC date is 9 Dec but the local date is 10 Dec, just after local midnight in the 00:00 to 05:29 band), when the patient list renders, then that patient's Name cell shows the "New" tag.
- AC-5 (REQ-4): Given the browser clock is 2026-12-15T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 local on 16 Dec: the hospital's today is 16 Dec while the UTC date is still 15 Dec) and a patient with registeredAt 2026-12-09T12:00:00Z (17:30 local on 9 Dec), when the patient list renders, then that patient's Name cell shows no "New" tag, because the window is 10 Dec to 16 Dec and not the UTC-based 9 Dec to 15 Dec.
- AC-6 (REQ-2): Given the tagged patient of AC-1 has id 1, when its Name cell is inspected, then the cell holds exactly one link, with href /patients/1, whose text is exactly the patient's full name, and the "New" tag is a sibling after that link, not inside it.
- AC-7 (REQ-6): Given the browser clock is 2026-12-16T06:30:00Z (12:00 local on 16 Dec 2026) and an Inactive patient with registeredAt 2026-12-10T06:30:00Z (12:00 local on 10 Dec), when the patient list renders, then that patient's Name cell shows the "New" tag and its Status cell still shows the Inactive status badge.
- AC-8 (REQ-7): Given a tagged patient as in AC-1, when the tag element and web/src/styles.css are inspected, then the tag has the classes badge and badge-new, and the .badge-new rule (placed after the status badge block) sets background #E7F1F2 and colour #0B4F56, which differ from the effective colours of every status badge in that block (Active #E1F3E7, Inactive #F1F2F4, Scheduled #E6EEFF and the others).
- AC-9 (REQ-8): Given a tagged patient as in AC-1, when the tag is inspected, then its visible text "New" is inside an element with aria-hidden="true", and the tag also contains an element with class sr-only whose text is exactly "New patient", so assistive technology reads "New patient" and not just "New".
- AC-10 (REQ-9): Given the list is opened with page=2 in the URL, the browser clock is 2026-12-16T06:30:00Z and the page 2 response holds a patient with registeredAt 2026-12-10T06:30:00Z (12:00 local on 10 Dec), when the patient list renders, then that patient's Name cell shows the "New" tag.
- AC-11 (REQ-9): Given the list is opened with a search text in q and status=INACTIVE in the URL, the browser clock is 2026-12-16T06:30:00Z and the response holds a matching patient with registeredAt 2026-12-11T06:30:00Z (12:00 local on 11 Dec), when the patient list renders, then that patient's Name cell shows the "New" tag.
- AC-12 (REQ-10): Given the change set of this run, when its changed files are listed, then they are only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, with no file under api/ or db/.
- AC-13 (REQ-11): Given a page whose response holds one patient inside the window and one registered 2026-10-01T04:30:00Z (outside it), when the patient list renders, then the header row shows the seven columns Code, Name, Age, Gender, Phone, Status, Next appointment in that order, and both rows, tagged and untagged, have seven cells each.
- AC-14 (REQ-12): Given a response whose items are, in this order, a patient registered 2026-10-01T04:30:00Z (untagged) and then one registered 2026-12-10T06:30:00Z (tagged, with the clock at 2026-12-16T06:30:00Z), when the patient list renders, then the rows appear in that same response order, untagged first: the page neither re-sorts the rows nor groups the tagged ones.
- AC-15 (REQ-13): Given the list is open at page=2 and shows a tagged patient, when the search text is changed, then a new list request is sent with the new q and without page, as before the change.
- AC-16 (REQ-14): Given the list is open at page=2 and shows a tagged patient, when the Status filter is changed to Inactive, then a new list request is sent with the chosen status and without page, as before the change.
- AC-17 (REQ-15): Given a response with total 12 and two items, one of them tagged, when the patient list renders, then the count line reads "12 patients", from total and not from the rows or tags shown.
- AC-18 (REQ-16): Given a page 1 response with page_size 20, total 25 and one tagged patient, when the patient list renders and Next is selected, then the pagination first reads "1–20 of 25" (first = 1, last = the smaller of 25 and page 1 times page_size 20) and selecting Next sends a list request with page=2.
- AC-19 (REQ-17): Given the existing test blocks in web/src/__tests__/PatientsPage.test.tsx (the HMS-2 next appointment block and the LIVE-1 match count block), when the web test suite runs after the change, then every one of them passes with its code unchanged.

## Overview
The change lives entirely in the web app (module `web`, C24). PatientsPage (C1) gains a local function, isNewPatient (CO-2), that works as follows:
- It takes the patient's registeredAt (C3, a UTC instant built from created_at, C4), the hospital zone from useSettings (C10) and the current time.
- It turns the registration instant into a hospital-local date with todayIn, as the web app already does (C8, C28).
- It takes today as todayIn of the browser clock in the same zone, and the window's oldest day as addDaysTo(today, -6) (C9).
- It returns true when the registration date lies from that oldest day to today, inclusive.

This mirrors the tile's window, from addDays(today, -6) to the end of today (C5, C6), and the glossary's Last 7 days period (C25). For a missing or invalid zone, the function falls back to Asia/Kolkata the same way startsAt already does (C11). The Name cell keeps its cell-link (C2) and gets the tag as a sibling after it: `<span class="badge badge-new"><span aria-hidden="true">New</span><span class="sr-only">New patient</span></span>` (A-03, C15). styles.css gains one `.badge-new` rule in the accent teal tint (A-01, C14), placed after the status badge block (C13), so the later rules do not override it.

Regression partitions: every "unchanged" criterion is checked on a page that holds a tagged row, and AC-13 also holds an untagged row. The columns (C16), the response-order rendering (C18) over the API's created_at DESC, id DESC order (C17), the search and filter page reset (C19), the count line (C20) and the pagination (C21) are all left as they are. The existing tests (C22) are not edited. Their fixture date 2026-10-01T04:30:00Z (C27) lies outside the window at any current date in December 2026, so their rows show no tag. The new tests fix the clock with a fake Date.

Trade-offs:
- "Today" comes from the browser clock in the hospital zone. The list response holds no today (C26) and the API may not change, so a browser with a wrong clock can tag differently from the server's tile.
- The tag ignores status (A-02), so the number of tagged rows can exceed the tile's Active-only count (C5).
- The function lives in PatientsPage.tsx rather than format.ts, to keep to the two files the ticket allows.
- The teal tint reuses an existing colour rather than adding a new one, at the cost of sitting fairly close to the Active green.

Resolved review findings:
- F-1: C14, REQ-7, AC-8 and CO-3 now cite styles.css L314, where .picker-option.active holds both #E7F1F2 and #0B4F56.

## Components
- CO-1 Patient list page (PatientsPage) renders the New tag in the Name cell: changed; serves REQ-1, REQ-2, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, AC-1, AC-2, AC-3, AC-6, AC-7, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-16, AC-17, AC-18.
- CO-2 New-patient window check (local function isNewPatient in web/src/pages/PatientsPage.tsx): new; serves REQ-3, REQ-4, REQ-5, REQ-6, AC-1, AC-2, AC-3, AC-4, AC-5, AC-7.
- CO-3 Badge modifier .badge-new in web/src/styles.css: changed; serves REQ-7, REQ-10, AC-8, AC-12.
- CO-4 Date helpers todayIn and addDaysTo in web/src/lib/format.ts: existing; serves REQ-3, REQ-4, AC-1, AC-4, AC-5.
- CO-5 Patient list tests in web/src/__tests__/PatientsPage.test.tsx: changed; serves REQ-10, REQ-17, AC-12, AC-19.
- CO-6 Patient list API (GET /api/patients and PatientRepo.list): existing; serves REQ-10, REQ-12, AC-12, AC-14.

Endpoints:
- EP-1 GET /api/patients — existing (component CO-6; serves REQ-1, REQ-10, AC-1, AC-12)
  - registeredAt: string, not nullable, ISO-8601 UTC instant from Date.toISOString(), example "2026-12-10T06:30:00.000Z", known.
