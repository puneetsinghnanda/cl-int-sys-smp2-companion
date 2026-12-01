---
schema: stories.v1
run_id: run_01M8RGZEH0YN59RJT00G8BZC9Z
step: split
attempt: 1
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-41/run_01M8RGZEH0YN59RJT00G8BZC9Z/req.md
    sha256: 0944e480c7827c4d0c6884639b130073d830e5b74c792ee623fd338563d295f2
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The user confirmed that the count appears only once the list has loaded: `Yes, confirm`."
    cites: ["runs/run_01M8RGZEH0YN59RJT00G8BZC9Z/ide-answers.md#a-01"]
  - id: C2
    text: "The doctor list shows `No doctors match.` when no row matches."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]
  - id: C3
    text: "The doctor list status filter offers `INACTIVE` as well as Active."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L58"]
  - id: C4
    text: "The patient list count is announced with `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C5
    text: "The patient list count uses the `className=\"muted\"` style."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C6
    text: "The doctor list can be filtered by `departmentId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L21"]
  - id: C7
    text: "The doctor list shows `<Loading />` while the first response is pending."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L62"]
  - id: C8
    text: "The doctor list shows an `ErrorBanner` when loading fails."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L61"]
  - id: C9
    text: "The doctor list can be filtered by `specializationId`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L22"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
stories:
  - id: S-1
    title: See how many doctors match, above the doctor table
    trace: [REQ-1, REQ-2, REQ-3, REQ-10]
    acceptance_criteria:
      - id: AC1
        text: "Given 25 doctors match the current search and filters, more than fit on one page, when staff open the second page of the doctor list, then the text above the table reads 25 doctors (the total over all pages, not the number of rows on the second page)."
      - id: AC2
        text: "Given exactly one doctor matches the current search, when the doctor list loads, then the text above the table reads 1 doctor (singular, no s)."
      - id: AC3
        text: "Given no doctor matches the current search, when the doctor list loads, then the text above the table reads 0 doctors and the existing No doctors match. message is still shown below the table."
      - id: AC4
        text: "Given the doctor list response has not arrived yet on first load, when the page shows its loading indicator, then no doctor count is shown."
      - id: AC5
        text: "Given loading the doctor list fails, when the error banner is shown, then no doctor count is shown."
  - id: S-2
    title: Count follows search and filter changes
    trace: [REQ-4]
    acceptance_criteria:
      - id: AC1
        text: "Given the doctor list shows 25 doctors with no search or filter, when staff pick a department that has exactly one doctor, then the count changes to 1 doctor."
      - id: AC2
        text: "Given the doctor list shows 25 doctors, when staff type a name search that no doctor matches, then the count changes to 0 doctors."
      - id: AC3
        text: "Given the doctor list holds both Active and Inactive doctors, when staff set the status filter to Inactive, then the count shows the number of Inactive doctors only, not the number of all doctors."
      - id: AC4
        text: "Given a department filter is set, when staff also pick a specialization, then the count shows the total of doctors matching both filters together."
      - id: AC5
        text: "Given staff are on the second page of 25 matching doctors, when they change the search, then the list returns to the first page and the count shows the new total for the new search."
  - id: S-3
    title: Count looks and is announced like the patient list count
    trace: [REQ-5, REQ-6]
    acceptance_criteria:
      - id: AC1
        text: "Given the doctor list and the patient list have both loaded, when staff compare the counts above each table, then the doctor count uses the same muted style as the patient count."
      - id: AC2
        text: "Given a screen reader is running on the doctor list, when a filter change updates the count, then the new count is announced politely, the same way as the patient list count (aria-live polite), without moving focus."
  - id: S-4
    title: Rest of the doctor list, the API and the database unchanged
    trace: [REQ-7, REQ-8, REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given the doctor list has an Active doctor with appointments today, when staff view the list, then the columns, the Today link, the filters and the pagination look and behave as before HMS-41."
      - id: AC2
        text: "Given the doctor list has an Inactive doctor, when staff view the list, then that row and its status badge look as before HMS-41."
      - id: AC3
        text: "Given the HMS-41 change is applied, when the doctors API response and the database migrations are compared with the base, then no API route or response field and no database migration has changed."
---
# Stories: HMS-41

## Stories

**S-1 See how many doctors match, above the doctor table** (traces REQ-1, REQ-2, REQ-3, REQ-10)
- AC1: Given 25 doctors match the current search and filters, more than fit on one page, when staff open the second page of the doctor list, then the text above the table reads 25 doctors (the total over all pages, not the number of rows on the second page).
- AC2: Given exactly one doctor matches the current search, when the doctor list loads, then the text above the table reads 1 doctor (singular, no s).
- AC3: Given no doctor matches the current search, when the doctor list loads, then the text above the table reads 0 doctors and the existing No doctors match. message is still shown below the table (C2).
- AC4: Given the doctor list response has not arrived yet on first load, when the page shows its loading indicator, then no doctor count is shown (C7, C1).
- AC5: Given loading the doctor list fails, when the error banner is shown, then no doctor count is shown (C8, C1).

**S-2 Count follows search and filter changes** (traces REQ-4)
- AC1: Given the doctor list shows 25 doctors with no search or filter, when staff pick a department that has exactly one doctor, then the count changes to 1 doctor (C6).
- AC2: Given the doctor list shows 25 doctors, when staff type a name search that no doctor matches, then the count changes to 0 doctors.
- AC3: Given the doctor list holds both Active and Inactive doctors, when staff set the status filter to Inactive, then the count shows the number of Inactive doctors only, not the number of all doctors (C3).
- AC4: Given a department filter is set, when staff also pick a specialization, then the count shows the total of doctors matching both filters together (C9).
- AC5: Given staff are on the second page of 25 matching doctors, when they change the search, then the list returns to the first page and the count shows the new total for the new search.

**S-3 Count looks and is announced like the patient list count** (traces REQ-5, REQ-6)
- AC1: Given the doctor list and the patient list have both loaded, when staff compare the counts above each table, then the doctor count uses the same muted style as the patient count (C5).
- AC2: Given a screen reader is running on the doctor list, when a filter change updates the count, then the new count is announced politely, the same way as the patient list count (aria-live polite), without moving focus (C4).

**S-4 Rest of the doctor list, the API and the database unchanged** (traces REQ-7, REQ-8, REQ-9)
- AC1: Given the doctor list has an Active doctor with appointments today, when staff view the list, then the columns, the Today link, the filters and the pagination look and behave as before HMS-41.
- AC2: Given the doctor list has an Inactive doctor, when staff view the list, then that row and its status badge look as before HMS-41 (C3).
- AC3: Given the HMS-41 change is applied, when the doctors API response and the database migrations are compared with the base, then no API route or response field and no database migration has changed.
- The empty-result message staying in place is covered by S-1 AC3.

## Known
- S-1: built from known REQ-1, REQ-2, REQ-3 (ticket acceptance criteria 1 and 2) and REQ-10 (confirmed by the user, A-01).
- S-2: built from known REQ-4 (ticket acceptance criterion 3).
- S-3: built from known REQ-5 and REQ-6 (ticket acceptance criterion 4); the patient list style and announcement are C4 and C5.
- S-4: built from known REQ-7, REQ-8 and REQ-9 (ticket acceptance criterion 5).

## Assumed
None.

## Unknown
None.

## Open questions
None.
