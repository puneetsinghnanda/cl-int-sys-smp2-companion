---
schema: change-plan.v1
run_id: run_01M9W84R30VVZPTZKP41FWFW36
step: plan
attempt: 2
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md, sha256: 77bd47bc276fe5c373a69a35b793eaeff8fd2ce118c1d9f21d1c20f8b6db8015}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
resolves:
  - {id: F-1, how: "Dashboard tile values now use the en-IN count format, checked by AC-27 with values of 1,477 and above."}
  - {id: F-2, how: "AC-23 and AC-24 now cover every screen and name tiles, table links, sidebar links and pagination."}
claims:
  - {id: C1, text: "The dashboard Period selector offers `Last 7 days` besides Today and Last 30 days.", cites: ["sample-system:web/src/pages/DashboardPage.tsx#L12"]}
  - {id: C2, text: "Dashboard tiles are labelled today as `Total patients` and similar long labels.", cites: ["sample-system:web/src/pages/DashboardPage.tsx#L41"]}
  - {id: C4, text: "The book form's client-side check sets the message `Choose a free slot` when no slot is chosen.", cites: ["sample-system:web/src/pages/BookAppointmentPage.tsx#L48"]}
  - {id: C5, text: "API field errors are put under the fields with `setFields(err.fields)`.", cites: ["sample-system:web/src/pages/BookAppointmentPage.tsx#L59"]}
  - {id: C6, text: "Picker options are rendered as underlined link buttons with `className=\"link\"`.", cites: ["sample-system:web/src/components/Picker.tsx#L38"]}
  - {id: C9, text: "The shared Loading component prints `Loading…`.", cites: ["sample-system:web/src/components/Loading.tsx#L2"]}
  - {id: C10, text: "The appointments list writes its total as `appointment(s)`.", cites: ["sample-system:web/src/pages/AppointmentsPage.tsx#L48"]}
  - {id: C11, text: "The doctor page writes `appointment(s)` fall outside the current availability.", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L135"]}
  - {id: C12, text: "The patients list already pluralises (`1 patient`) but prints the total without separators.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C13, text: "Rupee amounts are formatted with the `en-IN` locale.", cites: ["sample-system:web/src/lib/format.ts#L11"]}
  - {id: C17, text: "The patient form has one section heading today, `Medical history`.", cites: ["sample-system:web/src/pages/PatientFormPage.tsx#L138"]}
  - {id: C18, text: "The doctor page marks a past slot with the text `Past`.", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L177"]}
  - {id: C19, text: "The patients list shows the one-line empty message `No patients match.`", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L89"]}
  - {id: C20, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C21, text: "The dashboard test finds tiles by the name `Total patients`.", cites: ["sample-system:web/src/__tests__/DashboardPage.test.tsx#L25"]}
  - {id: C22, text: "The `Picker` component is declared in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Picker.tsx:Picker"]}
  - {id: C23, text: "The `SlotPicker` component is declared in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/SlotPicker.tsx:SlotPicker"]}
  - {id: C24, text: "The `Loading` component is declared in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Loading.tsx:Loading"]}
  - {id: C25, text: "The `Field` component is declared in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Field.tsx:Field"]}
  - {id: C26, text: "The `DashboardPage` is declared in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage"]}
  - {id: C27, text: "The book form is `BookAppointmentPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/BookAppointmentPage.tsx:BookAppointmentPage"]}
  - {id: C28, text: "The patient form is `PatientFormPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientFormPage.tsx:PatientFormPage"]}
  - {id: C29, text: "The doctor form is `DoctorFormPage`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorFormPage.tsx:DoctorFormPage"]}
  - {id: C30, text: "Format helpers such as `rupees` live in web/src/lib/format.ts.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:rupees"]}
  - {id: C31, text: "The `AppointmentsPage` list page is declared in the web module.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentsPage.tsx:AppointmentsPage"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: All-time group, type: functional, status: known, statement: "The dashboard groups the patients, doctors and upcoming tiles under the heading `All time`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L25"]}
  - {id: REQ-2, title: Period group heading, type: functional, status: known, statement: "The dashboard groups the appointments today, completed, cancelled and no-shows tiles under one heading that names the selected period (`Today`, Last 7 days or Last 30 days); the Period selector stays.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L25-L26", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-01"]}
  - {id: REQ-3, title: Short tile labels, type: functional, status: known, statement: "Tile labels are Patients, Doctors, Upcoming, Completed, Cancelled and No-shows, except `Appointments today`, which keeps its full label.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-02"]}
  - {id: REQ-4, title: One row of tiles, type: non-functional, status: known, statement: "The dashboard tiles fit in one row at a viewport of `1280 px` or wider.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L26"]}
  - {id: REQ-5, title: Muted zero values, type: functional, status: known, statement: "A tile whose value is zero shows it in a `muted` colour.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L27"]}
  - {id: REQ-6, title: Labels above fields, type: functional, status: known, statement: "The book appointment, patient and doctor forms show each `labels above fields`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L28"]}
  - {id: REQ-7, title: Form sections, type: functional, status: known, statement: "Form fields are grouped under section headings: Book — Who, When, Details; Patient — Personal details, Contact, Emergency contact, `Medical history`; Doctor — Profile, Contact, Practice.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L28-L29", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-05"]}
  - {id: REQ-8, title: Error under each field, type: functional, status: known, statement: "A failed submit shows an `error under each field` that has one.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L29-L30"]}
  - {id: REQ-9, title: Error summary, type: functional, status: known, statement: "A failed submit shows an `error summary` at the top that links to each field in error, covering both client-side and API field errors; the banner remains only for errors not tied to a field.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L30", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-07"]}
  - {id: REQ-10, title: Picker look, type: functional, status: known, statement: "The doctor and patient pickers look like a `search field` with a list of options below.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L31"]}
  - {id: REQ-11, title: Picker behaviour unchanged, type: constraint, status: known, statement: "The pickers' search, selection and `Change` behaviour stays the same.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L31-L32"]}
  - {id: REQ-12, title: Slot states, type: functional, status: known, statement: "Time slots are buttons whose selected, booked and past states differ by text and shape, `not shown by colour alone`: selected has a check mark and a thicker border, booked is struck through with the word Booked, past has the word Past.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L33-L34", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-04"]}
  - {id: REQ-13, title: List skeleton rows, type: functional, status: known, statement: "While a list loads it shows `skeleton rows`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L35"]}
  - {id: REQ-14, title: Page skeleton block, type: functional, status: known, statement: "Detail and form pages show a skeleton block while loading, from one shared Loading component that keeps a screen-reader-only `Loading…` text announced politely.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-06"]}
  - {id: REQ-15, title: Empty list message, type: functional, status: known, statement: "An empty list shows a `one-line message`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L35"]}
  - {id: REQ-16, title: Thousands separators, type: functional, status: known, statement: "Counts are written with thousands separators in `en-IN` grouping, for example 1,477.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L36-L37", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-03"]}
  - {id: REQ-17, title: Correct plurals, type: functional, status: known, statement: "Counts use correct plurals, for example `1 appointment`, never appointment(s).", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L37"]}
  - {id: REQ-18, title: Text contrast, type: non-functional, status: known, statement: "Every screen meets `WCAG 2.2 AA` for text contrast.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L38"]}
  - {id: REQ-19, title: Focus ring, type: non-functional, status: known, statement: "Every focusable element shows a `visible focus ring`.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L38"]}
  - {id: REQ-20, title: Target size, type: non-functional, status: known, statement: "Every interactive target is at least `24 px` in each direction.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L38-L39"]}
  - {id: REQ-21, title: Look only, type: constraint, status: known, statement: "`No route, behaviour, API, data` change.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L39"]}
  - {id: REQ-22, title: No dependencies, type: constraint, status: known, statement: "No library, UI kit, icon pack or web font is added; `web/package.json` and package-lock.json are unchanged.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L39-L40", "artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L21-L22"]}
unknowns: []
questions: []
glossary:
  - {term: Dashboard, found: true}
  - {term: Tile, found: true}
  - {term: Period, found: true}
  - {term: Slot, found: true}
  - {term: skeleton row, found: false, definition: "A grey placeholder row shown in a list's place while its data loads, with no text content."}
  - {term: error summary, found: false, definition: "A box at the top of a form, shown after a failed submit, listing each field error as a link that moves focus to that field."}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: "Given dashboard data with patients 200, doctors 12 and upcoming 140, when the dashboard renders, then a group headed 'All time' holds the tiles 'Patients' 200, 'Doctors' 12 and 'Upcoming' 140, each linking where it links today.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L25", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-02"]}
  - {id: AC-2, reqs: [REQ-2, REQ-3], text: "Given the Period is Today, when the dashboard renders, then a second group headed 'Today' holds 'Appointments today', 'Completed', 'Cancelled' and 'No-shows', and no label carries a '(Today)' suffix.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-01", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-02"]}
  - {id: AC-3, reqs: [REQ-2, REQ-21], text: "Given the dashboard for today 2026-10-19, when the Period changes to Last 7 days, then the second group's heading reads 'Last 7 days', the No-shows link moves to from=2026-10-13&to=2026-10-19, and the 'Appointments today' link still reads from=2026-10-19&to=2026-10-19.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-01", "sample-system:web/src/__tests__/DashboardPage.test.tsx#L55"]}
  - {id: AC-4, reqs: [REQ-4], text: "Given a viewport 1280 px wide with the sidebar shown, when the dashboard renders, then all seven tiles share one row (same top edge) with both group headings above their tiles.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L26"]}
  - {id: AC-5, reqs: [REQ-5, REQ-18], text: "Given cancelled 0 and completed 9, when the dashboard renders, then the Cancelled value uses the muted colour while the Completed value keeps the accent colour, and the muted value still meets WCAG 2.2 AA text contrast.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L27"]}
  - {id: AC-6, reqs: [REQ-6, REQ-7], text: "Given the patient form in edit mode, when it renders, then the headings 'Personal details' (Full name, Date of birth, Gender, Status), 'Contact' (Phone, Email, Address), 'Emergency contact' (name, phone) and 'Medical history' (Blood group, Allergies, Chronic conditions, Current medications, Medical notes) each hold those fields, with every label above its control.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-05"]}
  - {id: AC-7, reqs: [REQ-6, REQ-7], text: "Given the doctor form, when it renders, then the headings 'Profile' (Full name, Specialization, Department), 'Contact' (Phone, Email) and 'Practice' (Consultation fee, Slot length, Status) each hold those fields, with every label above its control.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-05"]}
  - {id: AC-8, reqs: [REQ-6, REQ-7], text: "Given the book appointment form, when it renders, then the headings 'Who' (Doctor, Patient), 'When' (Date, Time) and 'Details' (Reason for visit) each hold those fields.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-05"]}
  - {id: AC-9, reqs: [REQ-8, REQ-9], text: "Given the book form with no doctor, patient or slot chosen, when Book is pressed, then 'Choose a doctor', 'Choose a patient' and 'Choose a free slot' appear under their fields and in a summary at the top, and activating the 'Choose a patient' summary link moves focus to the patient search field.", cites: ["sample-system:web/src/pages/BookAppointmentPage.tsx#L46-L48", "artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L29-L30"]}
  - {id: AC-10, reqs: [REQ-8, REQ-9], text: "Given the patient form passes client checks but the API answers 400 with a field error for phone, when Save is pressed, then the phone message appears under Phone and as a linked entry in the summary, and no red banner repeats it.", cites: ["sample-system:web/src/pages/BookAppointmentPage.tsx#L59", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-07"]}
  - {id: AC-11, reqs: [REQ-9], text: "Given the book form is complete but the API answers 409 with no field errors, when Book is pressed, then the red banner shows the message and no error summary appears.", cites: ["context/conventions.md#errors", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-07"]}
  - {id: AC-12, reqs: [REQ-10, REQ-11, REQ-20], text: "Given the doctor picker with no doctor chosen, when the user types in it, then matches show as a list of options under a search-styled input with no underlined links, each option at least 24 px tall, and choosing one shows its label with a 'Change' button as before.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L31-L32"]}
  - {id: AC-13, reqs: [REQ-11], text: "Given the book page opened with a doctorId in the URL, when it renders, then the doctor picker shows the doctor's label and 'Change', and pressing 'Change' returns to the empty search field, as before.", cites: ["sample-system:web/src/pages/BookAppointmentPage.tsx#L29-L39"]}
  - {id: AC-14, reqs: [REQ-11], text: "Given a search that matches nothing, when the results arrive, then the picker shows 'No matches' as before.", cites: ["sample-system:web/src/components/Picker.tsx#L43"]}
  - {id: AC-15, reqs: [REQ-12], text: "Given a day with a free slot selected, a booked slot and a past slot, when the slots render in greyscale, then the selected one shows a check mark and thicker border with aria-pressed true, the booked one is struck through with the word 'Booked' and disabled, and the past one shows the word 'Past' and is disabled.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-04"]}
  - {id: AC-16, reqs: [REQ-13], text: "Given the appointments, doctors or patients list request has not answered, when the page renders, then the table area shows skeleton rows and no visible 'Loading…' text.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L35"]}
  - {id: AC-17, reqs: [REQ-14], text: "Given the doctor detail or patient edit request has not answered, when the page renders, then it shows a skeleton block, and a screen-reader-only 'Loading…' in a polite live region is still found by its accessible text.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-06"]}
  - {id: AC-18, reqs: [REQ-15], text: "Given a patient search that returns no items, when the list renders, then one line 'No patients match.' shows and no skeleton row remains.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L89"]}
  - {id: AC-19, reqs: [REQ-16, REQ-17], text: "Given appointment list totals of 1477, 1 and 0, when the list renders, then the count reads '1,477 appointments', '1 appointment' and '0 appointments'.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L36-L37"]}
  - {id: AC-20, reqs: [REQ-16], text: "Given a patient list total of 147700, when the list renders, then the count reads '1,47,700 patients' (en-IN lakh grouping), not '147,700 patients'.", cites: ["runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-03"]}
  - {id: AC-21, reqs: [REQ-17], text: "Given a doctor with one appointment outside the current availability, when the doctor page renders, then the notice reads '1 appointment falls outside the current availability', with no '(s)'.", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L135"]}
  - {id: AC-22, reqs: [REQ-18], text: "Given every screen, including a past slot and muted text, when checked with a contrast checker, then every text and background pair meets WCAG 2.2 AA.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L38"]}
  - {id: AC-23, reqs: [REQ-19], text: "Given every screen (dashboard, the appointments, doctors and patients lists, the detail pages, the three forms and settings), when the user tabs through it, then every focused control, including sidebar links, dashboard tiles, table links, pagination, picker input and options, Change, slots, summary links and buttons, shows a visible focus ring.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L38"]}
  - {id: AC-24, reqs: [REQ-20], text: "Given every screen, when each interactive target is measured, including sidebar links, dashboard tiles, table links, pagination, picker options, the picker's 'Change' button, slots, summary links and buttons, then each target is at least 24 px wide and 24 px tall.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L38-L39"]}
  - {id: AC-25, reqs: [REQ-21], text: "Given the change's diff, when compared with the base, then no route in web/src/App.tsx, no file under api/ or db/, and web/src/api/client.ts changed.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L39", "context/architecture.md#components"]}
  - {id: AC-26, reqs: [REQ-22], text: "Given the change's diff, when compared with the base, then web/package.json and package-lock.json are byte-identical and no font, icon pack or UI kit import is added.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L39-L40"]}
  - {id: AC-27, reqs: [REQ-16], text: "Given dashboard data with upcoming 1477 and patients 147700, when the dashboard renders, then the Upcoming tile reads '1,477' and the Patients tile reads '1,47,700' (en-IN lakh grouping), not the raw '1477' or '147700'.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L36-L37", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-03", "sample-system:web/src/pages/DashboardPage.tsx#L72"]}
components:
  - {id: CO-1, name: "Dashboard groups and tiles (web/src/pages/DashboardPage.tsx)", module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-16, AC-1, AC-2, AC-3, AC-4, AC-5, AC-27], trade_off: "Heading follows the period rather than a fixed 'Today' so the label never contradicts the selector; tile names lose context outside their group; tile values go through the shared count formatter.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-01", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-02", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-03"]}
  - {id: CO-2, name: "Styles (web/src/styles.css): tile row, muted zero, picker, slot states, skeleton, contrast, target size", module: "module:sample-system:web", change: changed, serves: [REQ-4, REQ-5, REQ-10, REQ-12, REQ-13, REQ-14, REQ-18, REQ-19, REQ-20, AC-4, AC-5, AC-12, AC-15, AC-16, AC-17, AC-22, AC-23, AC-24], trade_off: "Reuses the HMS-48 tokens instead of new ones, so fixing --faint contrast changes every faded text at once.", cites: ["context/generated/module-map.json#module:sample-system:web", "artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L16-L19"]}
  - {id: CO-3, name: "ErrorSummary (new, web/src/components/ErrorSummary.tsx) and Field error ids", module: "module:sample-system:web", change: new, serves: [REQ-8, REQ-9, AC-9, AC-10, AC-11], trade_off: "One shared summary component fed by the same fields map the forms already keep; banner kept only for non-field errors to avoid showing an error twice.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Field.tsx:Field", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-07"]}
  - {id: CO-4, name: "Form pages: BookAppointmentPage, PatientFormPage, DoctorFormPage sections and summary", module: "module:sample-system:web", change: changed, serves: [REQ-6, REQ-7, REQ-8, REQ-9, AC-6, AC-7, AC-8, AC-9, AC-10, AC-11], trade_off: "Sections use fieldset and legend so groups are announced; slightly more markup than plain h2 headings.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/BookAppointmentPage.tsx:BookAppointmentPage", "context/generated/module-map.json#sym:sample-system:web/src/pages/PatientFormPage.tsx:PatientFormPage", "context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorFormPage.tsx:DoctorFormPage", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-05"]}
  - {id: CO-5, name: "Picker restyle (web/src/components/Picker.tsx)", module: "module:sample-system:web", change: changed, serves: [REQ-10, REQ-11, REQ-20, AC-12, AC-13, AC-14], trade_off: "Markup and class changes only; state and handlers untouched so behaviour cannot drift.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Picker.tsx:Picker"]}
  - {id: CO-6, name: "SlotPicker state markers (web/src/components/SlotPicker.tsx)", module: "module:sample-system:web", change: changed, serves: [REQ-12, AC-15], trade_off: "Visible words make slots wider; matches the doctor page's existing 'Past' text.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/SlotPicker.tsx:SlotPicker", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-04"]}
  - {id: CO-7, name: "Loading skeletons (web/src/components/Loading.tsx) used by list, detail and form pages", module: "module:sample-system:web", change: changed, serves: [REQ-13, REQ-14, AC-16, AC-17], trade_off: "One component with a rows or block variant; keeps a screen-reader-only 'Loading…' so existing tests and assistive tech still work.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Loading.tsx:Loading", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-06"]}
  - {id: CO-8, name: "Count formatting helper (web/src/lib/format.ts)", module: "module:sample-system:web", change: changed, serves: [REQ-15, REQ-16, REQ-17, AC-18, AC-19, AC-20, AC-21, AC-27], trade_off: "A small singular/plural helper with en-IN grouping instead of Intl.PluralRules wiring per page; English only, which is all the app uses.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:rupees", "context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentsPage.tsx:AppointmentsPage", "runs/run_01M9W84R30VVZPTZKP41FWFW36/ide-answers.md#a-03"]}
  - {id: CO-9, name: "Routes, API client and package manifests (unchanged guard)", module: "module:sample-system:web", change: existing, serves: [REQ-21, REQ-22, AC-25, AC-26], trade_off: "Nothing changes here; listed so the constraint has an owner the checks can point at.", cites: ["context/architecture.md#components", "context/generated/module-map.json#module:sample-system:web"]}
endpoints: []
answers:
  - id: A-01
    kind: question
    about: Q-01
    answer: "Follow the period (default)"
    decides: [REQ-2, AC-2, AC-3, CO-1]
    mismatch: {text: "The ticket names the second group 'Today'; the user decided its heading follows the selected Period (Today, Last 7 days or Last 30 days).", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/ticket.md#L25-L26"]}
  - id: A-02
    kind: question
    about: Q-02
    answer: "Short labels (Patients, Doctors, Upcoming / Completed, Cancelled, No-shows), except keep \"Appointments today\" as the full label, because that tile always shows today and does not follow the period selector. Update the tests to match."
    decides: [REQ-3, AC-1, AC-2, CO-1]
  - id: A-03
    kind: question
    about: Q-03
    answer: "Indian en-IN (default)"
    decides: [REQ-16, AC-20, AC-27, CO-1, CO-8]
  - id: A-04
    kind: question
    about: Q-04
    answer: "Text + shape (default)"
    decides: [REQ-12, AC-15, CO-6]
  - id: A-05
    kind: question
    about: Q-05
    answer: "Use the proposed set. Book: Who (Doctor, Patient), When (Date, Time), Details (Reason for visit). Patient: Personal details (Full name, Date of birth, Gender, Status), Contact (Phone, Email, Address), Emergency contact (name, phone), Medical history (Blood group, Allergies, Chronic conditions, Current medications, Medical notes). Doctor: Profile (Full name, Specialization, Department), Contact (Phone, Email), Practice (Consultation fee, Slot length, Status)."
    decides: [REQ-7, AC-6, AC-7, AC-8, CO-4]
  - id: A-06
    kind: question
    about: Q-06
    answer: "Skeleton block on detail and form pages too, from one shared Loading component. Keep a screen-reader-only \"Loading…\" text with aria-live=\"polite\" (or role=\"status\") so the state is still announced; tests that look for \"Loading…\" by accessible text keep working."
    decides: [REQ-14, AC-17, CO-7]
  - id: A-07
    kind: question
    about: Q-07
    answer: "Q-07: choose 1, \"Both\". An error summary that skips the API's field errors would be incomplete. Keeping the banner only for errors that aren't tied to a field avoids showing the same error twice."
    decides: [REQ-9, AC-10, AC-11, CO-3]
---
# Change plan: HMS-49

## Summary
HMS-49 asks for a visual polish of the existing web screens: the dashboard tiles go into two groups in one row, the forms get sections and an error summary, the pickers look like search fields, the slot states no longer depend on colour, pages get skeleton loading, and counts get separators and proper plurals, all to WCAG 2.2 AA. Nothing may change in routes, behaviour, the API, data or dependencies. The main risks are breaking the behaviour of the dashboard period and the pickers while restyling them, and tests that find tiles by their old names (C21). Another risk is existing faded text, such as past slots, that fails the contrast requirement. The context pack is one commit behind the product, so implement must confirm the cited code lines at the pinned SHA.

## Requirements
- REQ-1 All-time group — known — The patients, doctors and upcoming tiles go under the heading "All time".
- REQ-2 Period group heading — known — The appointments today, completed, cancelled and no-shows tiles go under a heading that names the selected period. The Period selector stays.
- REQ-3 Short tile labels — known — The tiles read Patients, Doctors, Upcoming, Completed, Cancelled and No-shows, except "Appointments today".
- REQ-4 One row of tiles — known — The tiles fit in one row at 1280 px or wider.
- REQ-5 Muted zero values — known — A zero value is shown in the muted colour.
- REQ-6 Labels above fields — known — All three forms put each label above its field.
- REQ-7 Form sections — known — Each form groups its fields under the section headings given in A-05.
- REQ-8 Error under each field — known — A failed submit shows an error under each field that has one.
- REQ-9 Error summary — known — A summary at the top links to each field in error, for client-side and API field errors alike. The banner is kept only for errors not tied to a field.
- REQ-10 Picker look — known — The pickers look like a search field with a list of options below.
- REQ-11 Picker behaviour unchanged — known — Search, selection and "Change" work as before.
- REQ-12 Slot states — known — A selected slot has a check mark and a thicker border. A booked slot is struck through and says "Booked". A past slot says "Past".
- REQ-13 List skeleton rows — known — A list that is loading shows skeleton rows.
- REQ-14 Page skeleton block — known — Detail and form pages show a skeleton block while loading, with a screen-reader-only "Loading…" live text.
- REQ-15 Empty list message — known — An empty list shows a one-line message.
- REQ-16 Thousands separators — known — Counts use en-IN grouping.
- REQ-17 Correct plurals — known — Counts use correct plurals, never "(s)".
- REQ-18 Text contrast — known — All text meets WCAG 2.2 AA contrast.
- REQ-19 Focus ring — known — Every focusable element shows a visible focus ring.
- REQ-20 Target size — known — Every interactive target is at least 24 px.
- REQ-21 Look only — known — No route, behaviour, API or data changes.
- REQ-22 No dependencies — known — No library, UI kit, icon pack or web font is added, and the package manifests are unchanged.

## Known
- REQ-1, REQ-4, REQ-5, REQ-6, REQ-8, REQ-10, REQ-11, REQ-13, REQ-15, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21 and REQ-22 come straight from the ticket's acceptance criteria (ticket L21–L40).
- REQ-2: the ticket sets the grouping; answer A-01 sets the heading.
- REQ-3: answer A-02.
- REQ-7: the ticket asks for sections; answer A-05 names them.
- REQ-9: the ticket asks for the summary; answer A-07 sets its scope.
- REQ-12: the ticket asks for distinct states; answer A-04 sets the markers.
- REQ-14: answer A-06.
- REQ-16: the ticket asks for separators; answer A-03 sets the grouping.

## Assumed
None.

## Unknown
None. (The self-check hinted that AC-1 and AC-2 name neither SCHEDULED nor NO_SHOW. This is not a gap: the tile links and their status filters do not change under REQ-21, and AC-3 checks the NO_SHOW link.)

## Open questions
None are open.

Answered in the IDE (by eng-3c51):
- A-01 (Q-01, dashboard second-group heading): "Follow the period (default)". Decides REQ-2, AC-2, AC-3 and CO-1. Mismatch: the ticket names the group "Today"; its heading now follows the selected Period.
- A-02 (Q-02, tile labels): short labels, except that "Appointments today" keeps its full label; the tests are updated to match. Decides REQ-3, AC-1, AC-2 and CO-1.
- A-03 (Q-03, number grouping): "Indian en-IN (default)". Decides REQ-16, AC-20, AC-27, CO-1 and CO-8.
- A-04 (Q-04, slot state markers): "Text + shape (default)". Decides REQ-12, AC-15 and CO-6.
- A-05 (Q-05, form sections): the proposed set, with fields listed for each section. Decides REQ-7, AC-6, AC-7, AC-8 and CO-4.
- A-06 (Q-06, loading on detail and form pages): a skeleton block from one shared Loading component, which keeps a screen-reader-only polite "Loading…". Decides REQ-14, AC-17 and CO-7.
- A-07 (Q-07, error summary scope): both client-side and API field errors; the banner is kept only for errors not tied to a field. Decides REQ-9, AC-10, AC-11 and CO-3.

Glossary follow-ups, for the context owner:
- skeleton row: a grey placeholder row shown in a list's place while its data loads, with no text content.
- error summary: a box at the top of a form, shown after a failed submit, that lists each field error as a link moving focus to that field.

## Out of scope
- The design canvas linked in the ticket is a visual reference only. It was not read and is not a requirement source.
- The empty-list messages already exist (C19). They are kept as they are, not reworded.
- Labels already sit above their fields in the current checkout. REQ-6 is kept so that the new section layout does not regress it.
- The unit tests that find tiles by their old names (C21) are updated in the unit-test step, as A-02 asks. No test is written here.
- The context pack is one commit and 13 files behind sample-system (E-CTX-10). The code lines cited here were read from the current checkout, so implement must confirm them at the pinned SHA.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given dashboard data with 200 patients, 12 doctors and 140 upcoming, when the dashboard renders, then a group headed "All time" holds Patients 200, Doctors 12 and Upcoming 140, each linking where it links today.
- AC-2 (REQ-2, REQ-3): Given the Period is Today, when the dashboard renders, then a group headed "Today" holds Appointments today, Completed, Cancelled and No-shows, and no label has a "(Today)" suffix.
- AC-3 (REQ-2, REQ-21): Given today is 2026-10-19, when the Period changes to Last 7 days, then the heading reads "Last 7 days" and the No-shows link moves to 2026-10-13..2026-10-19, while the Appointments today link stays on 2026-10-19.
- AC-4 (REQ-4): Given a 1280 px viewport with the sidebar, when the dashboard renders, then all seven tiles share one row and both group headings sit above their tiles.
- AC-5 (REQ-5, REQ-18): Given cancelled 0 and completed 9, when the dashboard renders, then Cancelled is muted while Completed keeps the accent colour, and the muted text meets AA.
- AC-6 (REQ-6, REQ-7): Given the patient form in edit mode, when it renders, then the sections Personal details, Contact, Emergency contact and Medical history hold the fields A-05 lists, with labels above the fields.
- AC-7 (REQ-6, REQ-7): Given the doctor form, when it renders, then the sections Profile, Contact and Practice hold the fields A-05 lists.
- AC-8 (REQ-6, REQ-7): Given the book form, when it renders, then the sections Who, When and Details hold Doctor and Patient, Date and Time, and Reason for visit.
- AC-9 (REQ-8, REQ-9): Given the book form is empty, when Book is pressed, then the three "Choose…" errors appear under their fields and in the top summary, and the "Choose a patient" link focuses the patient search.
- AC-10 (REQ-8, REQ-9): Given the API answers 400 with a phone field error on the patient form, when Save is pressed, then the error shows under Phone and in the summary, with no banner repeating it.
- AC-11 (REQ-9): Given the API answers 409 with no field errors on the book form, when Book is pressed, then the banner shows and no summary appears.
- AC-12 (REQ-10, REQ-11, REQ-20): Given the doctor picker is empty, when the user types, then the options list sits below a search-style input without underlined links, each option at least 24 px tall, and choosing one shows its label with "Change".
- AC-13 (REQ-11): Given the book page opened with a doctorId, when it renders, then the picker shows the doctor's label and "Change", and "Change" returns it to search.
- AC-14 (REQ-11): Given a search with no matches, when the results arrive, then "No matches" shows as before.
- AC-15 (REQ-12): Given a selected, a booked and a past slot, when they render in greyscale, then the selected slot shows a ✓ and a thick border (aria-pressed), the booked slot is struck through, says "Booked" and is disabled, and the past slot says "Past" and is disabled.
- AC-16 (REQ-13): Given the appointments, doctors or patients list is still loading, when the page renders, then skeleton rows show and no "Loading…" text is visible.
- AC-17 (REQ-14): Given the doctor detail or the patient edit page is still loading, when the page renders, then a skeleton block shows and a screen-reader-only polite "Loading…" can be found.
- AC-18 (REQ-15): Given a patient search returns nothing, when the list renders, then one line "No patients match." shows and no skeleton row remains.
- AC-19 (REQ-16, REQ-17): Given appointment totals of 1477, 1 and 0, when the list renders, then it reads "1,477 appointments", "1 appointment" and "0 appointments".
- AC-20 (REQ-16): Given a patient total of 147700, when the list renders, then it reads "1,47,700 patients" (en-IN), not "147,700 patients".
- AC-21 (REQ-17): Given a doctor with one appointment outside their availability, when the doctor page renders, then the notice reads "1 appointment falls outside the current availability".
- AC-22 (REQ-18): Given every screen, including past slots and muted text, when contrast is checked, then every pair meets WCAG 2.2 AA.
- AC-23 (REQ-19): Given every screen, when the user tabs through it, then every focused control shows a visible focus ring, including sidebar links, tiles, table links, pagination, picker parts, slots, summary links and buttons.
- AC-24 (REQ-20): Given every screen, when each interactive target is measured (sidebar links, tiles, table links, pagination, picker options, "Change", slots, summary links, buttons), then each is at least 24 px by 24 px.
- AC-25 (REQ-21): Given the diff, when it is compared with the base, then App.tsx routes, api/, db/ and web/src/api/client.ts are unchanged.
- AC-26 (REQ-22): Given the diff, when it is compared with the base, then web/package.json and package-lock.json are byte-identical and no font, icon or UI-kit import is added.
- AC-27 (REQ-16): Given dashboard data with upcoming 1477 and patients 147700, when the dashboard renders, then the tiles read "1,477" and "1,47,700" (en-IN), not the raw numbers.

## Overview
The work is all in the web module. The pages keep their state and handlers and change only their markup, classes and text. The dashboard renders two labelled groups in a seven-column row; the second group's heading follows the Period selector (A-01), so the selector and its links behave as before. A new ErrorSummary component reads the fields map the forms already keep, so client-side and API field errors show the same way (A-07). The picker and SlotPicker change their markup and add state text, and their logic is left alone. Loading gets row and block skeleton variants that keep a screen-reader-only live "Loading…" (A-06). A count helper in format.ts handles en-IN grouping and plurals (A-03). The styles reuse the HMS-48 tokens and fix the --faint contrast and the button.link target size.

Trade-offs:
- The period-following heading keeps the label true to the selector.
- Short labels need the tests updated.
- Visible state words make slots wider.
- The plural helper covers English only, which is all the app uses.

## Components
- CO-1 Dashboard groups and tiles — changed — serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-16 and AC-1 to AC-5, AC-27.
- CO-2 Styles — changed — serves REQ-4, REQ-5, REQ-10, REQ-12, REQ-13, REQ-14, REQ-18, REQ-19, REQ-20 and AC-4, AC-5, AC-12, AC-15, AC-16, AC-17, AC-22, AC-23, AC-24.
- CO-3 ErrorSummary and Field error ids — new (web/src/components/ErrorSummary.tsx) — serves REQ-8, REQ-9 and AC-9, AC-10, AC-11.
- CO-4 Form pages (sections and summary) — changed — serves REQ-6, REQ-7, REQ-8, REQ-9 and AC-6 to AC-11.
- CO-5 Picker restyle — changed — serves REQ-10, REQ-11, REQ-20 and AC-12, AC-13, AC-14.
- CO-6 SlotPicker state markers — changed — serves REQ-12 and AC-15.
- CO-7 Loading skeletons — changed — serves REQ-13, REQ-14 and AC-16, AC-17.
- CO-8 Count formatting helper and its callers — changed — serves REQ-15, REQ-16, REQ-17 and AC-18 to AC-21, AC-27.

Resolved review findings:
- F-1: Dashboard tile values now use the en-IN count format, checked by AC-27 with values of 1,477 and above.
- F-2: AC-23 and AC-24 now cover every screen and name tiles, table links, sidebar links and pagination.
- CO-9 Routes, API client and manifests — existing — serves REQ-21, REQ-22 and AC-25, AC-26.

Endpoints:
None. No endpoint is new or changed (REQ-21).
