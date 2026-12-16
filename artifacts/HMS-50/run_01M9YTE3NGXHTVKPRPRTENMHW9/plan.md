---
schema: change-plan.v1
run_id: run_01M9YTE3NGXHTVKPRPRTENMHW9
step: plan
attempt: 2
skill: change-plan@1.2.0
inputs:
  - path: artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md
    sha256: a50cd5f8d7d594072c00adb2e36341aeaaf34e2a11541133a248eeac5c0e7c3b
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
    text: "The patient list type in the web app already carries `registeredAt` for every patient."
    cites: ["sample-system:web/src/api/types.ts#L86"]
  - id: C2
    text: "The API fills registeredAt from the row's created_at as a UTC ISO instant via `toISOString`."
    cites: ["sample-system:api/src/repositories/patientRepo.ts#L96"]
  - id: C3
    text: "The patient list endpoint already exists in `api/src/routes/patients.ts`."
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients"]
  - id: C4
    text: "The patient list page is the PatientsPage component in `web/src/pages/PatientsPage.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]
  - id: C5
    text: "Today the Name cell holds only a link to the patient page whose text is `p.fullName`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L73"]
  - id: C6
    text: "Status badges get the class `badge` plus a per-status class built from the lower-cased status."
    cites: ["sample-system:web/src/components/StatusBadge.tsx#L6"]
  - id: C7
    text: "styles.css defines the status badge colours, the last of them `.badge-inactive`, next to an amber badge-warning."
    cites: ["sample-system:web/src/styles.css#L75-L81"]
  - id: C8
    text: "styles.css already has a visually hidden `.sr-only` class for screen-reader-only text."
    cites: ["sample-system:web/src/styles.css#L36"]
  - id: C9
    text: "Without settings the web app's hospital zone defaults to `Asia/Kolkata`."
    cites: ["sample-system:web/src/hooks/useSettings.tsx#L4"]
  - id: C10
    text: "PatientsPage already falls back to `Asia/Kolkata` when the settings zone is missing or invalid."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L14"]
  - id: C11
    text: "The web helper `todayIn` returns the YYYY-MM-DD date of an instant in a given time zone."
    cites: ["sample-system:web/src/lib/format.ts#L32"]
  - id: C12
    text: "The Dashboard has a `Total patients` tile and no Active patients tile with a recent-registrations line."
    cites: ["sample-system:web/src/pages/DashboardPage.tsx#L41", "runs/run_01M9YTE3NGXHTVKPRPRTENMHW9/ide-answers.md#a-01"]
  - id: C13
    text: "The Period rule counts whole hospital-local days ending today, one of them `Last 7 days`."
    cites: ["context/glossary.md#period"]
  - id: C14
    text: "The hospital time zone is `Asia/Kolkata`."
    cites: ["context/intent-baseline.md#constraints"]
  - id: C15
    text: "The patient list has seven column headers, the last one `Next appointment`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L60-L66"]
  - id: C16
    text: "Existing patient list test fixtures are registered on `2026-10-01T04:30:00Z`."
    cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
  - id: C17
    text: "The patient list tests live in `web/src/__tests__/PatientsPage.test.tsx`."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
resolves:
  - id: F-1
    how: "AC-14 now expects the search request to carry page=1, as the unchanged code sends."
  - id: F-2
    how: "AC-13 now lists the untagged patient before the tagged one, so moving new patients to the top fails it."
  - id: F-3
    how: "REQ-11 now covers columns only; sort order, search, status filter, count and paging are REQ-13 to REQ-17."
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
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L23-L24"]
  - id: REQ-2
    title: Tag is not part of the name link
    type: functional
    status: known
    statement: "The name stays a link to the patient page; the tag is `not part of the link`."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L24-L25"]
  - id: REQ-3
    title: The 7-day window
    type: functional
    status: known
    statement: "A patient is in the window when their registration date, in the hospital time zone, is `today or one of the 6 days before`; the rule is taken from the ticket itself, since the Dashboard tile it names is not in the code."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L26-L27", "context/intent-baseline.md#constraints", "runs/run_01M9YTE3NGXHTVKPRPRTENMHW9/ide-answers.md#a-01"]
  - id: REQ-4
    title: The hospital's day counts near midnight
    type: functional
    status: known
    statement: "Near midnight the hospital's day counts for both the registration date and today, `not the browser's or the UTC day`."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L27-L28"]
  - id: REQ-5
    title: No tag before the window
    type: functional
    status: known
    statement: "Patients registered `before that window` show no tag."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L30"]
  - id: REQ-6
    title: Active and Inactive alike
    type: functional
    status: known
    statement: "`Active and Inactive` patients are treated the same by the tag rule."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L30"]
  - id: REQ-7
    title: Badge style with its own colour
    type: non-functional
    status: known
    statement: "The tag uses the existing `badge` style plus a new blue `badge-new` class whose colour differs from every status badge."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L32", "runs/run_01M9YTE3NGXHTVKPRPRTENMHW9/ide-answers.md#a-02"]
  - id: REQ-8
    title: Accessible text
    type: non-functional
    status: known
    statement: "The tag has the accessible text `New patient`, so a screen reader does not read only \"New\"."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L32-L33"]
  - id: REQ-9
    title: Every page and any filter
    type: functional
    status: known
    statement: "The tag shows on `every page` of the list and with any search or status filter, since it depends only on each patient's registration date."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L34-L35"]
  - id: REQ-10
    title: Files that change
    type: constraint
    status: known
    statement: "Only `web/src/pages/PatientsPage.tsx` and web/src/styles.css change, plus the patient list test; no API or database change is made."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L36-L37"]
  - id: REQ-11
    title: Columns unchanged
    type: constraint
    status: known
    statement: "The `columns` of the patient list are unchanged: no column is added, removed or reordered."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L60-L66"]
  - id: REQ-12
    title: Existing tests pass unchanged
    type: constraint
    status: known
    statement: "The `existing patient list tests pass unchanged`."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L38"]
  - id: REQ-13
    title: Sort order unchanged
    type: constraint
    status: known
    statement: "The `sort order` of the patient list is unchanged: rows keep the order of the list response."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L70"]
  - id: REQ-14
    title: Search unchanged
    type: constraint
    status: known
    statement: "The `search` of the patient list is unchanged."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L41-L42"]
  - id: REQ-15
    title: Status filter unchanged
    type: constraint
    status: known
    statement: "The status `filters` of the patient list are unchanged."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L43-L46"]
  - id: REQ-16
    title: Count unchanged
    type: constraint
    status: known
    statement: "The `count` line of the patient list is unchanged."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L54-L56"]
  - id: REQ-17
    title: Paging unchanged
    type: constraint
    status: known
    statement: "The `paging` of the patient list is unchanged."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L38", "sample-system:web/src/pages/PatientsPage.tsx#L90"]
unknowns: []
questions: []
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
  - {term: Dashboard, found: true}
  - {term: Tile, found: true}
  - {term: Period, found: true}
  - term: New patient (tag)
    found: false
    definition: "A patient whose registration date, in the hospital time zone, is today or one of the 6 days before; marked on the patient list with a New tag (HMS-50)."
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-3, REQ-4]
    text: "Given the clock at 2026-12-15T20:30:00Z (Asia/Kolkata = UTC+05:30, so 02:00 local on 16 Dec 2026: local today is 16 Dec while the UTC date is 15 Dec) and a patient registered at 2026-12-09T18:40:00Z (00:10 local on 10 Dec, the first day of the window; its UTC date is 9 Dec), when the patient list renders, then that patient's Name cell shows the New tag right after the name link."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L26-L29", "context/intent-baseline.md#constraints"]
  - id: AC-2
    reqs: [REQ-3, REQ-4, REQ-5]
    text: "Given the clock at 2026-12-15T20:30:00Z (02:00 local on 16 Dec 2026) and an Active patient registered at 2026-12-09T18:20:00Z (23:50 local on 9 Dec, the day before the window, the most recent registration that must stay untagged), when the patient list renders, then that patient's Name cell shows no New tag (a window built on the UTC today of 15 Dec would wrongly tag it)."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L26-L30", "context/intent-baseline.md#constraints"]
  - id: AC-3
    reqs: [REQ-1, REQ-3, REQ-4]
    text: "Given the clock at 2026-12-15T20:30:00Z (02:00 local on 16 Dec 2026) and a patient registered at 2026-12-15T19:30:00Z (01:00 local on 16 Dec, today; its UTC date is 15 Dec), when the patient list renders, then that patient's Name cell shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L26-L28"]
  - id: AC-4
    reqs: [REQ-6, REQ-1]
    text: "Given the clock at 2026-12-15T20:30:00Z and an Inactive patient registered at 2026-12-09T18:40:00Z (00:10 local on 10 Dec), when the patient list renders, then the Name cell shows the New tag and the Status cell still shows the Inactive status badge."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L30", "sample-system:web/src/pages/PatientsPage.tsx#L77"]
  - id: AC-5
    reqs: [REQ-6, REQ-5]
    text: "Given the clock at 2026-12-15T20:30:00Z and an Inactive patient registered at 2026-12-09T18:20:00Z (23:50 local on 9 Dec), when the patient list renders, then the Name cell shows no New tag."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L30"]
  - id: AC-6
    reqs: [REQ-2]
    text: "Given the clock at 2026-12-15T20:30:00Z and a patient with id 3 registered at 2026-12-09T18:40:00Z, when the patient list renders, then the Name cell's link points to /patients/3, the link text is exactly the patient's full name, and the New tag is a sibling after the link, not inside it."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L24-L25", "context/generated/api-inventory.json#ui:/patients/:id", "sample-system:web/src/pages/PatientsPage.tsx#L73"]
  - id: AC-7
    reqs: [REQ-8]
    text: "Given a tagged patient as in AC-1, when the patient list renders, then the tag's visible text New is hidden from screen readers (aria-hidden) and the tag holds the text \"New patient\" in an sr-only span, so a screen reader reads the full name followed by \"New patient\"."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L32-L33", "sample-system:web/src/styles.css#L36"]
  - id: AC-8
    reqs: [REQ-7]
    text: "Given a tagged Active patient as in AC-1, when the patient list renders, then the tag element has the classes badge and badge-new and neither badge-active nor badge-inactive, and web/src/styles.css defines .badge-new with a background and text colour that match none of the .badge-active, .badge-scheduled, .badge-completed, .badge-cancelled, .badge-no_show or .badge-inactive rules."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L32", "sample-system:web/src/styles.css#L75-L81", "runs/run_01M9YTE3NGXHTVKPRPRTENMHW9/ide-answers.md#a-02"]
  - id: AC-9
    reqs: [REQ-9]
    text: "Given the clock at 2026-12-15T20:30:00Z, the URL /patients?page=2 and a response for page 2 that holds a patient registered at 2026-12-09T18:40:00Z, when the patient list renders, then that patient's Name cell shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L34-L35"]
  - id: AC-10
    reqs: [REQ-9]
    text: "Given the clock at 2026-12-15T20:30:00Z, the URL /patients?q=Test&status=INACTIVE and a response that holds an Inactive patient registered at 2026-12-09T18:40:00Z, when the patient list renders, then that patient's Name cell shows the New tag."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L34-L35", "sample-system:web/src/pages/PatientsPage.tsx#L24"]
  - id: AC-11
    reqs: [REQ-10]
    text: "Given the HMS-50 change, when its diff is listed, then it touches only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, and no file under api/ or db/."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L36-L37"]
  - id: AC-12
    reqs: [REQ-11]
    text: "Given a response with a tagged patient, when the patient list renders, then the header row still has the columns Code, Name, Age, Gender, Phone, Status and Next appointment in that order, and no new column."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L60-L66"]
  - id: AC-13
    reqs: [REQ-13]
    text: "Given the clock at 2026-12-15T20:30:00Z and a response whose items come in the order P-000001 (registered 2026-10-01T04:30:00Z, untagged) then P-000003 (registered 2026-12-09T18:40:00Z, tagged), when the patient list renders, then the rows appear in that same order, P-000001 first, as the page renders the response items in order (moving new patients to the top would fail this)."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L70", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L7"]
  - id: AC-14
    reqs: [REQ-14]
    text: "Given the patient list at /patients?page=2, when the user types Test Patient 003 into the Search by name, code or phone box, then the URL drops its page parameter and the next list request carries q=Test Patient 003 and page=1 (the page value defaults to 1 and query() sends every non-empty value), as before the change."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L24", "sample-system:web/src/pages/PatientsPage.tsx#L30", "sample-system:web/src/pages/PatientsPage.tsx#L41-L42", "sample-system:web/src/api/client.ts#L42"]
  - id: AC-15
    reqs: [REQ-15]
    text: "Given the patient list, when the user picks Inactive in the Status filter, then the next list request carries status=INACTIVE, as before the change."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L43-L46"]
  - id: AC-16
    reqs: [REQ-16]
    text: "Given a response with total 12 and two rows, one of them tagged, when the patient list renders, then the count line reads 12 patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54-L56", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L62-L66"]
  - id: AC-17
    reqs: [REQ-17]
    text: "Given a response with page 1, page_size 20 and total 21 (one past a full page, per the lists convention) that holds a tagged patient, when the patient list renders, then Pagination receives page 1, page size 20 and total 21 from the response, as before the change."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L90", "context/conventions.md#lists"]
  - id: AC-18
    reqs: [REQ-12]
    text: "Given the existing tests in web/src/__tests__/PatientsPage.test.tsx, when the web test suite runs after the change, then each of them passes without any edit to its code or fixtures."
    cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L38", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L25-L105"]
components:
  - id: CO-1
    name: PatientsPage New tag
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-16, AC-17]
    trade_off: "The day is worked out in the browser from registeredAt, the settings zone and the browser clock (no API change allowed); a wrong browser clock shifts the window, a cost the ticket's file limit accepts."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage", "sample-system:web/src/lib/format.ts#L32", "runs/run_01M9YTE3NGXHTVKPRPRTENMHW9/ide-answers.md#a-01"]
  - id: CO-2
    name: badge-new style
    module: module:sample-system:web
    change: changed
    serves: [REQ-7, REQ-10, AC-8, AC-11]
    trade_off: "A new class in the existing pastel badge style (background #e8f0fe, text #1a4fa0, the blue offered in Q-02) instead of reusing badge-warning, so the tag does not read as a warning."
    cites: ["sample-system:web/src/styles.css#L75", "runs/run_01M9YTE3NGXHTVKPRPRTENMHW9/ide-answers.md#a-02"]
  - id: CO-3
    name: Patient list tests for the New tag
    module: module:sample-system:web
    change: changed
    serves: [REQ-10, REQ-12, AC-11, AC-18]
    trade_off: "New tests are added in their own describe block with a fixed system clock; existing tests and fixtures stay untouched."
    cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:renderWith"]
endpoints:
  - id: EP-1
    method: GET
    path: /api/patients
    change: existing
    component: CO-1
    serves: [REQ-1, REQ-3, AC-1, AC-2, AC-3]
    trade_off: "Unchanged; CO-1 only reads the existing registeredAt field."
    fields:
      - name: registeredAt
        type: string
        nullable: false
        format: "UTC ISO-8601 instant from Date.toISOString(), YYYY-MM-DDTHH:mm:ss.sssZ"
        example: "2026-12-09T18:40:00.000Z"
        status: known
    cites: ["context/generated/api-inventory.json#http:GET:/api/patients", "sample-system:api/src/repositories/patientRepo.ts#L96"]
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Use ticket's rule (proposed default)"
    decides: [REQ-3, CO-1, C12]
    mismatch:
      text: "The ticket says the Dashboard tile \"Active patients\" already shows \"+N registered in the last 7 days\" (insights.newPatients7d); the code has a \"Total patients\" tile and no insights. The user decided to build the tag on the ticket's own window rule and leave the Dashboard unchanged."
      cites: ["artifacts/HMS-50/run_01M9YTE3NGXHTVKPRPRTENMHW9/ticket.md#L17-L18", "sample-system:web/src/pages/DashboardPage.tsx#L41"]
  - id: A-02
    kind: question
    about: Q-02
    answer: "New blue badge-new (proposed default)"
    decides: [REQ-7, AC-8, CO-2]
---
# Change plan: HMS-50

## Summary
HMS-50 asks for a small "New" tag after the name of every patient on the patient list who registered
in the last 7 days, counted as whole hospital-local days (today and the 6 days before), so front-desk
staff can spot first-time patients. The change is web-only: the list response already carries
`registeredAt`, and only `PatientsPage.tsx`, `styles.css` and the patient list test may change. The
main risk is the day boundary: an instant just after local midnight has an earlier UTC date, so a
UTC-based or browser-zone window tags the wrong patients. A second risk was the ticket's reference to
a Dashboard tile ("Active patients", `insights.newPatients7d`) that does not exist in the code; the
user decided to use the ticket's own window rule (A-01).

## Requirements
- REQ-1 New tag after the name (known): a patient registered in the last 7 days shows a small "New" tag right after their name in the Name column.
- REQ-2 Tag is not part of the name link (known): the name stays a link to the patient page; the tag sits outside the link.
- REQ-3 The 7-day window (known): the registration date in the hospital time zone is today or one of the 6 days before; rule taken from the ticket, not from the missing Dashboard tile (A-01).
- REQ-4 The hospital's day counts near midnight (known): both "today" and the registration date use the hospital's day, not the browser's or the UTC day.
- REQ-5 No tag before the window (known): patients registered before the window show no tag.
- REQ-6 Active and Inactive alike (known): the tag rule ignores the patient's status.
- REQ-7 Badge style with its own colour (known): the existing `badge` style plus a new blue `badge-new` class unlike any status badge (A-02).
- REQ-8 Accessible text (known): the tag's accessible text is "New patient".
- REQ-9 Every page and any filter (known): the tag shows on every page and with any search or status filter.
- REQ-10 Files that change (known): only PatientsPage.tsx and styles.css, plus the patient list test; no API or database change.
- REQ-11 Columns unchanged (known): no column is added, removed or reordered.
- REQ-12 Existing tests pass unchanged (known): the existing patient list tests pass without edits.
- REQ-13 Sort order unchanged (known): rows keep the order of the list response.
- REQ-14 Search unchanged (known): the search box behaves as before.
- REQ-15 Status filter unchanged (known): the Status filter behaves as before.
- REQ-16 Count unchanged (known): the count line still comes from the response total.
- REQ-17 Paging unchanged (known): Pagination still gets page, page size and total from the response.

## Known
- REQ-1, REQ-2: ticket acceptance criterion 1 (L23-L25).
- REQ-3: ticket criterion 2 (L26-L27), hospital zone Asia/Kolkata from the baseline constraints; confirmed by A-01.
- REQ-4: ticket criterion 2 (L27-L28).
- REQ-5, REQ-6: ticket criterion 3 (L30).
- REQ-7: ticket criterion 4 (L32); colour decided by A-02.
- REQ-8: ticket criterion 4 (L32-L33).
- REQ-9: ticket criterion 5 (L34-L35).
- REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17: ticket criterion 6 (L36-L38), each checked against the PatientsPage line that shows today's behaviour.

## Assumed
None.

## Unknown
None.

## Open questions
No question is open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): the ticket names a Dashboard tile "Active patients" with "+N registered in the last 7 days" (`insights.newPatients7d`) that the code does not have; how should the plan go? Answer: "Use ticket's rule (proposed default)". Decides REQ-3, CO-1, C12. Mismatch: the ticket says the tile and `insights.newPatients7d` exist; the code has only a "Total patients" tile (DashboardPage.tsx L41). The user decided to build the tag on the ticket's own window and leave the Dashboard unchanged.
- A-02 (Q-02, answered by eng-3fd6): which colour should the tag use, given the status badge colours in styles.css? Answer: "New blue badge-new (proposed default)". Decides REQ-7, AC-8, CO-2. No mismatch.

Glossary follow-ups:
- New patient (tag): a patient whose registration date, in the hospital time zone, is today or one of the 6 days before; marked on the patient list with a New tag (HMS-50). For the context owner to add.

## Out of scope
- The Dashboard tile "Active patients" and its "+N registered in the last 7 days" line (UX-1, `insights.newPatients7d`): the ticket presents it as existing, but it is not in the code; per A-01 this change does not add it.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3, REQ-4): Given the clock at 2026-12-15T20:30:00Z (Asia/Kolkata = UTC+05:30, so 02:00 local on 16 Dec 2026: local today is 16 Dec while the UTC date is 15 Dec) and a patient registered at 2026-12-09T18:40:00Z (00:10 local on 10 Dec, the first day of the window; its UTC date is 9 Dec), when the patient list renders, then that patient's Name cell shows the New tag right after the name link.
- AC-2 (REQ-3, REQ-4, REQ-5): Given the clock at 2026-12-15T20:30:00Z (02:00 local on 16 Dec 2026) and an Active patient registered at 2026-12-09T18:20:00Z (23:50 local on 9 Dec, the day before the window, the most recent registration that must stay untagged), when the patient list renders, then that patient's Name cell shows no New tag (a window built on the UTC today of 15 Dec would wrongly tag it).
- AC-3 (REQ-1, REQ-3, REQ-4): Given the clock at 2026-12-15T20:30:00Z (02:00 local on 16 Dec 2026) and a patient registered at 2026-12-15T19:30:00Z (01:00 local on 16 Dec, today; its UTC date is 15 Dec), when the patient list renders, then that patient's Name cell shows the New tag.
- AC-4 (REQ-6, REQ-1): Given the clock at 2026-12-15T20:30:00Z and an Inactive patient registered at 2026-12-09T18:40:00Z (00:10 local on 10 Dec), when the patient list renders, then the Name cell shows the New tag and the Status cell still shows the Inactive status badge.
- AC-5 (REQ-6, REQ-5): Given the clock at 2026-12-15T20:30:00Z and an Inactive patient registered at 2026-12-09T18:20:00Z (23:50 local on 9 Dec), when the patient list renders, then the Name cell shows no New tag.
- AC-6 (REQ-2): Given the clock at 2026-12-15T20:30:00Z and a patient with id 3 registered at 2026-12-09T18:40:00Z, when the patient list renders, then the Name cell's link points to /patients/3, the link text is exactly the patient's full name, and the New tag is a sibling after the link, not inside it.
- AC-7 (REQ-8): Given a tagged patient as in AC-1, when the patient list renders, then the tag's visible text New is hidden from screen readers (aria-hidden) and the tag holds the text "New patient" in an sr-only span, so a screen reader reads the full name followed by "New patient".
- AC-8 (REQ-7): Given a tagged Active patient as in AC-1, when the patient list renders, then the tag element has the classes badge and badge-new and neither badge-active nor badge-inactive, and web/src/styles.css defines .badge-new with a background and text colour that match none of the .badge-active, .badge-scheduled, .badge-completed, .badge-cancelled, .badge-no_show or .badge-inactive rules.
- AC-9 (REQ-9): Given the clock at 2026-12-15T20:30:00Z, the URL /patients?page=2 and a response for page 2 that holds a patient registered at 2026-12-09T18:40:00Z, when the patient list renders, then that patient's Name cell shows the New tag.
- AC-10 (REQ-9): Given the clock at 2026-12-15T20:30:00Z, the URL /patients?q=Test&status=INACTIVE and a response that holds an Inactive patient registered at 2026-12-09T18:40:00Z, when the patient list renders, then that patient's Name cell shows the New tag.
- AC-11 (REQ-10): Given the HMS-50 change, when its diff is listed, then it touches only web/src/pages/PatientsPage.tsx, web/src/styles.css and web/src/__tests__/PatientsPage.test.tsx, and no file under api/ or db/.
- AC-12 (REQ-11): Given a response with a tagged patient, when the patient list renders, then the header row still has the columns Code, Name, Age, Gender, Phone, Status and Next appointment in that order, and no new column.
- AC-13 (REQ-13): Given the clock at 2026-12-15T20:30:00Z and a response whose items come in the order P-000001 (registered 2026-10-01T04:30:00Z, untagged) then P-000003 (registered 2026-12-09T18:40:00Z, tagged), when the patient list renders, then the rows appear in that same order, P-000001 first, as the page renders the response items in order (moving new patients to the top would fail this).
- AC-14 (REQ-14): Given the patient list at /patients?page=2, when the user types Test Patient 003 into the Search by name, code or phone box, then the URL drops its page parameter and the next list request carries q=Test Patient 003 and page=1 (the page value defaults to 1 and query() sends every non-empty value), as before the change.
- AC-15 (REQ-15): Given the patient list, when the user picks Inactive in the Status filter, then the next list request carries status=INACTIVE, as before the change.
- AC-16 (REQ-16): Given a response with total 12 and two rows, one of them tagged, when the patient list renders, then the count line reads 12 patients.
- AC-17 (REQ-17): Given a response with page 1, page_size 20 and total 21 (one past a full page, per the lists convention) that holds a tagged patient, when the patient list renders, then Pagination receives page 1, page size 20 and total 21 from the response, as before the change.
- AC-18 (REQ-12): Given the existing tests in web/src/__tests__/PatientsPage.test.tsx, when the web test suite runs after the change, then each of them passes without any edit to its code or fixtures.

## Overview
The whole change lives in the web app (module `web`). PatientsPage (CO-1) gains a small helper that
decides whether a patient is new: it takes the hospital zone from `useSettings().timeZone`, falling
back to Asia/Kolkata exactly as the existing `startsAt` helper does (C9, C10). It computes
`today = todayIn(zone, now)` and `day = todayIn(zone, new Date(registeredAt))` with the existing
`todayIn` helper (C11, imported, not changed), takes `from` as today minus 6 calendar days on the
YYYY-MM-DD value, and tags the row when `from <= day <= today`. This is the same rule as the glossary
Period "Last 7 days" and the API's `lastDays` (C13), applied in the browser because no API change is
allowed (REQ-10). The Name cell renders the existing link unchanged, then a sibling
`<span className="badge badge-new">` holding `<span aria-hidden="true">New</span>` and
`<span className="sr-only">New patient</span>`, reusing the existing `.sr-only` class (C8). The
trade-off: sr-only text is announced reliably by screen readers, while `aria-label` on a plain span is
not; the cell's text content gains "NewNew patient", which no existing test reads (the tests find the
name link by its own text and read the last cell, C16).

styles.css (CO-2) gains one `.badge-new` rule in the existing pastel badge style, blue (background
#e8f0fe, text #1a4fa0, as offered in Q-02 and chosen in A-02), unlike the teal, green, red, purple and
grey status badges (C7). The existing `.badge` rule already gives the left margin that separates the
tag from the name.

The tests (CO-3) add a describe block in the existing test file with a fixed system clock (for example
2026-12-15T20:30:00Z) and fixtures registered around local midnight, covering AC-1 to AC-10 and
AC-12 to AC-17. Existing tests and their fixtures (registered 2026-10-01, C16) are not edited, so
AC-18 holds. The unchanged list behaviour splits into six partitions, one REQ and one AC each:
columns (REQ-11, AC-12), sort order (REQ-13, AC-13), search (REQ-14, AC-14), status filter
(REQ-15, AC-15), count (REQ-16, AC-16) and paging (REQ-17, AC-17). All six come from code this
change does not touch (C15).

Review fixes in this attempt:
- F-1: AC-14 now expects the search request to carry page=1, as the unchanged code sends.
- F-2: AC-13 now lists the untagged patient before the tagged one, so moving new patients to the top fails it.
- F-3: REQ-11 now covers columns only; sort order, search, status filter, count and paging are REQ-13 to REQ-17.

Trade-off: "today" comes from the browser clock in the hospital zone, while the API uses the server
clock. A browser clock that is wrong by a day shifts the window; accepted because the ticket allows
no API change.

## Components
- CO-1 PatientsPage New tag (changed, module web, `web/src/pages/PatientsPage.tsx`): serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15, AC-16, AC-17.
- CO-2 badge-new style (changed, module web, `web/src/styles.css`): serves REQ-7, REQ-10, AC-8, AC-11.
- CO-3 Patient list tests for the New tag (changed, module web, `web/src/__tests__/PatientsPage.test.tsx`): serves REQ-10, REQ-12, AC-11, AC-18.

Endpoints:
- EP-1 GET /api/patients — existing (read by CO-1, unchanged); serves REQ-1, REQ-3, AC-1, AC-2, AC-3.
  - registeredAt: string, not nullable, UTC ISO-8601 instant from Date.toISOString() (YYYY-MM-DDTHH:mm:ss.sssZ), example 2026-12-09T18:40:00.000Z, known.
