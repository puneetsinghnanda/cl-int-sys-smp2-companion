---
schema: change-plan.v1
run_id: run_01M9SQMQF8QFFBZT9VMG2MRSZP
step: plan
attempt: 2
skill: change-plan@1.1.0
inputs:
  - path: artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md
    sha256: fb33a3617258518f6aed1987d0eafebb0afd1c7d0cf26af7f854972f306dcb6b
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
resolves:
  - id: F-1
    how: 'AC-18, AC-19 and AC-20 now check the label, count and link of every other tile, for Today and for Last 7 days.'
  - id: F-2
    how: 'AC-15 now names one concrete appointment row and AC-21 covers the empty next list.'
claims:
  - id: C1
    text: 'The Dashboard page is the React component `DashboardPage` in web/src/pages/DashboardPage.tsx.'
    cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage']
  - id: C2
    text: 'The period options and their labels come from the `PERIODS` list in DashboardPage.tsx.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L10']
  - id: C3
    text: 'The label of the 7d period is `Last 7 days`.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L12']
  - id: C4
    text: 'The Completed and Cancelled tiles append the period label looked up with `PERIODS.find`.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L46']
  - id: C5
    text: 'The app already shows Completed status in `#1e6b34` (the Completed badge text colour).'
    cites: ['sample-system:web/src/styles.css#L77']
  - id: C6
    text: 'The app already shows Cancelled status in `#9b1c13` (the Cancelled badge text colour).'
    cites: ['sample-system:web/src/styles.css#L78']
  - id: C7
    text: 'The app already shows No-show status in `#5b2b9b` (the No-show badge text colour).'
    cites: ['sample-system:web/src/styles.css#L79']
  - id: C8
    text: 'The grey `#d5dae1` is the app''s existing border colour variable.'
    cites: ['sample-system:web/src/styles.css#L6']
  - id: C9
    text: 'The web type of the dashboard response already carries completed, cancelled and `noShows` totals.'
    cites: ['sample-system:web/src/api/types.ts#L141']
  - id: C10
    text: 'GET /api/dashboard exists and is served by `api/src/routes/dashboard.ts`; this change does not touch it.'
    cites: ['context/generated/api-inventory.json#http:GET:/api/dashboard']
  - id: C11
    text: 'The tiles render inside one `tiles` container on the Dashboard.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L40']
  - id: C12
    text: 'After the tiles the Dashboard shows the heading `Next appointments`.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L61']
  - id: C13
    text: 'The next appointments are listed by `AppointmentTable` from the response''s next list.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L62']
  - id: C14
    text: 'DashboardPage.tsx already holds a small local component, `Tile`, beside the page component.'
    cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:Tile']
  - id: C15
    text: 'An existing Dashboard test expects the No-shows tile text to be exactly `4No-shows`.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L37']
  - id: C16
    text: 'An existing Dashboard test expects the Cancelled tile to link to `/appointments?status=CANCELLED&from=2026-10-19&to=2026-10-19`.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L24']
  - id: C17
    text: 'The existing Dashboard tests find tiles with `findByRole` on links by accessible name, so a second link named Cancelled or No-shows would break them.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L22']
  - id: C18
    text: 'The web app talks to the API only through `web/src/api/client.ts`.'
    cites: ['context/architecture.md#components']
  - id: C19
    text: 'The tiles read their counts from the one dashboard response, for example `data.totals.completed`.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L47']
  - id: C20
    text: 'The No-shows tile label carries no period label today: `label="No-shows"`.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L56']
  - id: C21
    text: 'The dashboard data is loaded with `useAsync` keyed on the selected period, so one response feeds every part of the page.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L19']
  - id: C22
    text: 'A period is Today, Last 7 days or `Last 30 days`.'
    cites: ['context/glossary.md#period']
  - id: C23
    text: 'In the PRD, `DSH-7` is the period rule, not a No-shows tile.'
    cites: ['sample-system:docs/PRD.md#L175']
  - id: C24
    text: 'The Dashboard already shows a zero count as 0, for example `0No-shows`.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L66']
  - id: C25
    text: 'The ring and its centre carry role="img"; the legend stays outside it (`Ring and centre only`).'
    cites: ['runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-02']
  - id: C27
    text: 'With an empty next list the appointment table shows `No appointments.` instead of a table.'
    cites: ['sample-system:web/src/components/AppointmentTable.tsx#L15']
  - id: C28
    text: 'Each next-appointment row links its code to the appointment page `/appointments/${a.id}`.'
    cites: ['sample-system:web/src/components/AppointmentTable.tsx#L31']
  - id: C26
    text: 'The four existing Dashboard tests live in one `describe` block for PRD 4.4.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L14']
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20]
assumed: []
unknown: []
requirements:
  - id: REQ-1
    title: Outcomes section heading with period label
    type: functional
    status: known
    statement: 'The Dashboard shows a section headed `Appointment outcomes (<period label>)`, using the same period labels as the tiles, for example "Appointment outcomes (Last 7 days)".'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L23-L25', 'sample-system:web/src/pages/DashboardPage.tsx#L10-L14']
  - id: REQ-2
    title: Section position
    type: functional
    status: known
    statement: 'The outcomes section sits below the tiles and above the `Next appointments` heading.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L23', 'sample-system:web/src/pages/DashboardPage.tsx#L61']
  - id: REQ-3
    title: Ring segments and order
    type: functional
    status: known
    statement: 'The section shows a ring (donut) chart with one segment each for Completed, Cancelled and No-shows, in that order `clockwise from the top`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L26-L27']
  - id: REQ-4
    title: Segment share
    type: functional
    status: known
    statement: 'Each segment''s share of the ring is its count divided by the `sum of the three counts`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L27-L28']
  - id: REQ-5
    title: Segment colours
    type: functional
    status: known
    statement: 'The segments use the existing status colours: Completed `#1e6b34`, Cancelled `#9b1c13`, No-shows `#5b2b9b`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L29-L30', 'sample-system:web/src/styles.css#L77-L79']
  - id: REQ-6
    title: Completion rate in the centre
    type: functional
    status: known
    statement: 'When at least one count is above 0, the centre of the ring shows in large text the Completed count divided by the sum of the three counts as a whole percent `rounded half up`, with the word "completed" below it.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L31-L33']
  - id: REQ-7
    title: Legend lines
    type: functional
    status: known
    statement: 'Next to the ring, a legend lists Completed, Cancelled and No-shows, each with a colour swatch, its label, its count and its percent, for example `Completed 9 (60%)`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L34-L35']
  - id: REQ-8
    title: Legend percent rounding
    type: functional
    status: known
    statement: 'Each legend percent is a whole percent rounded half up on its own, the same rule as the centre; the three need not add up to `100`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L35-L36', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-03']
  - id: REQ-9
    title: Legend is not links
    type: functional
    status: known
    statement: 'The legend is plain text, `not links`; the tiles above stay the only links to the lists.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L36-L37']
  - id: REQ-10
    title: Empty period ring
    type: functional
    status: known
    statement: 'When all three counts are 0, the ring is a plain grey ring `#d5dae1`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L38', 'sample-system:web/src/styles.css#L6']
  - id: REQ-11
    title: Empty period centre text
    type: functional
    status: known
    statement: 'When all three counts are 0, the centre shows only `No outcomes yet`, without the word "completed".'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L38-L39', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-04']
  - id: REQ-12
    title: Empty period legend
    type: functional
    status: known
    statement: 'When all three counts are 0, the legend shows each count as `0 (0%)`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L39']
  - id: REQ-13
    title: Period change redraws the section
    type: functional
    status: known
    statement: 'Changing the period redraws the ring, the centre and the legend with the counts for the new period, `together with the tiles`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L40-L41']
  - id: REQ-14
    title: Accessible image and name
    type: non-functional
    status: known
    statement: 'The ring and its centre form one element with `role="img"` whose accessible name states the same numbers, for example "Appointment outcomes, Today: 9 completed (60%), 2 cancelled (13%), 4 no-shows (27%)"; the legend stays outside that element.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L42-L43', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-02']
  - id: REQ-15
    title: Accessible name for an empty period
    type: non-functional
    status: known
    statement: 'When all three counts are 0, the accessible name keeps the same pattern with zeros, for example "Appointment outcomes, Today: 0 completed (0%), 0 cancelled (0%), 0 no-shows (0%)" (`Same pattern, zeros`).'
    cites: ['runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-01', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L42-L43']
  - id: REQ-16
    title: CSS only
    type: constraint
    status: known
    statement: 'The ring is drawn with CSS only; `No chart library` or other package is added.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L44']
  - id: REQ-17
    title: Files that may change
    type: constraint
    status: known
    statement: 'Only `web/src/pages/DashboardPage.tsx` and web/src/styles.css change, plus the Dashboard test; no API or database change is made.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L45-L46']
  - id: REQ-18
    title: Tiles and their links unchanged
    type: non-functional
    status: known
    statement: 'The seven tiles keep their labels, counts and links as today, for example the No-shows tile reads `4No-shows` and the Cancelled tile links to the Cancelled list for the period.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L46', 'sample-system:web/src/pages/DashboardPage.tsx#L41-L59', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L37']
  - id: REQ-19
    title: Next appointments table unchanged
    type: non-functional
    status: known
    statement: 'The `Next appointments` heading and its appointment table stay as today, now after the outcomes section.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L46-L47', 'sample-system:web/src/pages/DashboardPage.tsx#L61-L62', 'sample-system:web/src/components/AppointmentTable.tsx#L15', 'sample-system:web/src/components/AppointmentTable.tsx#L28-L46']
  - id: REQ-20
    title: Existing Dashboard tests pass unchanged
    type: non-functional
    status: known
    statement: 'The existing Dashboard tests pass `unchanged`.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L47', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L14']
unknowns: []
questions: []
glossary:
  - {term: Dashboard, found: true}
  - {term: Period, found: true}
  - {term: Tile, found: true}
  - {term: Completed, found: true}
  - {term: Cancelled, found: true}
  - {term: No-show, found: true}
  - term: Ring chart
    found: false
    definition: 'A donut chart on the Dashboard whose segments show the shares of Completed, Cancelled and No-show appointments in the selected period.'
  - term: Completion rate
    found: false
    definition: 'The Completed count divided by the sum of the Completed, Cancelled and No-show counts for the period, as a whole percent rounded half up.'
acceptance_criteria:
  - id: AC-1
    reqs: [REQ-1, REQ-2]
    text: 'Given the period Today with 9 completed, 2 cancelled and 4 no-shows, when the Dashboard loads, then a section headed "Appointment outcomes (Today)" is shown after the tiles and before the "Next appointments" heading.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L23-L25', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L33']
  - id: AC-2
    reqs: [REQ-3, REQ-4, REQ-5]
    text: 'Given the period Today with 9 completed, 2 cancelled and 4 no-shows (sum 15), when the Dashboard loads, then the ring, clockwise from the top, is Completed in #1e6b34 for the first 9/15 of the ring, then Cancelled in #9b1c13 for the next 2/15, then No-shows in #5b2b9b for the last 4/15.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L26-L30']
  - id: AC-3
    reqs: [REQ-6]
    text: 'Given the period Today with 9 completed, 2 cancelled and 4 no-shows (9/15 = 0.6), when the Dashboard loads, then the centre of the ring shows "60%" in large text with the word "completed" below it.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L31-L33']
  - id: AC-4
    reqs: [REQ-6, REQ-8]
    text: 'Given the period Today with 1 completed, 1 cancelled and 6 no-shows (sum 8, so Completed and Cancelled are each 1/8 = 0.125 of the total, exactly half way between two whole percents), when the Dashboard loads, then the centre shows "13%" and the legend shows "Completed 1 (13%)" and "Cancelled 1 (13%)", each rounded half up on its own.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L32', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L35-L36', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-03']
  - id: AC-5
    reqs: [REQ-7, REQ-8]
    text: 'Given the period Today with 9 completed, 2 cancelled and 4 no-shows (2/15 is about 0.133 and 4/15 about 0.267), when the Dashboard loads, then next to the ring the legend lists, in this order, "Completed 9 (60%)", "Cancelled 2 (13%)" and "No-shows 4 (27%)", each line with a colour swatch in its segment colour.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L34-L36', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-03']
  - id: AC-6
    reqs: [REQ-9]
    text: 'Given the period Today with 9 completed, 2 cancelled and 4 no-shows, when a tester lists the links on the Dashboard, then exactly one link has a name containing "Cancelled" and exactly one has a name containing "No-shows" (the tiles), and no legend line is a link.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L36-L37', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L22']
  - id: AC-7
    reqs: [REQ-10, REQ-11]
    text: 'Given the period Today with 0 completed, 0 cancelled and 0 no-shows, when the Dashboard loads, then the ring is a plain grey ring in #d5dae1 with no coloured segment and the centre shows only "No outcomes yet", with no percent and no word "completed".'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L38-L39', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-04']
  - id: AC-8
    reqs: [REQ-12, REQ-15]
    text: 'Given the period Today with 0 completed, 0 cancelled and 0 no-shows, when the Dashboard loads, then the legend shows "Completed 0 (0%)", "Cancelled 0 (0%)" and "No-shows 0 (0%)", and the role="img" element is named "Appointment outcomes, Today: 0 completed (0%), 0 cancelled (0%), 0 no-shows (0%)".'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L39', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-01']
  - id: AC-9
    reqs: [REQ-4, REQ-6, REQ-10]
    text: 'Given the period Today with 0 completed, 3 cancelled and 0 no-shows, when the Dashboard loads, then the whole ring is Cancelled in #9b1c13 (not grey), the centre shows "0%" with the word "completed" below it (not "No outcomes yet"), and the legend shows "Completed 0 (0%)" and "No-shows 0 (0%)".'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L27-L33', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L38']
  - id: AC-10
    reqs: [REQ-13, REQ-1]
    text: 'Given Today has 9 completed, 2 cancelled, 4 no-shows and Last 7 days has 4 completed, 9 cancelled, 2 no-shows, when the user changes the period to Last 7 days, then the heading reads "Appointment outcomes (Last 7 days)", the centre shows "27%" (4/15), the legend shows "Completed 4 (27%)", "Cancelled 9 (60%)" and "No-shows 2 (13%)", and the Completed tile shows 4.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L40-L41', 'sample-system:web/src/pages/DashboardPage.tsx#L12', 'sample-system:web/src/pages/DashboardPage.tsx#L19']
  - id: AC-11
    reqs: [REQ-14]
    text: 'Given the period Today with 9 completed, 2 cancelled and 4 no-shows, when a tester queries the element with role="img", then its accessible name is "Appointment outcomes, Today: 9 completed (60%), 2 cancelled (13%), 4 no-shows (27%)", it contains the ring and its centre text, and the legend lines are outside it and still readable as text.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L42-L43', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-02']
  - id: AC-12
    reqs: [REQ-16]
    text: 'Given the change is complete, when a reviewer compares web/package.json and the lock file with the base, then no dependency is added and the ring is drawn by rules in web/src/styles.css with no chart library import in DashboardPage.tsx.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L44', 'context/generated/module-map.json#module:sample-system:web']
  - id: AC-13
    reqs: [REQ-17]
    text: 'Given the change is complete, when a reviewer lists the changed files, then they are only web/src/pages/DashboardPage.tsx, web/src/styles.css and web/src/__tests__/DashboardPage.test.tsx, with no file under api/ or db/.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L45-L46']
  - id: AC-14
    reqs: [REQ-18]
    text: 'Given the period Today (today 2026-10-19) with 2 cancelled and 4 no-shows, when the Dashboard loads, then the Cancelled tile shows 2 and links to /appointments?status=CANCELLED&from=2026-10-19&to=2026-10-19, and the No-shows tile text is exactly "4No-shows" and links to /appointments?status=NO_SHOW&from=2026-10-19&to=2026-10-19, as before the change.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L24', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L37-L38', 'sample-system:web/src/pages/DashboardPage.tsx#L50-L59']
  - id: AC-15
    reqs: [REQ-19]
    text: 'Given the dashboard response lists one Scheduled appointment in next with id 1 and code A-000001, when the Dashboard loads, then after the outcomes section the "Next appointments" table shows one row whose Appointment cell links A-000001 to /appointments/1, whose Doctor and Patient cells link the names to their pages, and whose Status cell shows the status badge, as before the change.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L61-L62', 'sample-system:web/src/components/AppointmentTable.tsx#L28-L46', 'sample-system:docs/PRD.md#L121', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L46-L47']
  - id: AC-16
    reqs: [REQ-20]
    text: 'Given the four existing tests in web/src/__tests__/DashboardPage.test.tsx, when the web test suite runs after the change, then all four pass without any edit to them.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L14', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L47']
  - id: AC-17
    reqs: [REQ-13, REQ-4]
    text: 'Given Today has 9 completed, 2 cancelled, 4 no-shows and Last 7 days has 4 completed, 9 cancelled, 2 no-shows, when the user changes the period to Last 7 days, then the ring is redrawn as Completed for the first 4/15, Cancelled for the next 9/15 and No-shows for the last 2/15.'
    cites: ['artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L40-L41', 'artifacts/HMS-47/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ticket.md#L27-L28']
  - id: AC-18
    reqs: [REQ-18]
    text: 'Given the period Today (today 2026-10-19) with 200 patients, 12 doctors, 31 appointments today and 140 upcoming, when the Dashboard loads, then the tiles show Total patients 200 linking to /patients?status=ACTIVE, Total doctors 12 linking to /doctors?status=ACTIVE, Appointments today 31 linking to /appointments?from=2026-10-19&to=2026-10-19 and Upcoming appointments 140 linking to /appointments?status=SCHEDULED&from=2026-10-19.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L41-L44', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L10', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L26']
  - id: AC-19
    reqs: [REQ-18]
    text: 'Given the period Today (today 2026-10-19) with 9 completed, when the Dashboard loads, then the Completed tile is labelled "Completed (Today)", shows 9 and links to /appointments?status=COMPLETED&from=2026-10-19&to=2026-10-19, as before the change.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L45-L49', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L9-L10']
  - id: AC-20
    reqs: [REQ-18]
    text: 'Given the Last 7 days period runs from 2026-10-13 to 2026-10-19, when the user changes the period to Last 7 days, then the tiles are labelled "Completed (Last 7 days)" and "Cancelled (Last 7 days)", link to the COMPLETED and CANCELLED lists with from=2026-10-13&to=2026-10-19, and the No-shows tile links to /appointments?status=NO_SHOW&from=2026-10-13&to=2026-10-19.'
    cites: ['sample-system:web/src/pages/DashboardPage.tsx#L45-L59', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L42', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L55']
  - id: AC-21
    reqs: [REQ-19]
    text: 'Given the dashboard response has an empty next list, when the Dashboard loads, then under the "Next appointments" heading the page shows "No appointments." and no table, as before the change.'
    cites: ['sample-system:web/src/components/AppointmentTable.tsx#L15', 'sample-system:web/src/__tests__/DashboardPage.test.tsx#L11', 'sample-system:web/src/pages/DashboardPage.tsx#L61-L62']
components:
  - id: CO-1
    name: DashboardPage
    module: module:sample-system:web
    change: changed
    serves: [REQ-1, REQ-2, REQ-9, REQ-13, REQ-17, REQ-18, REQ-19, AC-1, AC-6, AC-10, AC-13, AC-14, AC-15, AC-18, AC-19, AC-20, AC-21]
    trade_off: 'Render the outcomes section from the same data object as the tiles, between the tiles div and the Next appointments heading, so both redraw together; no second fetch.'
    cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage', 'sample-system:web/src/pages/DashboardPage.tsx#L40', 'sample-system:web/src/pages/DashboardPage.tsx#L61']
  - id: CO-2
    name: Outcomes ring (local component in DashboardPage.tsx)
    module: module:sample-system:web
    change: new
    serves: [REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-10, REQ-11, REQ-12, REQ-14, REQ-15, AC-2, AC-3, AC-4, AC-5, AC-7, AC-8, AC-9, AC-11, AC-17]
    trade_off: 'A local function component next to Tile keeps the change inside the two allowed files; it is not reusable elsewhere, which the ticket does not need.'
    cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:Tile', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-01', 'runs/run_01M9SQMQF8QFFBZT9VMG2MRSZP/ide-answers.md#a-02']
  - id: CO-3
    name: Ring and legend styles in web/src/styles.css
    module: module:sample-system:web
    change: changed
    serves: [REQ-3, REQ-5, REQ-10, REQ-16, AC-2, AC-7, AC-12]
    trade_off: 'A CSS conic gradient with a hollow centre draws the ring without a package; segment boundaries are set inline from exact fractions, so a test may need to read them from the element style (implement must confirm the test environment keeps the gradient value).'
    cites: ['sample-system:web/src/styles.css#L86', 'sample-system:web/src/styles.css#L77-L79']
  - id: CO-4
    name: Dashboard tests
    module: module:sample-system:web
    change: changed
    serves: [REQ-20, AC-16]
    trade_off: 'New cases are added below the four existing ones, which stay untouched as the regression guard.'
    cites: ['sample-system:web/src/__tests__/DashboardPage.test.tsx#L14']
endpoints:
  - id: EP-1
    method: GET
    path: /api/dashboard
    change: existing
    component: CO-1
    serves: [REQ-13, REQ-17, AC-10, AC-13]
    trade_off: 'Read only; the counts the ring needs are already in the response, so the API stays as it is.'
    fields:
      - {name: totals.completed, type: integer, nullable: false, format: count of Completed appointments in the period, example: 9, status: known}
      - {name: totals.cancelled, type: integer, nullable: false, format: count of Cancelled appointments in the period, example: 2, status: known}
      - {name: totals.noShows, type: integer, nullable: false, format: count of No-show appointments in the period, example: 4, status: known}
    cites: ['context/generated/api-inventory.json#http:GET:/api/dashboard', 'sample-system:web/src/api/types.ts#L141']
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: 'Same pattern, zeros (proposed default)'
    decides: [REQ-15, AC-8, CO-2]
  - id: A-02
    kind: question
    about: Q-02
    answer: 'Ring and centre only (proposed default)'
    decides: [REQ-14, AC-11, CO-2, C25]
  - id: A-03
    kind: assumption
    about: REQ-8
    answer: 'Yes, confirm'
    decides: [REQ-8, AC-4, AC-5]
  - id: A-04
    kind: assumption
    about: REQ-11
    answer: 'Yes, confirm'
    decides: [REQ-11, AC-7]
---
# Change plan: HMS-47

## Summary
HMS-47 asks for a ring (donut) chart on the Dashboard. It shows how the appointments of the selected period ended: Completed, Cancelled and No-shows. It sits between the tiles and "Next appointments", with the completion rate in the centre and a plain-text legend beside it. The counts already come in the dashboard response (C9), so the change stays in web/src/pages/DashboardPage.tsx, web/src/styles.css and the Dashboard test, with no API or database change (C10). The main risks are rounding at the half-way point (AC-4), the empty period, where the ring must not divide by zero (AC-7, AC-8), and the regression risk to the existing tile tests: they find tiles as links by name, so the legend must not add links (C17, AC-6, AC-14).

## Requirements
- REQ-1 Outcomes section heading with period label (known): the section is headed "Appointment outcomes (<period label>)", using the tiles' period labels.
- REQ-2 Section position (known): below the tiles, above "Next appointments".
- REQ-3 Ring segments and order (known): one segment each for Completed, Cancelled, No-shows, clockwise from the top.
- REQ-4 Segment share (known): each segment's share is its count divided by the sum of the three counts.
- REQ-5 Segment colours (known): Completed #1e6b34, Cancelled #9b1c13, No-shows #5b2b9b.
- REQ-6 Completion rate in the centre (known): Completed over the sum, a whole percent rounded half up, in large text, with "completed" below.
- REQ-7 Legend lines (known): swatch, label, count and percent per outcome, next to the ring.
- REQ-8 Legend percent rounding (known): each percent rounded half up on its own; need not add up to 100.
- REQ-9 Legend is not links (known): plain text only.
- REQ-10 Empty period ring (known): all counts 0 gives a plain grey ring #d5dae1.
- REQ-11 Empty period centre text (known): all counts 0 shows only "No outcomes yet".
- REQ-12 Empty period legend (known): all counts 0 gives "0 (0%)" for each line.
- REQ-13 Period change redraws the section (known): ring, centre and legend follow the new period together with the tiles.
- REQ-14 Accessible image and name (known): ring plus centre have role="img" and a name stating the numbers; the legend is outside it.
- REQ-15 Accessible name for an empty period (known): the same pattern with zeros.
- REQ-16 CSS only (known): no chart library or other package.
- REQ-17 Files that may change (known): only DashboardPage.tsx, styles.css and the Dashboard test; no API or database change.
- REQ-18 Tiles and their links unchanged (known).
- REQ-19 Next appointments table unchanged (known).
- REQ-20 Existing Dashboard tests pass unchanged (known).

## Known
- REQ-1 to REQ-7, REQ-9, REQ-10, REQ-12, REQ-13, REQ-16, REQ-17: stated in the ticket's acceptance criteria 1 to 10. The colours and grey match existing app colours (C5 to C8), and the period labels match the PERIODS list (C2, C3).
- REQ-8: the ticket says each percent is rounded on its own. The user confirmed half up, the same rule as the centre (A-03).
- REQ-11: the ticket gives "No outcomes yet". The user confirmed no "completed" word below it (A-04).
- REQ-14: the ticket asks for role="img" and a name. The user chose the ring and centre only, with the legend outside (A-02).
- REQ-15: the ticket gives no name for an empty period. The user chose the same pattern with zeros (A-01).
- REQ-18 to REQ-20: the ticket requires them unchanged. The current behaviour is read from DashboardPage.tsx lines 41 to 62 and the existing test file (C11 to C17).

## Assumed
None (the user confirmed REQ-8 and REQ-11).

## Unknown
None. (Self-check hint about the Scheduled status: not a gap. The ring shows only the three closed outcomes, using totals.completed, totals.cancelled and totals.noShows from the existing response (C9). Scheduled appointments are not counted in those totals and are not part of this change.)

## Open questions
No question is open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3fd6): accessible name when all counts are 0. Answer "Same pattern, zeros (proposed default)". Decides REQ-15, AC-8, CO-2. No mismatch.
- A-02 (Q-02, answered by eng-3fd6): which element gets role="img". Answer "Ring and centre only (proposed default)". Decides REQ-14, AC-11, CO-2, C25. No mismatch.
- A-03 (REQ-8, answered by eng-3fd6): legend percents rounded half up like the centre. Answer "Yes, confirm". Decides REQ-8, AC-4, AC-5. No mismatch.
- A-04 (REQ-11, answered by eng-3fd6): empty-period centre shows only "No outcomes yet". Answer "Yes, confirm". Decides REQ-11, AC-7. No mismatch.

Glossary follow-ups:
- Ring chart (not in glossary): a donut chart on the Dashboard whose segments show the shares of Completed, Cancelled and No-show appointments in the selected period.
- Completion rate (not in glossary): the Completed count divided by the sum of the Completed, Cancelled and No-show counts for the period, as a whole percent rounded half up.

## Out of scope
- The ring's diameter and thickness, and the centre text's font size: no input gives them. Implement picks them in web/src/styles.css in line with the existing dashboard styles; no criterion tests them.
- The No-shows tile label stays "No-shows" without a period label (C20). The ticket does not ask to change it, and REQ-18 keeps the tiles unchanged.
- The ticket lists DSH-7 among the tiles. In the PRD, DSH-7 is the period rule (C23), and the No-shows tile came from an earlier change. This has no effect on the plan.
- Hover details, animation and click-through from the ring: not asked for. The tiles keep the links (REQ-9).
- Any API, database or period-date logic: the counts and the period come from the existing response (C10, C21).

## Acceptance criteria
- AC-1 (REQ-1, REQ-2): Given the period Today with 9 completed, 2 cancelled and 4 no-shows, when the Dashboard loads, then a section headed "Appointment outcomes (Today)" is shown after the tiles and before the "Next appointments" heading.
- AC-2 (REQ-3, REQ-4, REQ-5): Given the period Today with 9 completed, 2 cancelled and 4 no-shows (sum 15), when the Dashboard loads, then the ring, clockwise from the top, is Completed in #1e6b34 for the first 9/15 of the ring, then Cancelled in #9b1c13 for the next 2/15, then No-shows in #5b2b9b for the last 4/15.
- AC-3 (REQ-6): Given the period Today with 9 completed, 2 cancelled and 4 no-shows (9/15 = 0.6), when the Dashboard loads, then the centre of the ring shows "60%" in large text with the word "completed" below it.
- AC-4 (REQ-6, REQ-8): Given the period Today with 1 completed, 1 cancelled and 6 no-shows (sum 8, so Completed and Cancelled are each 1/8 = 0.125 of the total, exactly half way between two whole percents), when the Dashboard loads, then the centre shows "13%" and the legend shows "Completed 1 (13%)" and "Cancelled 1 (13%)", each rounded half up on its own.
- AC-5 (REQ-7, REQ-8): Given the period Today with 9 completed, 2 cancelled and 4 no-shows (2/15 is about 0.133 and 4/15 about 0.267), when the Dashboard loads, then next to the ring the legend lists, in this order, "Completed 9 (60%)", "Cancelled 2 (13%)" and "No-shows 4 (27%)", each line with a colour swatch in its segment colour.
- AC-6 (REQ-9): Given the period Today with 9 completed, 2 cancelled and 4 no-shows, when a tester lists the links on the Dashboard, then exactly one link has a name containing "Cancelled" and exactly one has a name containing "No-shows" (the tiles), and no legend line is a link.
- AC-7 (REQ-10, REQ-11): Given the period Today with 0 completed, 0 cancelled and 0 no-shows, when the Dashboard loads, then the ring is a plain grey ring in #d5dae1 with no coloured segment and the centre shows only "No outcomes yet", with no percent and no word "completed".
- AC-8 (REQ-12, REQ-15): Given the period Today with 0 completed, 0 cancelled and 0 no-shows, when the Dashboard loads, then the legend shows "Completed 0 (0%)", "Cancelled 0 (0%)" and "No-shows 0 (0%)", and the role="img" element is named "Appointment outcomes, Today: 0 completed (0%), 0 cancelled (0%), 0 no-shows (0%)".
- AC-9 (REQ-4, REQ-6, REQ-10): Given the period Today with 0 completed, 3 cancelled and 0 no-shows, when the Dashboard loads, then the whole ring is Cancelled in #9b1c13 (not grey), the centre shows "0%" with the word "completed" below it (not "No outcomes yet"), and the legend shows "Completed 0 (0%)" and "No-shows 0 (0%)".
- AC-10 (REQ-13, REQ-1): Given Today has 9 completed, 2 cancelled, 4 no-shows and Last 7 days has 4 completed, 9 cancelled, 2 no-shows, when the user changes the period to Last 7 days, then the heading reads "Appointment outcomes (Last 7 days)", the centre shows "27%" (4/15), the legend shows "Completed 4 (27%)", "Cancelled 9 (60%)" and "No-shows 2 (13%)", and the Completed tile shows 4.
- AC-11 (REQ-14): Given the period Today with 9 completed, 2 cancelled and 4 no-shows, when a tester queries the element with role="img", then its accessible name is "Appointment outcomes, Today: 9 completed (60%), 2 cancelled (13%), 4 no-shows (27%)", it contains the ring and its centre text, and the legend lines are outside it and still readable as text.
- AC-12 (REQ-16): Given the change is complete, when a reviewer compares web/package.json and the lock file with the base, then no dependency is added and the ring is drawn by rules in web/src/styles.css with no chart library import in DashboardPage.tsx.
- AC-13 (REQ-17): Given the change is complete, when a reviewer lists the changed files, then they are only web/src/pages/DashboardPage.tsx, web/src/styles.css and web/src/__tests__/DashboardPage.test.tsx, with no file under api/ or db/.
- AC-14 (REQ-18): Given the period Today (today 2026-10-19) with 2 cancelled and 4 no-shows, when the Dashboard loads, then the Cancelled tile shows 2 and links to /appointments?status=CANCELLED&from=2026-10-19&to=2026-10-19, and the No-shows tile text is exactly "4No-shows" and links to /appointments?status=NO_SHOW&from=2026-10-19&to=2026-10-19, as before the change.
- AC-15 (REQ-19): Given the dashboard response lists one Scheduled appointment in next with id 1 and code A-000001, when the Dashboard loads, then after the outcomes section the "Next appointments" table shows one row whose Appointment cell links A-000001 to /appointments/1, whose Doctor and Patient cells link the names to their pages, and whose Status cell shows the status badge, as before the change.
- AC-16 (REQ-20): Given the four existing tests in web/src/__tests__/DashboardPage.test.tsx, when the web test suite runs after the change, then all four pass without any edit to them.
- AC-17 (REQ-13, REQ-4): Given Today has 9 completed, 2 cancelled, 4 no-shows and Last 7 days has 4 completed, 9 cancelled, 2 no-shows, when the user changes the period to Last 7 days, then the ring is redrawn as Completed for the first 4/15, Cancelled for the next 9/15 and No-shows for the last 2/15.
- AC-18 (REQ-18): Given the period Today (today 2026-10-19) with 200 patients, 12 doctors, 31 appointments today and 140 upcoming, when the Dashboard loads, then the tiles show Total patients 200 linking to /patients?status=ACTIVE, Total doctors 12 linking to /doctors?status=ACTIVE, Appointments today 31 linking to /appointments?from=2026-10-19&to=2026-10-19 and Upcoming appointments 140 linking to /appointments?status=SCHEDULED&from=2026-10-19.
- AC-19 (REQ-18): Given the period Today (today 2026-10-19) with 9 completed, when the Dashboard loads, then the Completed tile is labelled "Completed (Today)", shows 9 and links to /appointments?status=COMPLETED&from=2026-10-19&to=2026-10-19, as before the change.
- AC-20 (REQ-18): Given the Last 7 days period runs from 2026-10-13 to 2026-10-19, when the user changes the period to Last 7 days, then the tiles are labelled "Completed (Last 7 days)" and "Cancelled (Last 7 days)", link to the COMPLETED and CANCELLED lists with from=2026-10-13&to=2026-10-19, and the No-shows tile links to /appointments?status=NO_SHOW&from=2026-10-13&to=2026-10-19.
- AC-21 (REQ-19): Given the dashboard response has an empty next list, when the Dashboard loads, then under the "Next appointments" heading the page shows "No appointments." and no table, as before the change.

## Overview
DashboardPage (CO-1) renders a new outcomes section between the tiles container (C11) and the "Next appointments" heading (C12). It uses the same data object that feeds the tiles (C19, C21), so a period change redraws the tiles and the ring in the same render, with no second request (C18).

A small local component (CO-2), placed beside Tile (C14), takes the three counts and the period label. The label comes from the PERIODS list (C2). The component computes total = completed + cancelled + noShows and each percent as round-half-up of count × 100 / total, or 0 when the total is 0. JavaScript Math.round rounds a positive .5 up, which matches A-03, and multiplying before dividing keeps an exact half (1 × 100 / 8) exact.

The ring and its centre form one element with role="img" and the accessible name from REQ-14 and REQ-15. The legend is a plain list outside that element (C25), so screen readers and tests still read each line. Because it is not a link, the existing tile tests that find links by name are unaffected (C17).

Styles (CO-3) draw the ring as a CSS conic gradient that starts at the top and runs clockwise, with a hollow centre. The colours are the existing badge colours (C5 to C7) and the grey is the existing border colour (C8). Segment boundaries come from exact fractions, not from the rounded percents, so the ring stays true to the counts even where the legend percents do not add up to 100.

Trade-offs:
- The local component keeps the change inside the two allowed files, but it cannot be reused elsewhere.
- Boundaries set inline keep the CSS static and the maths in one place, but a test may need to read them from the element style.

The empty period is a separate branch: a grey ring, "No outcomes yet", 0 (0%) legend lines and the zero-pattern name. Completed = 0 with other counts above 0 stays on the normal branch (AC-9).

Regression partitions:
- REQ-18 (tiles):
  - the four tiles without a period: AC-18;
  - the period tiles for Today: AC-14, AC-19;
  - the period tiles after a change to Last 7 days: AC-20.
- REQ-19 (Next appointments):
  - with an upcoming appointment, a table row: AC-15, C28;
  - with none, "No appointments.": AC-21, C27.

Resolved review findings:
- F-1: AC-18, AC-19 and AC-20 now check the label, count and link of every other tile, for Today and for Last 7 days.
- F-2: AC-15 now names one concrete appointment row and AC-21 covers the empty next list.

## Components
- CO-1 DashboardPage (module:sample-system:web), changed: serves REQ-1, REQ-2, REQ-9, REQ-13, REQ-17, REQ-18, REQ-19, AC-1, AC-6, AC-10, AC-13, AC-14, AC-15, AC-18, AC-19, AC-20, AC-21.
- CO-2 Outcomes ring, a local component in DashboardPage.tsx (module:sample-system:web), new: serves REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-10, REQ-11, REQ-12, REQ-14, REQ-15, AC-2, AC-3, AC-4, AC-5, AC-7, AC-8, AC-9, AC-11, AC-17.
- CO-3 Ring and legend styles in web/src/styles.css (module:sample-system:web), changed: serves REQ-3, REQ-5, REQ-10, REQ-16, AC-2, AC-7, AC-12.
- CO-4 Dashboard tests (module:sample-system:web), changed: serves REQ-20, AC-16.

Endpoints:
- EP-1 GET /api/dashboard — existing (component CO-1; serves REQ-13, REQ-17, AC-10, AC-13). Fields read, none changed:
  - totals.completed: integer, not nullable, count of Completed appointments in the period, example 9 (known)
  - totals.cancelled: integer, not nullable, count of Cancelled appointments in the period, example 2 (known)
  - totals.noShows: integer, not nullable, count of No-show appointments in the period, example 4 (known)
