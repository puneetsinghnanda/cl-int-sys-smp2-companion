---
schema: change.v1
run_id: run_01M9W84R30VVZPTZKP41FWFW36
step: impl
attempt: 2
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/plan.md, sha256: 4985db95495f34cc935f3dd384ade1942903b392bfc0fbe3aef3cc840b76f297}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: cc7a2b7f50aeaecca17f2c9889365eda88bbcabf
    head_sha: a753c5c38c8463e1766c0e32490cc535f3ea95f1
    diff_sha256: 07ff7491d19d3ccf814d3f13a0b5c3ac1054640cee2544165e2d0bfe5ee27464
    files:
      - web/src/__tests__/DashboardPage.test.tsx
      - web/src/components/ErrorSummary.tsx
      - web/src/components/Field.tsx
      - web/src/components/Loading.tsx
      - web/src/components/Picker.tsx
      - web/src/components/SlotPicker.tsx
      - web/src/lib/format.ts
      - web/src/pages/AppointmentsPage.tsx
      - web/src/pages/BookAppointmentPage.tsx
      - web/src/pages/DashboardPage.tsx
      - web/src/pages/DoctorDetailPage.tsx
      - web/src/pages/DoctorFormPage.tsx
      - web/src/pages/PatientFormPage.tsx
      - web/src/pages/PatientsPage.tsx
      - web/src/styles.css
resolves:
  - {id: F-1, how: "The doctor form wraps the availability editor in a focusable element with id field-availability, so the summary link lands on it."}
claims:
  - {id: C1, text: "The dashboard tiles are built in `DashboardPage`, which CO-1 changes.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DashboardPage.tsx:DashboardPage"]}
  - {id: C2, text: "The labelled form control `Field` gains an optional fixed id so the error summary can link to it.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Field.tsx:Field"]}
  - {id: C3, text: "The doctor and patient `Picker` gains a search-styled input, option rows and an optional input id.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Picker.tsx:Picker"]}
  - {id: C4, text: "`SlotPicker` adds the check mark and the Booked and Past words.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/SlotPicker.tsx:SlotPicker"]}
  - {id: C5, text: "The shared `Loading` component now draws skeleton rows with a screen-reader-only Loading text.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Loading.tsx:Loading"]}
  - {id: C6, text: "The count helpers sit next to `rupees` in web/src/lib/format.ts and use the same en-IN locale.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/lib/format.ts:rupees"]}
  - {id: C7, text: "The book form `BookAppointmentPage` gets the Who, When and Details sections and the error summary.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/BookAppointmentPage.tsx:BookAppointmentPage"]}
  - {id: C8, text: "The patient form `PatientFormPage` gets four sections and the error summary.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientFormPage.tsx:PatientFormPage"]}
  - {id: C9, text: "The doctor form `DoctorFormPage` gets three sections and the error summary.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorFormPage.tsx:DoctorFormPage"]}
  - {id: C10, text: "`AppointmentsPage` writes its total with the plural helper.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/AppointmentsPage.tsx:AppointmentsPage"]}
  - {id: C11, text: "`PatientsPage` writes its total with the plural helper.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/PatientsPage.tsx:PatientsPage"]}
  - {id: C12, text: "`DoctorDetailPage` writes the outside-availability notice with the plural helper.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorDetailPage.tsx:DoctorDetailPage"]}
  - {id: C13, text: "The plan adds the new component `ErrorSummary` in web/src/components.", cites: ["artifacts/HMS-49/run_01M9W84R30VVZPTZKP41FWFW36/plan.md#item:CO-3"]}
  - {id: C14, text: "API errors carry an optional per-field map (`fields`), which feeds the summary.", cites: ["context/conventions.md#errors"]}
  - {id: C15, text: "All changed files are in the `web` module.", cites: ["context/generated/module-map.json#module:sample-system:web"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22]
assumed: [REQ-7, REQ-13]
unknown: []
questions: []
summary: "Restyles the web app only: dashboard tiles in an All time group and a period group that fit one row from 1280 px, with en-IN counts and muted zeros. The three forms get sections and an error summary that links to the fields, and the banner is kept only for non-field errors. The picker looks like a search field with a list of options, slots show a check mark or the words Booked and Past, and loading shows skeleton rows. Counts get en-IN grouping and correct plurals, and contrast and target-size fixes land in styles.css. No route, API, data or dependency changes."
---
# Change: HMS-49

## Summary
- **CO-1 Dashboard** (`DashboardPage.tsx`): two groups, "All time" (Patients, Doctors, Upcoming) and a second group headed by the selected period (A-01). The second group holds "Appointments today", Completed, Cancelled and No-shows (A-02). Values are grouped en-IN with `formatCount` (A-03), and a zero value gets the muted `tile-zero` class. Links, the Period selector and its data are unchanged.
- **CO-2 Styles** (`styles.css`):
  - From 1280 px the two groups sit side by side, with 3 and 4 tile columns, so the seven tiles share one row.
  - Slot states: a disabled slot is no longer faded with opacity; past text moves from `--faint` to `--muted` with a dashed border; only the booked time is struck through; the selected slot gets a 3 px border and bold text.
  - The picker gets search and option-row styles.
  - `button.link` and table links get a minimum 24 px target.
  - New styles for form sections, the error summary and the skeleton, with the animation turned off under reduced motion.
  - Every value uses the existing tokens, so the HMS-48 stylesheet tests still hold.
- **CO-3 ErrorSummary** (new, `components/ErrorSummary.tsx`): lists every field error, from the form's own checks or the API's `fields` map, in form order. Each entry links to the control `field-<key>` and focuses it. The summary takes focus when its errors change. `Field` accepts a fixed `id` so the links have a target.
- **CO-4 Forms:**
  - Book: Who, When, Details.
  - Patient: Personal details (with Status when editing), Contact, Emergency contact, Medical history.
  - Doctor: Profile, Contact, Practice.
  - Resolves F-1: The doctor form wraps the availability editor in a focusable element with id field-availability, so the summary link lands on it.
  - In all three forms, an API error that has field errors goes to the fields and the summary. The `ErrorBanner` shows only errors with no fields (A-07).
- **CO-5 Picker:** a search-type input (`picker-search`) and option buttons (`picker-option`) replace the underlined links. Its state, search, selection and "Change" logic are untouched.
- **CO-6 SlotPicker:** a ✓ on the selected slot, and the words "Booked" and "Past". They are `aria-hidden`, so the accessible name stays the time, and disabled, aria-pressed and title still carry the state.
- **CO-7 Loading:** five skeleton bars and a screen-reader-only polite "Loading…" (A-06). List, detail and form pages all use this one component, so no page needed an edit for it.
- **CO-8 Counts:** `countOf` in `format.ts` writes "1 appointment" or "1,477 appointments". It is used in the appointments list, the patients list and the doctor page's outside-availability notice, which also says "falls" for one.

## Changes
- web/src/pages/DashboardPage.tsx — CO-1
- web/src/__tests__/DashboardPage.test.tsx — CO-1: the test finds the patients tile by its new short label "Patients". The test is renamed "…(HMS-49 REQ-3 short labels)", as A-02 asks.
- web/src/styles.css — CO-2
- web/src/components/ErrorSummary.tsx (new) — CO-3
- web/src/components/Field.tsx — CO-3 (optional fixed `id`)
- web/src/pages/BookAppointmentPage.tsx — CO-4, CO-3
- web/src/pages/PatientFormPage.tsx — CO-4, CO-3
- web/src/pages/DoctorFormPage.tsx — CO-4, CO-3
- web/src/components/Picker.tsx — CO-5
- web/src/components/SlotPicker.tsx — CO-6
- web/src/components/Loading.tsx — CO-7
- web/src/lib/format.ts — CO-8
- web/src/pages/AppointmentsPage.tsx — CO-8
- web/src/pages/PatientsPage.tsx — CO-8
- web/src/pages/DoctorDetailPage.tsx — CO-8

## Known
- REQ-1, REQ-2, REQ-3, REQ-4, REQ-5: built in CO-1 and CO-2 from the plan and A-01, A-02.
- REQ-6: labels stay above fields; `Field` still renders the label before the control.
- REQ-8, REQ-9: errors appear under each field as before, plus the ErrorSummary (A-07).
- REQ-10, REQ-11: the Picker is restyled; its handlers and state are unchanged.
- REQ-12: SlotPicker markers per A-04.
- REQ-14: one Loading component serves detail and form pages, per A-06.
- REQ-15: the existing one-line empty messages are kept, and the skeleton disappears when the data arrives.
- REQ-16, REQ-17: `formatCount` and `countOf` use en-IN per A-03.
- REQ-18: past slots use `--muted` instead of `--faint`, disabled slots are not faded, and the new text uses existing AA-tested tokens.
- REQ-19: the global `:focus-visible` ring applies to the new links and buttons. The summary is focused programmatically.
- REQ-20: `button.link` and table links now have a 24 px minimum; picker options are `--control-h` tall.
- REQ-21: no route, API client, API or db file changed.
- REQ-22: no package file changed and no import was added beyond the app's own modules.

## Assumed
- REQ-7: A-05 does not place the doctor form's availability editor. It keeps its own "Weekly availability" fieldset after Practice, as before. The basis is the open plan question runs/run_01M9W84R30VVZPTZKP41FWFW36/open-questions.md#q-01; the tech lead can move it under Practice.
- REQ-13: the skeleton shows five bars and pulses about once a second. The plan fixes neither number. A few bars suggest rows without a page-height placeholder.

## Unknown
None.

## Open questions
None new. The plan's non-blocking question about the availability editor's place (runs/run_01M9W84R30VVZPTZKP41FWFW36/open-questions.md#q-01) is still open for the tech lead. The code follows the default described under Assumed.
