---
schema: change-plan.v1
run_id: run_01M9T4VNN06AB82SPN9JDWEAGA
step: plan
attempt: 2
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md, sha256: 449fa7badabca9b71a5d842ca4a2255bf447ce6ed94bd9f8060de7e84edebf66}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
resolves:
  - {id: F-1, how: "The blue focus ring is now the user's decision (A-06), cited in REQ-2 and AC-2."}
  - {id: F-2, how: "AC-2 now limits the accent to links, primary buttons and the current nav item, and keeps the danger, error and warning colours (A-07)."}
  - {id: F-3, how: "AC-15 now also checks the patients filter row (search input and status select)."}
claims:
  - {id: C1, text: "All web styling lives in one plain CSS file, `web/src/styles.css`.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L17"]}
  - {id: C2, text: "The stylesheet already declares colour tokens in a `:root` block.", cites: ["sample-system:web/src/styles.css#L1"]}
  - {id: C3, text: "The existing teal accent is `#0b6e6e`.", cites: ["sample-system:web/src/styles.css#L7"]}
  - {id: C4, text: "The top bar is `.nav`, painted with the accent colour, and the current link is underlined.", cites: ["sample-system:web/src/styles.css#L27-L30"]}
  - {id: C5, text: "Active and Scheduled share one badge rule, `.badge-active, .badge-scheduled`.", cites: ["sample-system:web/src/styles.css#L76"]}
  - {id: C6, text: "Inactive is already a neutral grey badge, `.badge-inactive`.", cites: ["sample-system:web/src/styles.css#L80"]}
  - {id: C7, text: "An amber warning badge exists as `.badge-warning`.", cites: ["sample-system:web/src/styles.css#L81"]}
  - {id: C8, text: "Raw hex colours are used outside the root token block today, for example `#eef1f4` on table headers.", cites: ["sample-system:web/src/styles.css#L67"]}
  - {id: C9, text: "The focus ring has its own token, `--focus`.", cites: ["sample-system:web/src/styles.css#L12"]}
  - {id: C10, text: "Filter rows share the `.filters` class.", cites: ["sample-system:web/src/styles.css#L59"]}
  - {id: C11, text: "The navigation component is `NavBar`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/NavBar.tsx:NavBar"]}
  - {id: C12, text: "The navigation holds five links in order, the last being `Departments &amp; specializations`.", cites: ["sample-system:web/src/components/NavBar.tsx#L8-L12"]}
  - {id: C13, text: "The page shell is `Layout`, which renders the navigation above the main content.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Layout.tsx:Layout"]}
  - {id: C14, text: "`StatusBadge` gives every status a badge class named after the status.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]}
  - {id: C15, text: "The doctor list's Today count links to that doctor's appointments today (`today_count`).", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L86"]}
  - {id: C16, text: "A test asserts the Today cell is a link (`getByRole('link')`).", cites: ["sample-system:web/src/__tests__/DoctorsPage.test.tsx#L59"]}
  - {id: C17, text: "The doctor list shows Fee via `rupees`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L84"]}
  - {id: C18, text: "The patient list shows Age as `p.age`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L74"]}
  - {id: C19, text: "The patient list shows a plain hyphen when there is no next appointment (`'-'`).", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L83"]}
  - {id: C20, text: "A test asserts the hyphen with `toBe('-')`.", cites: ["sample-system:web/src/__tests__/PatientsPage.test.tsx#L34"]}
  - {id: C21, text: "The Settings table shows the doctor count as `doctorCount`.", cites: ["sample-system:web/src/pages/SettingsPage.tsx#L61"]}
  - {id: C22, text: "The doctor page's Next 7 days table shows `n.booked` and free counts.", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L119"]}
  - {id: C23, text: "Appointment tables link the doctor and patient names (`a.doctor.fullName`).", cites: ["sample-system:web/src/components/AppointmentTable.tsx#L37"]}
  - {id: C24, text: "The appointments filter uses browser date inputs (`type=\"date\"`).", cites: ["sample-system:web/src/pages/AppointmentsPage.tsx#L36"]}
  - {id: C25, text: "The web app is one workspace module, `web`.", cites: ["context/generated/module-map.json#module:sample-system:web"]}
  - {id: C26, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C27, text: "The patients page shows the full search placeholder `Search name, P-000001 or phone`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L41"]}
  - {id: C28, text: "The Delete button uses the red danger colour via `button.danger`.", cites: ["sample-system:web/src/styles.css#L43"]}
  - {id: C29, text: "The patients list has its own filter row with a search input and a status select (`role=\"search\"`).", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L40"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: "Design tokens", type: constraint, status: known, statement: "`styles.css` defines shared tokens in `:root`: a system font stack, a type scale of 4 to 5 sizes, spacing on a 4/8 px scale and an 8 to 10 px corner radius.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L24-L26"]}
  - {id: REQ-2, title: "Neutral colours, one accent", type: constraint, status: known, statement: "Page and surface colours are neutral and the existing teal is the only accent for links, primary buttons and the current navigation item; the blue focus ring and the danger, error and warning colours stay as they are.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L25-L26", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-06", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-07"]}
  - {id: REQ-3, title: "Borders instead of shadows", type: constraint, status: known, statement: "Surfaces are separated by borders, not shadows.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L26"]}
  - {id: REQ-4, title: "Every screen uses the tokens", type: constraint, status: known, statement: "Every screen uses the tokens: raw colour values appear only in the `:root` token block of styles.css, and no component sets inline colours.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L24", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-05"]}
  - {id: REQ-5, title: "Left sidebar navigation", type: functional, status: known, statement: "Navigation is a left sidebar with the same five links in the same order, each with an inline SVG icon.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L27-L28"]}
  - {id: REQ-6, title: "Current page marker", type: functional, status: known, statement: "The current page's link is shown with a tinted background instead of an underline.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L28-L29"]}
  - {id: REQ-7, title: "Narrow screens", type: functional, status: known, statement: "On screens narrower than 768 px the sidebar stacks above the content.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L29"]}
  - {id: REQ-8, title: "Record links in tables", type: functional, status: known, statement: "In list tables the record's code or name is the record link; the other link cells (Today count, Next appointment, Doctor and Patient columns, No-shows, dates and slots) stay links, unchanged.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L30-L31", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01"]}
  - {id: REQ-9, title: "Table look", type: functional, status: known, statement: "In every list table, the Settings table included, header labels are muted and rows have a divider and a hover state.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L31-L32", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-04"]}
  - {id: REQ-10, title: "Numeric columns", type: functional, status: known, statement: "All numeric columns (Fee, Today, Age, Doctors, Booked, Free) are right-aligned with tabular digits.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L32", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-03"]}
  - {id: REQ-11, title: "Empty cells", type: functional, status: known, statement: "Empty cells show a muted \"—\".", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L32-L33"]}
  - {id: REQ-12, title: "One badge style", type: functional, status: known, statement: "All statuses use one badge style: a tinted background, text of the same hue with contrast of at least 4.5:1, and a small dot.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L34-L35"]}
  - {id: REQ-13, title: "Active neutral, Inactive amber", type: functional, status: known, statement: "Active is shown in a neutral colour and Inactive in the amber warning hue, so other statuses stand out.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L35-L36", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-02"]}
  - {id: REQ-14, title: "Filter control height", type: functional, status: known, statement: "Filter rows use one control height of 40 px.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L37"]}
  - {id: REQ-15, title: "Styled filter controls", type: functional, status: known, statement: "Selects and date inputs are styled instead of the browser defaults, and placeholders are not cut off.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L37-L38"]}
  - {id: REQ-16, title: "No behaviour change", type: constraint, status: known, statement: "No route, behaviour, API or data changes.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L39"]}
  - {id: REQ-17, title: "No dependency change", type: constraint, status: known, statement: "No library, UI kit, icon pack or web font is added; web/package.json and package-lock.json are unchanged.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L21", "artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L39-L40"]}
  - {id: REQ-18, title: "Existing tests pass", type: constraint, status: known, statement: "Existing tests pass, changed only where visible text or classes changed.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L40-L41"]}
unknowns: []
questions: []
glossary:
  - {term: "Design token", found: false, definition: "A named CSS custom property in the :root block of web/src/styles.css (colour, font, size, spacing or radius) that every rule uses instead of a raw value."}
  - {term: "Status badge", found: false, definition: "The small pill that StatusBadge renders for an appointment status (Scheduled, Completed, Cancelled, No-show) or a record status (Active, Inactive)."}
  - {term: "Filter row", found: false, definition: "The row of search, select and date controls above a list (the .filters form) that narrows the list through URL parameters."}
  - {term: "Inactive", found: true}
  - {term: "Dashboard", found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1], text: "Given web/src/styles.css, when its :root block is read, then it defines a font-family token holding a system font stack, 4 or 5 font-size tokens, spacing tokens that each sit on the 4/8 px scale and a radius token between 8 and 10 px, and the rules use these tokens for font, size, padding, gap and border-radius.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L24-L26"]}
  - {id: AC-2, reqs: [REQ-2], text: "Given the colour tokens in :root, when links, primary buttons, the danger (Delete) button, an error banner, a warning and a focused control are rendered, then links, primary buttons and the current navigation item take their colour from the single accent token, whose value stays the existing teal #0b6e6e; the danger button and error banner stay red, the warning stays amber, the focus ring stays blue (#1a73e8), and the page and surface tokens are neutral (grey or white).", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L25-L26", "sample-system:web/src/styles.css#L7", "sample-system:web/src/styles.css#L12", "sample-system:web/src/styles.css#L43", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-06", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-07"]}
  - {id: AC-3, reqs: [REQ-3], text: "Given styles.css after the change, when it is searched for box-shadow, then no rule sets a shadow other than none, and tables, tiles, panels and the sidebar are outlined with the border token.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L26"]}
  - {id: AC-4, reqs: [REQ-4], text: "Given styles.css and the .tsx files under web/src, when every colour literal (hex, rgb or hsl) is located, then each one is inside the :root block of styles.css and no component sets an inline color or background; today the header rule with #eef1f4 outside :root fails this.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-05", "sample-system:web/src/styles.css#L67"]}
  - {id: AC-5, reqs: [REQ-5], text: "Given any page in a viewport 768 px wide or wider, when it renders, then a sidebar on the left of the content holds exactly five links in this order: Dashboard, Appointments, Patients, Doctors, Departments & specializations, and each link starts with an inline svg element hidden from assistive technology, so its accessible name is unchanged.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L27-L28", "sample-system:web/src/components/NavBar.tsx#L8-L12"]}
  - {id: AC-6, reqs: [REQ-6], text: "Given the user is on /patients, when the sidebar renders, then the Patients link has a tinted background and no underline, and the Dashboard link (route /) has neither, because it matches only the exact path.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L28-L29", "sample-system:web/src/components/NavBar.tsx#L8"]}
  - {id: AC-7, reqs: [REQ-7], text: "Given a viewport one pixel narrower than 768 px, when any page renders, then the sidebar sits above the main content at full width with the content below it; at exactly 768 px it is back on the left (AC-5).", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L29"]}
  - {id: AC-8, reqs: [REQ-8], text: "Given the doctors list and an appointment table, when a row renders, then the doctor's Name and the appointment's code are links to their records as before, the doctor's Code is plain text, and the Today count and the Doctor and Patient name cells are still links with the same targets and look as before the change.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01", "sample-system:web/src/pages/DoctorsPage.tsx#L86", "sample-system:web/src/components/AppointmentTable.tsx#L37"]}
  - {id: AC-9, reqs: [REQ-9], text: "Given each list table (appointments, patients, doctors, dashboard, doctor and patient pages and Settings), when it renders, then header labels use the muted text token, every body row has a bottom divider in the border token, and hovering a row changes its background.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L30-L32", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-04"]}
  - {id: AC-10, reqs: [REQ-10], text: "Given the doctors list, the patients list, the Settings table and the doctor page's Next 7 days table, when they render, then the Fee, Today, Age, Doctors, Booked and Free cells and their headers are right-aligned with tabular digits, while Name, Code and Specialization stay left-aligned.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-03", "sample-system:web/src/pages/DoctorsPage.tsx#L84"]}
  - {id: AC-11, reqs: [REQ-11], text: "Given a patient with no next appointment, when the patients list renders, then the Next appointment cell shows \"—\" in the muted colour and no longer the hyphen \"-\".", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L32-L33", "sample-system:web/src/pages/PatientsPage.tsx#L83"]}
  - {id: AC-12, reqs: [REQ-11, REQ-8], text: "Given a patient with a next appointment, when the patients list renders, then the Next appointment cell is still a link showing the start time and the doctor's name, not \"—\".", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L79-L82", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01"]}
  - {id: AC-13, reqs: [REQ-12], text: "Given a badge for each of Scheduled, Completed, Cancelled, No-show, Active and Inactive, when it renders, then it shows a small dot before the label on a tinted background, the text is the same hue as the tint, and its contrast against the background is at least 4.5:1.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L34-L35"]}
  - {id: AC-14, reqs: [REQ-13], text: "Given a Scheduled appointment badge, an Active doctor badge and an Inactive doctor badge on screen, when they render, then the Active badge is neutral grey and differs from the teal Scheduled badge, and the Inactive badge uses the amber warning hue.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-02", "sample-system:web/src/styles.css#L76"]}
  - {id: AC-15, reqs: [REQ-14], text: "Given the doctors filter row (search input and three selects), the patients filter row (search input and status select), the appointments filter row (status select, From and To date inputs) and the dashboard Period select, when they render, then every control is 40 px tall.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L37", "sample-system:web/src/pages/PatientsPage.tsx#L40"]}
  - {id: AC-16, reqs: [REQ-15], text: "Given the doctors, patients and appointments filter rows, when they render, then selects and date inputs use the shared border, radius and a CSS-drawn chevron instead of the browser default look, and the full placeholders \"Search name or D-0001\" and \"Search name, P-000001 or phone\" are visible without being cut off.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L37-L38", "sample-system:web/src/pages/PatientsPage.tsx#L41"]}
  - {id: AC-17, reqs: [REQ-16], text: "Given the change's diff, when it is read, then no file under api/ or db/ changes, web/src/api/ and the routes in web/src/App.tsx are unchanged, and every link and filter keeps its target and URL parameters.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L39", "context/architecture.md#components"]}
  - {id: AC-18, reqs: [REQ-17], text: "Given the change's diff, when it is read, then web/package.json and package-lock.json are byte-identical to the base and no font, icon or image file is added.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L39-L40", "artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L21"]}
  - {id: AC-19, reqs: [REQ-18], text: "Given the web test suite, when it runs, then every test passes and the only changed assertion is the patients test that expected \"-\", which now expects \"—\".", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L40-L41", "sample-system:web/src/__tests__/PatientsPage.test.tsx#L34"]}
components:
  - {id: CO-1, name: "Shared stylesheet: tokens, sidebar, tables, badges, filters", module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-6, REQ-7, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, AC-1, AC-2, AC-3, AC-4, AC-6, AC-7, AC-9, AC-10, AC-11, AC-13, AC-14, AC-15, AC-16], trade_off: "All styling stays in the one plain CSS file (`web/src/styles.css`); simple and dependency-free, but every screen depends on one file.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L17", "sample-system:web/src/styles.css#L1"]}
  - {id: CO-2, name: "NavBar as a sidebar with inline SVG icons", module: "module:sample-system:web", change: changed, serves: [REQ-5, REQ-6, AC-5, AC-6], trade_off: "Icons are hand-written inline SVG in `NavBar`, so no icon pack is added; the markup grows a little.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/NavBar.tsx:NavBar"]}
  - {id: CO-3, name: "Layout shell: sidebar beside main, stacked when narrow", module: "module:sample-system:web", change: changed, serves: [REQ-5, REQ-7, AC-5, AC-7], trade_off: "A wrapper in `Layout` with a CSS grid keeps routes untouched; the breakpoint lives only in CSS.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Layout.tsx:Layout"]}
  - {id: CO-4, name: "StatusBadge (dot drawn by CSS)", module: "module:sample-system:web", change: existing, serves: [REQ-12, REQ-13, AC-13, AC-14], trade_off: "The dot is a CSS ::before on `.badge`, so `StatusBadge` markup and its classes stay as they are.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/StatusBadge.tsx:StatusBadge"]}
  - {id: CO-5, name: "DoctorsPage: numeric cells for Fee and Today", module: "module:sample-system:web", change: changed, serves: [REQ-8, REQ-10, AC-8, AC-10], trade_off: "A small `num` class on cells and headers is explicit; CSS nth-child selectors would break when columns move.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: CO-6, name: "PatientsPage: muted em dash and numeric Age", module: "module:sample-system:web", change: changed, serves: [REQ-10, REQ-11, REQ-8, AC-10, AC-11, AC-12], trade_off: "The em dash is visible text, so one test assertion changes, as the ticket allows.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: CO-7, name: "DoctorDetailPage: numeric Booked and Free cells", module: "module:sample-system:web", change: changed, serves: [REQ-10, AC-10], trade_off: "Only classes are added; cell text stays so the existing row assertions hold.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorDetailPage.tsx:DoctorDetailPage"]}
  - {id: CO-8, name: "SettingsPage: numeric Doctors cell, shared table style", module: "module:sample-system:web", change: changed, serves: [REQ-9, REQ-10, AC-9, AC-10], trade_off: "Settings joins the shared table look (A-04); only a class is added to `SettingsPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/SettingsPage.tsx:SettingsPage", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-04"]}
  - {id: CO-9, name: "AppointmentTable links kept", module: "module:sample-system:web", change: existing, serves: [REQ-8, AC-8], trade_off: "Doctor and Patient links stay as they are (A-01); the ticket's single-link rule is not applied to them.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/AppointmentTable.tsx:AppointmentTable", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01"]}
  - {id: CO-10, name: "Patients test: expect the em dash", module: "module:sample-system:web", change: changed, serves: [REQ-18, AC-19], trade_off: "One assertion follows the visible text change; no other test is edited.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/PatientsPage.test.tsx:nextCell"]}
  - {id: CO-11, name: "Routes, API client, manifests left as they are", module: "module:sample-system:web", change: existing, serves: [REQ-16, REQ-17, AC-17, AC-18], trade_off: "A look-only change keeps the API boundary (`web/src/api/client.ts`) and the manifests untouched.", cites: ["context/architecture.md#components", "context/generated/module-map.json#module:sample-system:web"]}
endpoints: []
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Keep, style as quiet (proposed default) (notes: Don't change them. Keep them as is.)", decides: [REQ-8, AC-8, AC-12, CO-9], mismatch: {text: "The ticket says only the record's code or name is a link; the user decided the other link cells stay links, and per their note they are kept as is (no quiet restyle).", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L30-L31"]}}
  - {id: A-02, kind: question, about: Q-02, answer: "Amber warning hue (proposed default)", decides: [REQ-13, AC-14]}
  - {id: A-03, kind: question, about: Q-03, answer: "All numeric columns (proposed default)", decides: [REQ-10, AC-10]}
  - {id: A-04, kind: question, about: Q-04, answer: "Yes, include Settings (proposed default)", decides: [REQ-9, AC-9, CO-8], mismatch: {text: "The ticket lists the appointment, patient, doctor, dashboard and detail-page tables; the user decided the Settings table gets the same style.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L30"]}}
  - {id: A-05, kind: assumption, about: REQ-4, answer: "Yes, confirm", decides: [REQ-4, AC-4]}
  - {id: A-06, kind: question, about: Q-05, answer: "Keep blue focus ring (proposed default)", decides: [REQ-2, AC-2], mismatch: {text: "The ticket says the existing teal is the only accent; the user decided the focus ring keeps its own blue colour.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L26"]}}
  - {id: A-07, kind: question, about: Q-06, answer: "No, they stay (proposed default)", decides: [REQ-2, AC-2], mismatch: {text: "The ticket says the existing teal is the only accent; the user decided the danger, error and warning colours stay.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/ticket.md#L26"]}}
---
# Change plan: HMS-48

## Summary
HMS-48 restyles the existing web app so every screen looks calm and consistent: shared design tokens in `web/src/styles.css`, a left sidebar in place of the teal top bar, quieter tables, one status-badge style and uniform filter controls. It changes only how screens look; routes, behaviour, API, data and dependencies stay as they are. The main risks are breaking existing tests that depend on links or visible text, a second "accent" sneaking in through status colours, and contrast failures in the new badge tints. The user decided that existing secondary links stay exactly as they are, that Inactive badges use the amber warning hue, that all numeric columns are right-aligned and that the Settings table is included.

## Requirements
- REQ-1 Design tokens (known): styles.css defines a system font stack, 4 to 5 type sizes, spacing on a 4/8 px scale and an 8 to 10 px radius as tokens.
- REQ-2 Neutral colours, one accent (known): neutral page and surface colours; the existing teal is the only accent for links, primary buttons and the current navigation item; the blue focus ring and the danger, error and warning colours stay (A-06, A-07).
- REQ-3 Borders instead of shadows (known): surfaces use borders, not shadows.
- REQ-4 Every screen uses the tokens (known): raw colour values only in the :root token block; no inline colours in components.
- REQ-5 Left sidebar navigation (known): same five links, same order, each with an inline SVG icon.
- REQ-6 Current page marker (known): tinted background instead of an underline.
- REQ-7 Narrow screens (known): below 768 px the sidebar stacks above the content.
- REQ-8 Record links in tables (known): code or name is the record link; other link cells stay links, unchanged.
- REQ-9 Table look (known): muted headers, row dividers and hover in every list table, Settings included.
- REQ-10 Numeric columns (known): Fee, Today, Age, Doctors, Booked and Free right-aligned with tabular digits.
- REQ-11 Empty cells (known): empty cells show a muted "—".
- REQ-12 One badge style (known): tinted background, same-hue text with contrast of at least 4.5:1, a small dot.
- REQ-13 Active neutral, Inactive amber (known): Active neutral; Inactive uses the amber warning hue.
- REQ-14 Filter control height (known): one control height of 40 px.
- REQ-15 Styled filter controls (known): styled selects and date inputs; placeholders not cut off.
- REQ-16 No behaviour change (known): no route, behaviour, API or data changes.
- REQ-17 No dependency change (known): no library, UI kit, icon pack or web font; web/package.json and package-lock.json unchanged.
- REQ-18 Existing tests pass (known): tests change only where visible text or classes changed.

## Known
- REQ-1, REQ-3: ticket acceptance criterion 1 (lines 24 to 26).
- REQ-2: ticket lines 25 to 26, with the focus ring and status colours decided by the user (A-06, A-07).
- REQ-4: ticket line 24, with the check confirmed by the user (A-05).
- REQ-5, REQ-6, REQ-7: ticket acceptance criterion 2 (lines 27 to 29).
- REQ-8: ticket lines 30 to 31, as decided by the user (A-01).
- REQ-9: ticket lines 30 to 32, with Settings included by the user (A-04).
- REQ-10: ticket line 32, with the column set decided by the user (A-03).
- REQ-11: ticket lines 32 to 33.
- REQ-12: ticket lines 34 to 35.
- REQ-13: ticket lines 35 to 36, with the Inactive colour decided by the user (A-02).
- REQ-14, REQ-15: ticket lines 37 to 38.
- REQ-16, REQ-17, REQ-18: ticket lines 21 and 39 to 41.

## Assumed
None. The one assumption (REQ-4, how "every screen uses the tokens" is checked) was confirmed by the user (A-05).

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by eng-3c51): what happens to link cells other than the code or name → "Keep, style as quiet (proposed default) (notes: Don't change them. Keep them as is.)". Decides REQ-8, AC-8, AC-12, CO-9. Mismatch: the ticket says only the record's code or name is a link; the user decided the other link cells stay links, and per their note they are kept as is (no quiet restyle).
- A-02 (Q-02, answered by eng-3c51): how Inactive looks once Active is neutral → "Amber warning hue (proposed default)". Decides REQ-13, AC-14.
- A-03 (Q-03, answered by eng-3c51): which columns count as numbers → "All numeric columns (proposed default)". Decides REQ-10, AC-10.
- A-04 (Q-04, answered by eng-3c51): whether the Settings table gets the table style → "Yes, include Settings (proposed default)". Decides REQ-9, AC-9, CO-8. Mismatch: the ticket lists the appointment, patient, doctor, dashboard and detail-page tables; the user decided the Settings table gets the same style.
- A-05 (REQ-4 assumption, answered by eng-3c51): raw colour values only inside :root and no inline colours → "Yes, confirm". Decides REQ-4, AC-4.
- A-06 (Q-05, answered by eng-3c51): what colour the focus ring is → "Keep blue focus ring (proposed default)". Decides REQ-2, AC-2. Mismatch: the ticket says the existing teal is the only accent; the user decided the focus ring keeps its own blue colour.
- A-07 (Q-06, answered by eng-3c51): whether the teal-only rule covers danger, error and warning colours → "No, they stay (proposed default)". Decides REQ-2, AC-2. Mismatch: the ticket says the existing teal is the only accent; the user decided the danger, error and warning colours stay.

Review findings resolved:
- F-1: The blue focus ring is now the user's decision (A-06), cited in REQ-2 and AC-2.
- F-2: AC-2 now limits the accent to links, primary buttons and the current nav item, and keeps the danger, error and warning colours (A-07).
- F-3: AC-15 now also checks the patients filter row (search input and status select).

Glossary follow-ups:
- Design token: a named CSS custom property in the :root block of web/src/styles.css (colour, font, size, spacing or radius) that every rule uses instead of a raw value.
- Status badge: the small pill that StatusBadge renders for an appointment status (Scheduled, Completed, Cancelled, No-show) or a record status (Active, Inactive).
- Filter row: the row of search, select and date controls above a list (the .filters form) that narrows the list through URL parameters.

## Out of scope
- The design canvas linked in the ticket (lines 19 to 20) was not opened: this step can read only the repo, and the ticket marks the canvas as inspiration only. The plan rests on the written acceptance criteria.
- Restyling or removing the secondary link cells (Today count, Next appointment, Doctor and Patient columns, No-shows, dates and slots): the user chose to keep them as is (A-01).
- Changing the focus ring colour (`--focus`) or the danger, error and warning colours: the user kept them (A-06, A-07).
- Any API, route, data or dependency change (REQ-16, REQ-17).

## Acceptance criteria
- AC-1 (REQ-1): Given web/src/styles.css, when its :root block is read, then it defines a font-family token holding a system font stack, 4 or 5 font-size tokens, spacing tokens that each sit on the 4/8 px scale and a radius token between 8 and 10 px, and the rules use these tokens for font, size, padding, gap and border-radius.
- AC-2 (REQ-2): Given the colour tokens in :root, when links, primary buttons, the danger (Delete) button, an error banner, a warning and a focused control are rendered, then links, primary buttons and the current navigation item take their colour from the single accent token, whose value stays the existing teal #0b6e6e; the danger button and error banner stay red, the warning stays amber, the focus ring stays blue (#1a73e8), and the page and surface tokens are neutral (grey or white).
- AC-3 (REQ-3): Given styles.css after the change, when it is searched for box-shadow, then no rule sets a shadow other than none, and tables, tiles, panels and the sidebar are outlined with the border token.
- AC-4 (REQ-4): Given styles.css and the .tsx files under web/src, when every colour literal (hex, rgb or hsl) is located, then each one is inside the :root block of styles.css and no component sets an inline color or background; today the header rule with #eef1f4 outside :root fails this.
- AC-5 (REQ-5): Given any page in a viewport 768 px wide or wider, when it renders, then a sidebar on the left of the content holds exactly five links in this order: Dashboard, Appointments, Patients, Doctors, Departments & specializations, and each link starts with an inline svg element hidden from assistive technology, so its accessible name is unchanged.
- AC-6 (REQ-6): Given the user is on /patients, when the sidebar renders, then the Patients link has a tinted background and no underline, and the Dashboard link (route /) has neither, because it matches only the exact path.
- AC-7 (REQ-7): Given a viewport one pixel narrower than 768 px, when any page renders, then the sidebar sits above the main content at full width with the content below it; at exactly 768 px it is back on the left (AC-5).
- AC-8 (REQ-8): Given the doctors list and an appointment table, when a row renders, then the doctor's Name and the appointment's code are links to their records as before, the doctor's Code is plain text, and the Today count and the Doctor and Patient name cells are still links with the same targets and look as before the change.
- AC-9 (REQ-9): Given each list table (appointments, patients, doctors, dashboard, doctor and patient pages and Settings), when it renders, then header labels use the muted text token, every body row has a bottom divider in the border token, and hovering a row changes its background.
- AC-10 (REQ-10): Given the doctors list, the patients list, the Settings table and the doctor page's Next 7 days table, when they render, then the Fee, Today, Age, Doctors, Booked and Free cells and their headers are right-aligned with tabular digits, while Name, Code and Specialization stay left-aligned.
- AC-11 (REQ-11): Given a patient with no next appointment, when the patients list renders, then the Next appointment cell shows "—" in the muted colour and no longer the hyphen "-".
- AC-12 (REQ-11, REQ-8): Given a patient with a next appointment, when the patients list renders, then the Next appointment cell is still a link showing the start time and the doctor's name, not "—".
- AC-13 (REQ-12): Given a badge for each of Scheduled, Completed, Cancelled, No-show, Active and Inactive, when it renders, then it shows a small dot before the label on a tinted background, the text is the same hue as the tint, and its contrast against the background is at least 4.5:1.
- AC-14 (REQ-13): Given a Scheduled appointment badge, an Active doctor badge and an Inactive doctor badge on screen, when they render, then the Active badge is neutral grey and differs from the teal Scheduled badge, and the Inactive badge uses the amber warning hue.
- AC-15 (REQ-14): Given the doctors filter row (search input and three selects), the patients filter row (search input and status select), the appointments filter row (status select, From and To date inputs) and the dashboard Period select, when they render, then every control is 40 px tall.
- AC-16 (REQ-15): Given the doctors, patients and appointments filter rows, when they render, then selects and date inputs use the shared border, radius and a CSS-drawn chevron instead of the browser default look, and the full placeholders "Search name or D-0001" and "Search name, P-000001 or phone" are visible without being cut off.
- AC-17 (REQ-16): Given the change's diff, when it is read, then no file under api/ or db/ changes, web/src/api/ and the routes in web/src/App.tsx are unchanged, and every link and filter keeps its target and URL parameters.
- AC-18 (REQ-17): Given the change's diff, when it is read, then web/package.json and package-lock.json are byte-identical to the base and no font, icon or image file is added.
- AC-19 (REQ-18): Given the web test suite, when it runs, then every test passes and the only changed assertion is the patients test that expected "-", which now expects "—".

## Overview
The change is almost all CSS. The `:root` block of `web/src/styles.css` (C1, C2) grows into a full token set: font stack, type scale, spacing, radius and neutral colours, with the existing teal `#0b6e6e` (C3) as the one accent. Every rule then uses tokens only, so the raw hex values that sit outside `:root` today (C8) move into tokens (A-05). The top bar (C4) becomes a left sidebar: `NavBar` (C11, C12) gets inline SVG icons, and `Layout` (C13) wraps the sidebar and `main` in a grid that stacks below 768 px. Badges get one shape with a CSS dot; Active splits from Scheduled (C5) into neutral grey, and Inactive (C6) moves to the existing amber warning hue (C7, A-02). Tables get muted headers, dividers, hover and a `num` class for numeric cells (C17, C18, C21, C22, A-03), Settings included (A-04). The patients list's empty cell turns from a hyphen into a muted em dash (C19), so its one test assertion (C20) changes. Filter controls (C10, C24) share one 40 px height and a styled look.

Trade-offs:
- Secondary link cells (C15, C16, C23) stay exactly as they are (A-01). This keeps HMS-6 navigation and its tests, but tables keep more than one link per row, unlike the ticket's wording.
- The badge dot is drawn in CSS, not markup, so `StatusBadge` (C14) is untouched. The cost is that the dot is decorative only.
- The focus ring keeps its own blue (C9, A-06), and the danger button (C28) and error and warning colours stay (A-07). The teal-only rule covers links, primary buttons and the current nav item; meaning and accessibility colours win over strict single-accent purity.
- The patients filter row (C29) gets the same 40 px controls as the others.
- No API, route or data change (C25, C26), and no new dependency.

## Components
- CO-1 Shared stylesheet: tokens, sidebar, tables, badges, filters (changed): serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-6, REQ-7, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, AC-1, AC-2, AC-3, AC-4, AC-6, AC-7, AC-9, AC-10, AC-11, AC-13, AC-14, AC-15, AC-16.
- CO-2 NavBar as a sidebar with inline SVG icons (changed): serves REQ-5, REQ-6, AC-5, AC-6.
- CO-3 Layout shell: sidebar beside main, stacked when narrow (changed): serves REQ-5, REQ-7, AC-5, AC-7.
- CO-4 StatusBadge, dot drawn by CSS (existing): serves REQ-12, REQ-13, AC-13, AC-14.
- CO-5 DoctorsPage: numeric cells for Fee and Today (changed): serves REQ-8, REQ-10, AC-8, AC-10.
- CO-6 PatientsPage: muted em dash and numeric Age (changed): serves REQ-10, REQ-11, REQ-8, AC-10, AC-11, AC-12.
- CO-7 DoctorDetailPage: numeric Booked and Free cells (changed): serves REQ-10, AC-10.
- CO-8 SettingsPage: numeric Doctors cell, shared table style (changed): serves REQ-9, REQ-10, AC-9, AC-10.
- CO-9 AppointmentTable links kept (existing): serves REQ-8, AC-8.
- CO-10 Patients test: expect the em dash (changed): serves REQ-18, AC-19.
- CO-11 Routes, API client, manifests left as they are (existing): serves REQ-16, REQ-17, AC-17, AC-18.

Endpoints:
None. No endpoint is added or changed (REQ-16).
