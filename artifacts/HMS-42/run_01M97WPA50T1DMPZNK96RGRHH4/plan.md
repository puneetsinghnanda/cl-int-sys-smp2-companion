---
schema: change-plan.v1
run_id: run_01M97WPA50T1DMPZNK96RGRHH4
step: plan
attempt: 1
skill: change-plan@1.0.0
inputs:
  - {path: artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md, sha256: 0628a89078b26d9494b63dc2fe42001476384c779a1f58cc2cf24d8f6170e172}
  - {path: context/intent-baseline.md, sha256: 9bfd821aeb2fb9524863e346707e049e4fcfb949a6e55b90223a79194946a215}
  - {path: context/glossary.md, sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor list is the `DoctorsPage` component; the plan changes it as it stands at the pinned SHA.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "runs/run_01M97WPA50T1DMPZNK96RGRHH4/ide-answers.md#a-01"]}
  - {id: C2, text: "The doctor list loads its rows through `doctorsWithToday`.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
  - {id: C3, text: "`doctorsWithToday` calls the existing doctors list endpoint with `with_today`.", cites: ["sample-system:web/src/api/client.ts#L61"]}
  - {id: C4, text: "Every list response carries a `total` of all matches, beside items, page and page_size.", cites: ["context/conventions.md#lists"]}
  - {id: C5, text: "The patient list count is announced to screen readers through `aria-live=\"polite\"`.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C6, text: "The patient list count is a paragraph styled with the `muted` class.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: C7, text: "The patient list count reads `1 patient` for one match and the total plus \"patients\" otherwise.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]}
  - {id: C8, text: "Changing a search or filter on the doctor list drops the page parameter with `next.delete('page')`, so a new search starts on page one.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: C9, text: "The doctor list filters by `departmentId` from the URL search parameters.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L21"]}
  - {id: C10, text: "The web app talks to the API only through `web/src/api/client.ts`.", cites: ["context/architecture.md#components"]}
  - {id: C11, text: "The doctor list page already has a test file, `web/src/__tests__/DoctorsPage.test.tsx`.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
  - {id: C12, text: "The doctors list endpoint is served from `api/src/routes/doctors.ts`.", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8]
assumed: []
unknown: []
requirements:
  - {id: REQ-1, title: Total matches above the doctor table, type: functional, status: known, statement: "Above the doctor table, the page shows the `total number of doctors` that match the current search and filters across all pages, not only the current page.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L20-L21"]}
  - {id: REQ-2, title: Singular text for one match, type: functional, status: known, statement: "When the total is 1, the text reads `1 doctor`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L22"]}
  - {id: REQ-3, title: Plural text for any other total, type: functional, status: known, statement: "When the total is not 1, the text reads \"<total> doctors\", for example `0 doctors`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L22-L23"]}
  - {id: REQ-4, title: Count follows search and filter changes, type: functional, status: known, statement: "When a search or filter changes the results, the count `shows the new total`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L24"]}
  - {id: REQ-5, title: Same style as the patient list count, type: constraint, status: known, statement: "The count uses the `same style` as the count on the patient list.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L25"]}
  - {id: REQ-6, title: Same screen-reader announcement as the patient list count, type: non-functional, status: known, statement: "The count uses the same `screen-reader announcement` as the count on the patient list.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L25"]}
  - {id: REQ-7, title: Rest of the doctor list unchanged, type: constraint, status: known, statement: "The `rest of the doctor list is unchanged`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L26"]}
  - {id: REQ-8, title: No API or database change, type: constraint, status: known, statement: "The change makes `no API or database change`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L26"]}
unknowns: []
questions: []
glossary:
  - {term: Front-desk staff, found: true}
  - {term: Inactive, found: true}
  - {term: doctor list, found: false, definition: "The Doctors page (`DoctorsPage`): doctors 20 per page by name, filtered by department, specialization and status, searched by name or code (PRD DOC-2)."}
acceptance_criteria:
  - {id: AC-1, reqs: [REQ-1, REQ-3], text: "Given 25 doctors match the current search and filters and the first page lists the 1st to 20th of them, when the doctor list loads, then the text above the table reads `25 doctors`, not the number of rows on the page.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L22-L23"]}
  - {id: AC-2, reqs: [REQ-1], text: "Given 25 doctors match and the list shows the first page, when the user moves to the next page (the 21st to 25th doctors), then the text above the table still reads `25 doctors`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L20-L21"]}
  - {id: AC-3, reqs: [REQ-2], text: "Given exactly one doctor matches the current search and filters, when the doctor list loads, then the text above the table reads `1 doctor` (not \"1 doctors\").", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L22"]}
  - {id: AC-4, reqs: [REQ-3], text: "Given no doctor matches the current search and filters, when the doctor list loads, then the text above the table reads `0 doctors`.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L23"]}
  - {id: AC-5, reqs: [REQ-4, REQ-2], text: "Given the doctor list shows `25 doctors` with no search, when the user types a search that matches exactly one doctor, then the text changes to \"1 doctor\".", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L24"]}
  - {id: AC-6, reqs: [REQ-4, REQ-1], text: "Given the doctor list shows 25 doctors on its second page, when the user selects a department whose response total is 3, then the text reads `3 doctors` and the list is back on its first page.", cites: ["artifacts/HMS-42/run_01M97WPA50T1DMPZNK96RGRHH4/ticket.md#L24", "sample-system:web/src/pages/DoctorsPage.tsx#L32"]}
  - {id: AC-7, reqs: [REQ-5], text: "Given the doctor list shows its count, when the page is rendered, then the count is a paragraph with the `muted` class, the same element and class as the patient list count.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-8, reqs: [REQ-6, REQ-4], text: "Given the doctor list shows its count, when a filter changes the total, then the count element is an `aria-live=\"polite\"` region whose text becomes the new total, as on the patient list.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]}
  - {id: AC-9, reqs: [REQ-7], text: "Given doctors match the current search, when the doctor list loads, then the table keeps its columns (Code, Name, Specialization, Department, Fee, Status, `Today`) and the pagination below it is unchanged.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L13"]}
  - {id: AC-10, reqs: [REQ-7], text: "Given no doctor matches the current search, when the doctor list loads, then the existing empty-list message `No doctors match.` still shows below the table.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]}
  - {id: AC-11, reqs: [REQ-8], text: "Given the change is built, when the doctor list loads, then the page makes the same single request through `doctorsWithToday` as before and no file under api/ or db/ changes.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]}
components:
  - {id: CO-1, name: DoctorsPage match count, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10, AC-11], trade_off: "Copy the patient list's count markup instead of extracting a shared component: one small duplicate, no change to PatientsPage.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage", "runs/run_01M97WPA50T1DMPZNK96RGRHH4/ide-answers.md#a-01"]}
  - {id: CO-2, name: DoctorsPage count tests, module: "module:sample-system:web", change: changed, serves: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-8, AC-9, AC-10], trade_off: "Extend the existing page test file rather than add a new one: keeps the doctor list tests in one place.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/__tests__/DoctorsPage.test.tsx:renderPage"]}
endpoints:
  - {id: EP-1, method: GET, path: /api/doctors, change: existing, component: CO-1, serves: [REQ-1, REQ-8, AC-11], trade_off: "Read the total the list response already returns instead of adding a count endpoint: no API change, one request per page.", fields: [], cites: ["context/generated/api-inventory.json#http:GET:/api/doctors"]}
answers:
  - {id: A-01, kind: question, about: Q-01, answer: "Plan it at pinned SHA (proposed default)", decides: [CO-1, C1]}
---
# Change plan: HMS-42

## Summary
HMS-42 asks the doctor list to show, above its table, how many doctors match the current search and filters across all pages, with "1 doctor" for one match and "<total> doctors" otherwise. The count must update when the search or filters change, look and announce like the patient list's count, and leave the rest of the list, the API and the database untouched. The list response already returns `total` (C4), so this is a web-only change to `DoctorsPage`. The main risk is overlap: the engineer's local checkout already carries the same count under ticket HMS-41, which is not in the pinned SHA; per A-01 this plan is written against the pinned SHA, and implement must reconcile with HMS-41 if that change lands first.

## Requirements
- REQ-1 Total matches above the doctor table (known): above the doctor table, show the total number of doctors that match the current search and filters across all pages.
- REQ-2 Singular text for one match (known): a total of 1 reads "1 doctor".
- REQ-3 Plural text for any other total (known): any other total reads "<total> doctors", for example "0 doctors".
- REQ-4 Count follows search and filter changes (known): when a search or filter changes the results, the count shows the new total.
- REQ-5 Same style as the patient list count (known): the count uses the same style as the patient list count.
- REQ-6 Same screen-reader announcement as the patient list count (known): the count is announced the same way as the patient list count.
- REQ-7 Rest of the doctor list unchanged (known): nothing else on the doctor list changes.
- REQ-8 No API or database change (known): the change touches neither the API nor the database.

## Known
- REQ-1: ticket acceptance criterion 1 (ticket L20-L21).
- REQ-2: ticket acceptance criterion 2, singular case (ticket L22).
- REQ-3: ticket acceptance criterion 2, other totals (ticket L22-L23).
- REQ-4: ticket acceptance criterion 3 (ticket L24).
- REQ-5: ticket acceptance criterion 4, style; the patient count is a `muted` paragraph (C6).
- REQ-6: ticket acceptance criterion 4, announcement; the patient count is an `aria-live="polite"` region (C5).
- REQ-7: ticket acceptance criterion 5, first half (ticket L26).
- REQ-8: ticket acceptance criterion 5, second half (ticket L26); the total is already in the list response (C4).

## Assumed
None.

## Unknown
None.

## Open questions
None open.

Answered in the IDE:
- A-01 (Q-01, answered by the engineer): HMS-42 duplicates the count that ticket HMS-41 adds in the local checkout but not at the pinned SHA; how should this run treat it? Answer: "Plan it at pinned SHA (proposed default)". Decides CO-1 and C1. No mismatch with the ticket, baseline or inputs.

Glossary follow-ups:
- doctor list (not in glossary): the Doctors page (`DoctorsPage`): doctors 20 per page by name, filtered by department, specialization and status, searched by name or code (PRD DOC-2).

## Out of scope
- Reconciling with the HMS-41 change in the local checkout: per A-01 the plan targets the pinned SHA; implement handles any merge overlap.
- A count while the list is loading or after a load error: the patient list shows its count only once the list data has arrived, and the doctor list follows it (REQ-5, REQ-6).
- Extracting a shared count component for the patient and doctor lists: not asked for, and it would change the patient list.
- The dashboard's doctor tile: not part of this ticket.

## Acceptance criteria
- AC-1 (REQ-1, REQ-3): Given 25 doctors match the current search and filters and the first page lists the 1st to 20th of them, when the doctor list loads, then the text above the table reads "25 doctors", not the number of rows on the page.
- AC-2 (REQ-1): Given 25 doctors match and the list shows the first page, when the user moves to the next page (the 21st to 25th doctors), then the text above the table still reads "25 doctors".
- AC-3 (REQ-2): Given exactly one doctor matches the current search and filters, when the doctor list loads, then the text above the table reads "1 doctor" (not "1 doctors").
- AC-4 (REQ-3): Given no doctor matches the current search and filters, when the doctor list loads, then the text above the table reads "0 doctors".
- AC-5 (REQ-4, REQ-2): Given the doctor list shows "25 doctors" with no search, when the user types a search that matches exactly one doctor, then the text changes to "1 doctor".
- AC-6 (REQ-4, REQ-1): Given the doctor list shows 25 doctors on its second page, when the user selects a department whose response total is 3, then the text reads "3 doctors" and the list is back on its first page.
- AC-7 (REQ-5): Given the doctor list shows its count, when the page is rendered, then the count is a paragraph with the `muted` class, the same element and class as the patient list count.
- AC-8 (REQ-6, REQ-4): Given the doctor list shows its count, when a filter changes the total, then the count element is an `aria-live="polite"` region whose text becomes the new total, as on the patient list.
- AC-9 (REQ-7): Given doctors match the current search, when the doctor list loads, then the table keeps its columns (Code, Name, Specialization, Department, Fee, Status, Today) and the pagination below it is unchanged.
- AC-10 (REQ-7): Given no doctor matches the current search, when the doctor list loads, then the existing empty-list message "No doctors match." still shows below the table.
- AC-11 (REQ-8): Given the change is built, when the doctor list loads, then the page makes the same single request through `doctorsWithToday` as before and no file under api/ or db/ changes.

## Overview
`DoctorsPage` already loads its rows through `doctorsWithToday` (C2), which calls the existing doctors list endpoint (C3, C12), and every list response carries `total` (C4). The change adds one paragraph between the filters and the table that renders "1 doctor" or "<total> doctors" from that `total`, styled `muted` and marked `aria-live="polite"` exactly like the patient list count (C5, C6, C7). Because the page reloads the list whenever a search or filter changes the URL, and a change resets the page (C8, C9), the count follows without extra state. Trade-offs: the count markup is copied from the patient list instead of being extracted into a shared component, which keeps the patient list unchanged at the cost of a small duplicate; the total is read from the existing response instead of a new count endpoint, which keeps the API unchanged (REQ-8). Tests go in the existing `DoctorsPage` test file (C11). Per A-01 the change is planned on `DoctorsPage` as it stands at the pinned SHA (C1).

## Components
- CO-1 DoctorsPage match count — changed (module:sample-system:web, `web/src/pages/DoctorsPage.tsx`); serves REQ-1 to REQ-8, AC-1 to AC-11.
- CO-2 DoctorsPage count tests — changed (module:sample-system:web, `web/src/__tests__/DoctorsPage.test.tsx`); serves REQ-1 to REQ-7, AC-1 to AC-10.

Endpoints:
- EP-1 GET /api/doctors — existing (component CO-1; serves REQ-1, REQ-8, AC-11). No new or changed fields; the page reads the existing `total`.
