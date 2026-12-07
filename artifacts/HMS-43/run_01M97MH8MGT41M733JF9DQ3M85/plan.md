---
schema: change-plan.v1
run_id: run_01M97MH8MGT41M733JF9DQ3M85
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md, sha256: 9746e2421acb317e4a5fd66dfb459896a974c7d169efcc9f288b9fbbc281f932}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list is rendered by `DoctorsPage`", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "The doctor page loads its list with `doctorsWithToday`", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C3, text: "`doctorsWithToday` returns a `Page<DoctorListRow>`", cites: ["sample-system:web/src/api/client.ts#L60-L61"]}
  - {id: C4, text: "Lists answer with a `total` next to the page of items", cites: ["context/conventions.md#lists"]}
  - {id: C5, text: "The patient list count is a paragraph with `aria-live=\"polite\"` and the muted class", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54-L56"]}
  - {id: C6, text: "The doctor page already passes `list.data.total` to its pagination", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L92"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total above the table, type: functional, status: known, statement: "Above the doctor table, the page shows the `total` number of doctors that match the current search and filters, across all pages.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L20-L21"]}
  - {id: REQ-2, title: Count wording, type: functional, status: known, statement: "The text is `1 doctor` when the total is 1, otherwise \"<total> doctors\".", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L22-L23"]}
  - {id: REQ-3, title: Count follows search and filters, type: functional, status: known, statement: "When a search or filter changes the results, the count shows the `new total`.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L24"]}
  - {id: REQ-4, title: Same style and announcement, type: non-functional, status: known, statement: "The count uses the same style and `screen-reader` announcement as the patient list count.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L25"]}
  - {id: REQ-5, title: Rest of the list unchanged, type: constraint, status: known, statement: "The rest of the doctor list is `unchanged`.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L26"]}
  - {id: REQ-6, title: No API or database change, type: constraint, status: known, statement: "No `API or database` change is made.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L26"]}
unknowns: []
questions: []
glossary:
  - {term: Front-desk staff, found: true}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-2], text: "Given 25 doctors match and the list shows 20 doctors on each page, when staff open the second page, then the text above the table is \"25 doctors\", not the number of rows on that page.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L16", "artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L20-L23"]}
  - {id: AC-2, reqs: [REQ-2], text: "Given exactly 1 doctor matches, when the list is shown, then the count reads \"1 doctor\".", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L22"]}
  - {id: AC-3, reqs: [REQ-1, REQ-2], text: "Given no doctor matches, when the list is shown, then the count reads \"0 doctors\" and the existing \"No doctors match.\" message is still shown.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L23", "sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: AC-4, reqs: [REQ-3], text: "Given the count reads \"25 doctors\", when staff change a search or filter so that 1 doctor matches, then the count reads \"1 doctor\".", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L22-L24"]}
  - {id: AC-5, reqs: [REQ-4], text: "Given the doctor list has loaded, when the count element is inspected, then it is a paragraph with class muted and aria-live=\"polite\", as on the patient list.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54-L56"]}
  - {id: AC-6, reqs: [REQ-5], text: "Given matching doctors, when the list is shown, then the table columns Code, Name, Specialization, Department, Fee, Status and Today and the pagination behave as before.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L68-L74", "sample-system:web/src/pages/DoctorsPage.tsx#L92"]}
  - {id: AC-7, reqs: [REQ-6], text: "Given the finished change, when its diff is inspected, then no file of the API or the database is changed.", cites: ["artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/ticket.md#L26"]}
components:
  - {id: CO-1, name: DoctorsPage count line, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7], trade_off: "Copy the patient page's inline paragraph rather than add a shared component, keeping the patient page untouched.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
endpoints: []
answers: []
---
# Change plan: HMS-43
## Summary
The ticket asks for a count of matching doctors above the doctor table, worded and styled like the patient list count. The total is already in the list response, so only the web page changes. The main risk is showing the number of rows on the current page instead of the total. No question was open and nothing was assumed.

## Requirements
- REQ-1, Total above the table (known): above the doctor table, show the total of doctors matching the current search and filters, across all pages.
- REQ-2, Count wording (known): "1 doctor" when the total is 1, otherwise "<total> doctors".
- REQ-3, Count follows search and filters (known): a changed result shows the new total.
- REQ-4, Same style and announcement (known): as the patient list count.
- REQ-5, Rest of the list unchanged (known).
- REQ-6, No API or database change (known).

## Known
- REQ-1: stated in the ticket.
- REQ-2: stated in the ticket.
- REQ-3: stated in the ticket.
- REQ-4: stated in the ticket.
- REQ-5: stated in the ticket.
- REQ-6: stated in the ticket.

## Assumed
None

## Unknown
None

## Open questions
None. No question was needed.

## Out of scope
- Changes to the patient list.
- A shared count component.

## Acceptance criteria
- AC-1 (REQ-1, REQ-2): Given 25 doctors match and the list shows 20 doctors on each page, when staff open the second page, then the text above the table is "25 doctors", not the number of rows on that page.
- AC-2 (REQ-2): Given exactly 1 doctor matches, when the list is shown, then the count reads "1 doctor".
- AC-3 (REQ-1, REQ-2): Given no doctor matches, when the list is shown, then the count reads "0 doctors" and the existing "No doctors match." message is still shown.
- AC-4 (REQ-3): Given the count reads "25 doctors", when staff change a search or filter so that 1 doctor matches, then the count reads "1 doctor".
- AC-5 (REQ-4): Given the doctor list has loaded, when the count element is inspected, then it is a paragraph with class muted and aria-live="polite", as on the patient list.
- AC-6 (REQ-5): Given matching doctors, when the list is shown, then the table columns Code, Name, Specialization, Department, Fee, Status and Today and the pagination behave as before.
- AC-7 (REQ-6): Given the finished change, when its diff is inspected, then no file of the API or the database is changed.

## Overview
`DoctorsPage` gets one paragraph above the table that renders the response `total`, the same value its pagination already uses. As on the patient page, it sits inside the loaded-data block, so no count shows before the first response or after a failed load. The inline paragraph is copied rather than shared, so the patient page stays untouched.

## Components
- CO-1, DoctorsPage count line, changed (`web/src/pages/DoctorsPage.tsx`): serves REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7.

Endpoints:
- None. The existing doctor list response is used as it is.
