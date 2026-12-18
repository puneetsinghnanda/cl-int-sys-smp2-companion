---
schema: change-plan.v1
run_id: run_01MA4DDYP0JWA1B7PPKCYMPXX6
step: plan
attempt: 1
skill: change-plan@1.1.0
inputs:
- path: artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md
  sha256: efc38a820da37220b80f59fe8c86b258d7ab36b8b4dccb4fa4c3a67c11e80515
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
  text: 'The patient list page is the `PatientsPage` component.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L23']
- id: C2
  text: 'The Name cell renders the full name as a link with class `cell-link` to the patient page.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L84']
- id: C3
  text: 'The list table has seven header cells, the last being `Next appointment`.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L71-L77']
- id: C4
  text: 'Each patient in the web list type carries `registeredAt`.'
  cites: ['sample-system:web/src/api/types.ts#L88']
- id: C5
  text: 'The API fills registeredAt from the patient row with `created_at.toISOString()`.'
  cites: ['sample-system:api/src/repositories/patientRepo.ts#L96']
- id: C6
  text: 'The list query sorts newest first with `ORDER BY created_at DESC, id DESC`.'
  cites: ['sample-system:api/src/repositories/patientRepo.ts#L120']
- id: C7
  text: 'The Dashboard tile figure is computed as `new_patients` from created_at.'
  cites: ['sample-system:api/src/services/dashboardService.ts#L121']
- id: C8
  text: 'The tile window starts at the start of the hospital day six days before today: `addDays(today, -6)`.'
  cites: ['sample-system:api/src/services/dashboardService.ts#L111']
- id: C9
  text: 'The tile counts only Active patients: `status = ''ACTIVE'' AND created_at`.'
  cites: ['sample-system:api/src/services/dashboardService.ts#L121']
- id: C10
  text: 'The web helper `todayIn` returns a YYYY-MM-DD date in a given time zone.'
  cites: ['sample-system:web/src/lib/format.ts#L32']
- id: C11
  text: 'The web helper `addDaysTo` shifts a YYYY-MM-DD day by n days.'
  cites: ['sample-system:web/src/lib/format.ts#L94']
- id: C12
  text: 'The settings context defaults the hospital zone to `Asia/Kolkata`.'
  cites: ['sample-system:web/src/hooks/useSettings.tsx#L4']
- id: C13
  text: 'The Next appointment column falls back to `''Asia/Kolkata''` when the settings zone is invalid.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L18']
- id: C14
  text: 'The shared pill style is the `.badge` rule.'
  cites: ['sample-system:web/src/styles.css#L517']
- id: C15
  text: 'Status badges take the class `badge-${status.toLowerCase()}`.'
  cites: ['sample-system:web/src/components/StatusBadge.tsx#L6']
- id: C16
  text: 'The `.badge-active` rule is now green, overriding the earlier teal tint.'
  cites: ['sample-system:web/src/styles.css#L518']
- id: C17
  text: 'The earlier teal accent tint is `#E7F1F2` with text `#0B4F56`, used by no current status badge.'
  cites: ['sample-system:web/src/styles.css#L216']
- id: C18
  text: 'A visually hidden text class `.sr-only` exists.'
  cites: ['sample-system:web/src/styles.css#L98']
- id: C19
  text: 'The count line shows `''1 patient''` for one match and the en-IN formatted total followed by patients otherwise.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L44']
- id: C20
  text: 'Pagination takes page, page size and total from the response: `pageSize={list.data.page_size}`.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L103']
- id: C21
  text: 'Changing search or status sets its URL parameter and drops the page parameter: `next.delete(''page'')`.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L32']
- id: C22
  text: 'The existing patient list tests live in `web/src/__tests__/PatientsPage.test.tsx`.'
  cites: ['context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx']
- id: C23
  text: 'The web app is one module rooted at `web/package.json`.'
  cites: ['context/generated/module-map.json#module:sample-system:web']
- id: C24
  text: 'The patient list endpoint is served by `api/src/routes/patients.ts`.'
  cites: ['context/generated/api-inventory.json#http:GET:/api/patients']
- id: C25
  text: 'The hospital time zone is `Asia/Kolkata`.'
  cites: ['context/intent-baseline.md#constraints']
- id: C26
  text: 'Instants are stored in UTC and "today" uses the hospital zone `HOSPITAL_TZ`.'
  cites: ['context/architecture.md#time-and-slots']
- id: C27
  text: 'Lists answer with `20 per page`.'
  cites: ['context/conventions.md#lists']
- id: C28
  text: 'The Dashboard tile figure the ticket refers to is `insights.newPatients7d`.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L18']
- id: C29
  text: 'The tag colour is the `Teal accent tint` (A-01).'
  cites: ['runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-01']
- id: C30
  text: 'The browser-clock reading of today was confirmed: `Yes, confirm` (A-02).'
  cites: ['runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-02']
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17]
assumed: []
unknown: []
requirements:
- id: REQ-1
  title: New tag after the name
  type: functional
  status: known
  statement: 'On the patient list, a patient registered in the last 7 days shows a small `"New" tag` right after their name in the Name column.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L23-L24']
- id: REQ-2
  title: Tag outside the name link
  type: functional
  status: known
  statement: 'The name stays a link to the patient page; the tag is `not part of the link`.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L24-L25', 'sample-system:web/src/pages/PatientsPage.tsx#L84']
- id: REQ-3
  title: Same window as the Dashboard tile
  type: functional
  status: known
  statement: 'A patient counts as new when the local date of registeredAt, in the hospital time zone, is today or one of the `6 days before`, the same window as the Dashboard tile.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L26-L27', 'sample-system:api/src/services/dashboardService.ts#L111']
- id: REQ-4
  title: Hospital day decides near midnight
  type: functional
  status: known
  statement: 'Near midnight the `hospital''s day counts`, not the browser''s or the UTC day, both for the registration date and for today.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L27-L28', 'context/intent-baseline.md#constraints']
- id: REQ-5
  title: No tag before the window
  type: functional
  status: known
  statement: 'Patients registered `before that window` show no tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L30']
- id: REQ-6
  title: Active and Inactive alike
  type: functional
  status: known
  statement: '`Active and Inactive` patients are treated the same: the tag depends only on the registration date, not on the status.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L30-L31']
- id: REQ-7
  title: Badge style in the teal accent tint
  type: functional
  status: known
  statement: 'The tag uses the existing `badge` style with its own colour, the teal accent tint chosen in A-01, different from every status badge.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L32', 'sample-system:web/src/styles.css#L216', 'runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-01']
- id: REQ-8
  title: Accessible text New patient
  type: functional
  status: known
  statement: 'The tag has the accessible text `"New patient"` so a screen reader does not just read "New".'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L33']
- id: REQ-9
  title: Every page and every filter
  type: functional
  status: known
  statement: 'The tag shows on `every page of the list` and with any search or status filter.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L34-L35']
- id: REQ-10
  title: Web files only
  type: constraint
  status: known
  statement: 'Only `web/src/pages/PatientsPage.tsx` and web/src/styles.css change, plus the patient list test; no API or database change is made.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L36-L37']
- id: REQ-11
  title: Columns unchanged
  type: constraint
  status: known
  statement: 'The list keeps its seven columns in the same order, ending with `Next appointment`.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L71-L77']
- id: REQ-12
  title: Sort order unchanged
  type: constraint
  status: known
  statement: 'Rows keep the order the API returns, newest first (`ORDER BY created_at DESC, id DESC`); the tag never reorders them.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:api/src/repositories/patientRepo.ts#L120']
- id: REQ-13
  title: Search and filters unchanged
  type: constraint
  status: known
  statement: 'Search text and the status filter still set their URL parameter and drop the page parameter (`next.delete(''page'')`).'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L28-L33']
- id: REQ-14
  title: Count line unchanged
  type: constraint
  status: known
  statement: 'The count line still shows the response total, `list.data.total`, singular for one match and plural otherwise, as before the change.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L44']
- id: REQ-15
  title: Paging unchanged
  type: constraint
  status: known
  statement: 'Pagination still takes page, page size and total from the response (`pageSize={list.data.page_size}`), 20 per page.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L38', 'sample-system:web/src/pages/PatientsPage.tsx#L103', 'context/conventions.md#lists']
- id: REQ-16
  title: Existing tests pass unchanged
  type: constraint
  status: known
  statement: 'The existing tests in `web/src/__tests__/PatientsPage.test.tsx` pass without edits.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L38', 'context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx']
- id: REQ-17
  title: Today from the browser clock in the hospital zone
  type: functional
  status: known
  statement: 'Today is the browser''s current time converted to the hospital zone from settings with `todayIn`, falling back to Asia/Kolkata when the zone is missing or invalid, as the Next appointment column does.'
  cites: ['sample-system:web/src/lib/format.ts#L32', 'sample-system:web/src/pages/PatientsPage.tsx#L18', 'runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-02']
unknowns: []
questions: []
glossary:
- term: Front-desk staff
  found: true
- term: Dashboard
  found: true
- term: Tile
  found: true
- term: Inactive
  found: true
- term: New tag
  found: false
  definition: 'A small badge reading "New" (accessible text "New patient") after a patient''s name on the patient list, shown while the patient''s registration date in the hospital time zone is today or one of the 6 days before.'
acceptance_criteria:
- id: AC-1
  reqs: [REQ-1, REQ-3]
  text: 'Given hospital zone Asia/Kolkata, the browser clock at 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 on 16 Dec local) and an Active patient with registeredAt 2026-12-10T06:30:00Z (12:00 on 10 Dec local), when the patient list loads, then the Name cell shows the patient''s name followed directly by a "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L23-L24', 'artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L28-L29']
- id: AC-2
  reqs: [REQ-5, REQ-3]
  text: 'Given the browser clock at 2026-12-16T06:30:00Z (12:00 on 16 Dec local) and a patient with registeredAt 2026-12-09T06:30:00Z (12:00 on 9 Dec local, the latest day before the window), when the patient list loads, then the Name cell shows only the name and no "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L29-L30']
- id: AC-3
  reqs: [REQ-4]
  text: 'Given the browser''s own zone is UTC, the browser clock at 2026-12-16T06:30:00Z and a patient with registeredAt 2026-12-09T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 on 10 Dec local, just after local midnight in the 00:00 to 05:29 band, while its UTC date is 9 Dec), when the patient list loads, then the Name cell shows the "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L27-L28', 'context/intent-baseline.md#constraints']
- id: AC-4
  reqs: [REQ-4, REQ-17]
  text: 'Given the browser''s own zone is UTC and the browser clock at 2026-12-16T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 on 17 Dec local, after local midnight, while the UTC date is 16 Dec; hospital today is 17 Dec and the window runs 11 Dec to 17 Dec), and a patient with registeredAt 2026-12-10T06:30:00Z (12:00 on 10 Dec local), when the patient list loads, then the Name cell shows no "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L27-L28', 'sample-system:web/src/lib/format.ts#L32', 'runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-02']
- id: AC-5
  reqs: [REQ-1, REQ-3]
  text: 'Given the browser clock at 2026-12-16T06:30:00Z (12:00 on 16 Dec local) and a patient with registeredAt 2026-12-16T03:30:00Z (09:00 on 16 Dec local, today), when the patient list loads, then the Name cell shows the "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L26-L27']
- id: AC-6
  reqs: [REQ-2]
  text: 'Given a patient who shows the "New" tag, when the Name cell renders, then the link to /patients/<id> holds exactly the patient''s full name as its text and the tag is a sibling after that link, not inside it.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L24-L25', 'sample-system:web/src/pages/PatientsPage.tsx#L84']
- id: AC-7
  reqs: [REQ-6]
  text: 'Given the browser clock at 2026-12-16T06:30:00Z and an Inactive patient with registeredAt 2026-12-12T06:30:00Z (12:00 on 12 Dec local), when the patient list loads, then the Name cell shows the "New" tag and the Status cell still shows the Inactive status badge.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L30-L31', 'sample-system:web/src/components/StatusBadge.tsx#L5']
- id: AC-8
  reqs: [REQ-7]
  text: 'Given a patient who shows the "New" tag, when the tag renders, then it carries the classes badge and badge-new, the badge-new rule sets the teal accent tint chosen in A-01 (background #E7F1F2, text #0B4F56, dot #0B6B74), and the tag carries no badge-active, badge-inactive or other status class.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L32', 'sample-system:web/src/styles.css#L216', 'runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-01']
- id: AC-9
  reqs: [REQ-8]
  text: 'Given a patient who shows the "New" tag, when assistive technology reads the Name cell, then the tag is announced as "New patient": the visible "New" is hidden from assistive technology and "New patient" sits in a visually hidden sr-only span.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L33', 'sample-system:web/src/styles.css#L98']
- id: AC-10
  reqs: [REQ-9]
  text: 'Given the browser clock at 2026-12-16T06:30:00Z and the URL ?page=2, whose response holds a patient with registeredAt 2026-12-14T06:30:00Z (12:00 on 14 Dec local), when the patient list loads, then that patient''s Name cell on page 2 shows the "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L34-L35']
- id: AC-11
  reqs: [REQ-9]
  text: 'Given the browser clock at 2026-12-16T06:30:00Z and a search text with status filter Inactive in the URL, whose response holds an Inactive patient with registeredAt 2026-12-14T06:30:00Z (12:00 on 14 Dec local), when the patient list loads, then that patient''s Name cell shows the "New" tag.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L34-L35']
- id: AC-12
  reqs: [REQ-10]
  text: 'Given the implemented change, when its diff is listed, then it touches only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, and no file under api/ or db/.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L36-L37']
- id: AC-13
  reqs: [REQ-11]
  text: 'Given a list holding one patient with the "New" tag and one without, when the patient list loads, then the header cells read Code, Name, Age, Gender, Phone, Status, Next appointment, in that order, as before the change.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L71-L77']
- id: AC-14
  reqs: [REQ-12]
  text: 'Given a response listing three patients in the order tagged, untagged, tagged (the API sorts newest first), when the patient list loads, then the rows appear in exactly that order.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:api/src/repositories/patientRepo.ts#L120']
- id: AC-15
  reqs: [REQ-13]
  text: 'Given page 2 of a list with a tagged patient is open, when staff type in the search box, then the next list request carries q with the typed text and no page parameter, as before the change.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L28-L33']
- id: AC-16
  reqs: [REQ-13]
  text: 'Given page 2 of a list with a tagged patient is open, when staff choose the status Inactive, then the next list request carries status=INACTIVE and no page parameter, as before the change.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L28-L33']
- id: AC-17
  reqs: [REQ-14]
  text: 'Given a response with total 1 whose patient shows the "New" tag, when the patient list loads, then the count line reads 1 patient.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L44']
- id: AC-18
  reqs: [REQ-14]
  text: 'Given a response with total 45 whose first page holds tagged and untagged patients, when the patient list loads, then the count line reads 45 patients, the total from the response and not the number of tagged rows.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L37', 'sample-system:web/src/pages/PatientsPage.tsx#L44']
- id: AC-19
  reqs: [REQ-15]
  text: 'Given a response with page 2, page_size 20 and total 45 holding tagged rows, when the patient list loads, then Pagination receives page 2, pageSize 20 and total 45, and choosing the next page sets page=3 in the URL.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L38', 'sample-system:web/src/pages/PatientsPage.tsx#L103', 'context/conventions.md#lists']
- id: AC-20
  reqs: [REQ-16]
  text: 'Given the implemented change, when the web tests run, then every existing test in web/src/__tests__/PatientsPage.test.tsx (the HMS-2 next appointment column and the LIVE-1 match count) passes with no edit to those tests.'
  cites: ['artifacts/HMS-50/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ticket.md#L38', 'context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx']
components:
- id: CO-1
  name: PatientsPage Name cell with New tag
  module: module:sample-system:web
  change: changed
  serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-17, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-13, AC-14, AC-15, AC-16, AC-17, AC-18, AC-19]
  trade_off: 'Today comes from the browser clock in the hospital zone (A-02): no API change, but a browser with a wrong clock can tag one day early or late near the window edge.'
  cites: ['sample-system:web/src/pages/PatientsPage.tsx#L23', 'context/generated/module-map.json#module:sample-system:web', 'runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-02']
- id: CO-2
  name: badge-new colour rule
  module: module:sample-system:web
  change: changed
  serves: [REQ-7, AC-8]
  trade_off: 'Reuses the teal accent tint (A-01) instead of a new colour: matches the app''s accent, but sits close to the green Active badge for some colour-blind users, so the "New" text carries the meaning.'
  cites: ['sample-system:web/src/styles.css#L517', 'sample-system:web/src/styles.css#L216', 'runs/run_01MA4DDYP0JWA1B7PPKCYMPXX6/ide-answers.md#a-01']
- id: CO-3
  name: Patient list tests
  module: module:sample-system:web
  change: changed
  serves: [REQ-10, REQ-16, AC-12, AC-20]
  trade_off: 'New cases are added to the existing test file rather than a new one, as the ticket allows only the patient list test to change.'
  cites: ['context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx']
- id: CO-4
  name: Date helpers todayIn and addDaysTo
  module: module:sample-system:web
  change: existing
  serves: [REQ-3, REQ-4, REQ-17, AC-1, AC-2, AC-3, AC-4, AC-5]
  trade_off: 'Reused unchanged; comparing YYYY-MM-DD strings avoids any UTC arithmetic in the page.'
  cites: ['sample-system:web/src/lib/format.ts#L32', 'sample-system:web/src/lib/format.ts#L94']
- id: CO-5
  name: Patient list route
  module: module:sample-system:api
  change: existing
  serves: [REQ-10, AC-12]
  trade_off: 'Left as is: registeredAt already reaches the page, so the API and database stay untouched.'
  cites: ['context/generated/api-inventory.json#http:GET:/api/patients', 'sample-system:api/src/repositories/patientRepo.ts#L96']
endpoints:
- id: EP-1
  method: GET
  path: /api/patients
  change: existing
  component: CO-5
  serves: [REQ-10, AC-12]
  trade_off: 'No change: the page reads the existing registeredAt field.'
  fields: []
  cites: ['context/generated/api-inventory.json#http:GET:/api/patients']
answers:
- id: A-01
  kind: question
  about: Q-01
  answer: 'Teal accent tint (proposed default)'
  decides: [REQ-7, AC-8, CO-2, C29]
- id: A-02
  kind: assumption
  about: REQ-17
  answer: 'Yes, confirm'
  decides: [REQ-17, AC-4, CO-1, C30]
---
# Change plan: HMS-50

## Summary
HMS-50 asks the patient list to tag patients registered in the last 7 days with a small "New" badge after their name, using the same window as the Dashboard tile `insights.newPatients7d`: the registration date in the hospital time zone (Asia/Kolkata) is today or one of the 6 days before. The change is confined to `web/src/pages/PatientsPage.tsx`, `web/src/styles.css` and the patient list test; the API already sends `registeredAt`. The main risks are the date boundary (using the UTC or browser day instead of the hospital day, for the registration date or for today) and accidental regressions in the list's columns, order, search, filters, count or paging. Today comes from the browser clock, so a wrong client clock shifts the window.

## Requirements
- REQ-1 New tag after the name (known): a patient registered in the last 7 days shows a small "New" tag right after their name in the Name column.
- REQ-2 Tag outside the name link (known): the name stays a link to the patient page; the tag is not part of the link.
- REQ-3 Same window as the Dashboard tile (known): new means the registration date in the hospital zone is today or one of the 6 days before.
- REQ-4 Hospital day decides near midnight (known): the hospital's day counts, not the browser's or the UTC day, for the registration date and for today.
- REQ-5 No tag before the window (known): patients registered before the window show no tag.
- REQ-6 Active and Inactive alike (known): the tag depends only on the registration date, not the status.
- REQ-7 Badge style in the teal accent tint (known): the tag uses the existing badge style in the teal accent tint, different from every status badge.
- REQ-8 Accessible text New patient (known): the tag reads "New patient" to a screen reader.
- REQ-9 Every page and every filter (known): the tag shows on every page and with any search or status filter.
- REQ-10 Web files only (constraint, known): only PatientsPage.tsx, styles.css and the patient list test change; no API or database change.
- REQ-11 Columns unchanged (constraint, known): the seven columns keep their order.
- REQ-12 Sort order unchanged (constraint, known): rows keep the API's newest-first order.
- REQ-13 Search and filters unchanged (constraint, known): search and status still set their URL parameter and drop the page.
- REQ-14 Count line unchanged (constraint, known): the count line still shows the response total.
- REQ-15 Paging unchanged (constraint, known): Pagination still uses page, page size and total from the response, 20 per page.
- REQ-16 Existing tests pass unchanged (constraint, known): the existing PatientsPage tests pass without edits.
- REQ-17 Today from the browser clock in the hospital zone (known): today is the browser's current time in the settings zone, falling back to Asia/Kolkata.

## Known
- REQ-1, REQ-2: ticket criterion 1 (L23-L25); the name link is the existing `cell-link` (C2).
- REQ-3, REQ-4: ticket criterion 2 (L26-L28); the tile window starts six days before today (C8) and the hospital zone is Asia/Kolkata (C25, C26).
- REQ-5, REQ-6: ticket criterion 3 (L30-L31).
- REQ-7: ticket criterion 4 (L32), colour decided in A-01.
- REQ-8: ticket criterion 4 (L33).
- REQ-9: ticket criterion 5 (L34-L35).
- REQ-10 to REQ-16: ticket criterion 6 (L36-L38), with the existing behaviour read from the product code (C3, C6, C19, C20, C21, C22).
- REQ-17: confirmed by the user in A-02; built on `todayIn` (C10) and the existing zone fallback (C13).

## Assumed
None

## Unknown
None

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): which colour should the tag use? Answer: Teal accent tint (proposed default). Decides REQ-7, AC-8, CO-2, C29. No mismatch with the ticket, which only asks for a colour different from the status badges.
- A-02 (REQ-17, answered by eng-3fd6): is today the browser clock converted to the hospital zone? Answer: Yes, confirm. Decides REQ-17, AC-4, CO-1, C30. No mismatch.

Glossary follow-ups:
- New tag (not in the glossary): a small badge reading "New" (accessible text "New patient") after a patient's name on the patient list, shown while the patient's registration date in the hospital time zone is today or one of the 6 days before.

## Out of scope
- Changing the Dashboard tile: it counts only Active patients (C9) while the tag treats Active and Inactive alike (REQ-6), as the ticket asks; the tile is not touched.
- Tagging new patients elsewhere (patient page, global search, Up next): the ticket names only the patient list.
- Any API, database or migration change: excluded by the ticket (L37).

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given hospital zone Asia/Kolkata, the browser clock at 2026-12-16T06:30:00Z (Asia/Kolkata = UTC+05:30, so 12:00 on 16 Dec local) and an Active patient with registeredAt 2026-12-10T06:30:00Z (12:00 on 10 Dec local), when the patient list loads, then the Name cell shows the patient's name followed directly by a "New" tag.
- AC-2 (REQ-5, REQ-3): Given the browser clock at 2026-12-16T06:30:00Z (12:00 on 16 Dec local) and a patient with registeredAt 2026-12-09T06:30:00Z (12:00 on 9 Dec local, the latest day before the window), when the patient list loads, then the Name cell shows only the name and no "New" tag.
- AC-3 (REQ-4): Given the browser's own zone is UTC, the browser clock at 2026-12-16T06:30:00Z and a patient with registeredAt 2026-12-09T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 on 10 Dec local, just after local midnight in the 00:00 to 05:29 band, while its UTC date is 9 Dec), when the patient list loads, then the Name cell shows the "New" tag.
- AC-4 (REQ-4, REQ-17): Given the browser's own zone is UTC and the browser clock at 2026-12-16T19:00:00Z (Asia/Kolkata = UTC+05:30, so 00:30 on 17 Dec local, after local midnight, while the UTC date is 16 Dec; hospital today is 17 Dec and the window runs 11 Dec to 17 Dec), and a patient with registeredAt 2026-12-10T06:30:00Z (12:00 on 10 Dec local), when the patient list loads, then the Name cell shows no "New" tag.
- AC-5 (REQ-1, REQ-3): Given the browser clock at 2026-12-16T06:30:00Z (12:00 on 16 Dec local) and a patient with registeredAt 2026-12-16T03:30:00Z (09:00 on 16 Dec local, today), when the patient list loads, then the Name cell shows the "New" tag.
- AC-6 (REQ-2): Given a patient who shows the "New" tag, when the Name cell renders, then the link to /patients/<id> holds exactly the patient's full name as its text and the tag is a sibling after that link, not inside it.
- AC-7 (REQ-6): Given the browser clock at 2026-12-16T06:30:00Z and an Inactive patient with registeredAt 2026-12-12T06:30:00Z (12:00 on 12 Dec local), when the patient list loads, then the Name cell shows the "New" tag and the Status cell still shows the Inactive status badge.
- AC-8 (REQ-7): Given a patient who shows the "New" tag, when the tag renders, then it carries the classes badge and badge-new, the badge-new rule sets the teal accent tint chosen in A-01 (background #E7F1F2, text #0B4F56, dot #0B6B74), and the tag carries no badge-active, badge-inactive or other status class.
- AC-9 (REQ-8): Given a patient who shows the "New" tag, when assistive technology reads the Name cell, then the tag is announced as "New patient": the visible "New" is hidden from assistive technology and "New patient" sits in a visually hidden sr-only span.
- AC-10 (REQ-9): Given the browser clock at 2026-12-16T06:30:00Z and the URL ?page=2, whose response holds a patient with registeredAt 2026-12-14T06:30:00Z (12:00 on 14 Dec local), when the patient list loads, then that patient's Name cell on page 2 shows the "New" tag.
- AC-11 (REQ-9): Given the browser clock at 2026-12-16T06:30:00Z and a search text with status filter Inactive in the URL, whose response holds an Inactive patient with registeredAt 2026-12-14T06:30:00Z (12:00 on 14 Dec local), when the patient list loads, then that patient's Name cell shows the "New" tag.
- AC-12 (REQ-10): Given the implemented change, when its diff is listed, then it touches only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, and no file under api/ or db/.
- AC-13 (REQ-11): Given a list holding one patient with the "New" tag and one without, when the patient list loads, then the header cells read Code, Name, Age, Gender, Phone, Status, Next appointment, in that order, as before the change.
- AC-14 (REQ-12): Given a response listing three patients in the order tagged, untagged, tagged (the API sorts newest first), when the patient list loads, then the rows appear in exactly that order.
- AC-15 (REQ-13): Given page 2 of a list with a tagged patient is open, when staff type in the search box, then the next list request carries q with the typed text and no page parameter, as before the change.
- AC-16 (REQ-13): Given page 2 of a list with a tagged patient is open, when staff choose the status Inactive, then the next list request carries status=INACTIVE and no page parameter, as before the change.
- AC-17 (REQ-14): Given a response with total 1 whose patient shows the "New" tag, when the patient list loads, then the count line reads 1 patient.
- AC-18 (REQ-14): Given a response with total 45 whose first page holds tagged and untagged patients, when the patient list loads, then the count line reads 45 patients, the total from the response and not the number of tagged rows.
- AC-19 (REQ-15): Given a response with page 2, page_size 20 and total 45 holding tagged rows, when the patient list loads, then Pagination receives page 2, pageSize 20 and total 45, and choosing the next page sets page=3 in the URL.
- AC-20 (REQ-16): Given the implemented change, when the web tests run, then every existing test in web/src/__tests__/PatientsPage.test.tsx (the HMS-2 next appointment column and the LIVE-1 match count) passes with no edit to those tests.

## Overview
The page works out, per row, whether the patient is new: it takes the hospital zone from `useSettings` (falling back to Asia/Kolkata on a missing or invalid zone, as the Next appointment column does, C13), computes today with `todayIn(zone, new Date())` and the registration day with `todayIn(zone, new Date(registeredAt))` (C10), and tags the row when the registration day lies between `addDaysTo(today, -6)` (C11) and today, comparing YYYY-MM-DD strings. That mirrors the tile's window, which starts at the hospital day six days before today (C8) and counts `created_at`, the same instant the list sends as `registeredAt` (C5). The tag is a `<span className="badge badge-new">` placed after the existing name link in the Name cell (C2): a visible "New" marked aria-hidden plus "New patient" in the existing `.sr-only` class (C18), which reads reliably across screen readers where an aria-label on a plain span does not. `styles.css` gains one `.badge-new` rule in the teal accent tint (A-01, C17) next to the status badge rules (C14, C16).

Trade-offs: today comes from the browser clock (A-02), so there is no API change but a client with a wrong clock shifts the window; the teal tint is the app accent, close to the green Active badge for some colour-blind users, so the word "New" carries the meaning. The class name `badge-new` follows the existing `badge-<name>` pattern (C15).

Regression partitions for criterion 6 of the ticket: rows with the tag and rows without it, on the first page and later pages, with and without search or status filter, with a total of one and a total above one. AC-13 to AC-19 cover them, each against the behaviour read from the product code.

## Components
- CO-1 PatientsPage Name cell with New tag — changed; serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-17, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-13, AC-14, AC-15, AC-16, AC-17, AC-18, AC-19.
- CO-2 badge-new colour rule in web/src/styles.css — changed; serves REQ-7, AC-8.
- CO-3 Patient list tests in web/src/__tests__/PatientsPage.test.tsx — changed; serves REQ-10, REQ-16, AC-12, AC-20.
- CO-4 Date helpers todayIn and addDaysTo in web/src/lib/format.ts — existing; serves REQ-3, REQ-4, REQ-17, AC-1, AC-2, AC-3, AC-4, AC-5.
- CO-5 Patient list route in api/src/routes/patients.ts — existing; serves REQ-10, AC-12.

Endpoints:
- EP-1 GET /api/patients — existing (component CO-5; serves REQ-10, AC-12). Fields: none new or changed; the page reads the existing `registeredAt`.
