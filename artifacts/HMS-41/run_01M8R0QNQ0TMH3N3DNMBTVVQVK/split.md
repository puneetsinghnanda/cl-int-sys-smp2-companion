---
schema: stories.v1
run_id: run_01M8R0QNQ0TMH3N3DNMBTVVQVK
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/req.md
    sha256: fc8ba707a0793c58cb2d9456f921b68a7e7c266b77b2c9bc338a15169ea2ea64
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The count is the `total number of doctors` that match the search and filters."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/req.md#item:REQ-1"]
  - id: C2
    text: "A total of one reads `1 doctor`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/req.md#claim:C2"]
  - id: C3
    text: "Any other total reads `<total> doctors`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/req.md#claim:C3"]
  - id: C4
    text: "The doctor list shows `20 doctors per page`."
    cites: ["artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/req.md#claim:C7"]
  - id: C5
    text: "A doctor kept for history but `not offered for new use` is Inactive."
    cites: ["context/glossary.md#inactive"]
  - id: C6
    text: "A doctor has `one specialization` and one department."
    cites: ["context/data-model.md#doctors"]
  - id: C7
    text: "The user chose `Yes, confirm` for showing the error and no count when the list request fails."
    cites: ["runs/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ide-answers.md#a-01"]
  - id: C8
    text: "The user chose `Yes, confirm` for keeping the previous count until the new total arrives."
    cites: ["runs/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/ide-answers.md#a-02"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [S-1, S-2, S-3, S-4]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "S-3 AC5 now covers the first load: the same loading message as before and no count."
stories:
  - id: S-1
    title: See the total above the doctor table
    trace: [REQ-1, REQ-2, REQ-3]
    acceptance_criteria:
      - id: AC1
        text: "Given 25 doctors, more than the 20 doctors per page, and no search or filter, when front-desk staff open the first page, then \"25 doctors\" shows above the doctor table."
      - id: AC2
        text: "Given 25 doctors, so the second page holds the 21st to the 25th doctor, when front-desk staff open the second page, then the count above the table still reads \"25 doctors\"."
      - id: AC3
        text: "Given exactly 1 doctor matches the search, when the list shows, then the count reads \"1 doctor\"."
      - id: AC4
        text: "Given no doctor matches the search, when the list shows, then the count reads \"0 doctors\"."
      - id: AC5
        text: "Given 25 doctors of which the 25th is Inactive and the status filter is not set, when the list shows, then the Inactive doctor is counted and the count reads \"25 doctors\"."
  - id: S-2
    title: The count follows the search and each filter
    trace: [REQ-1, REQ-4]
    acceptance_criteria:
      - id: AC1
        text: "Given the second page of 25 doctors shows \"25 doctors\", when a search that matches 1 doctor is typed, then the count changes to \"1 doctor\"."
      - id: AC2
        text: "Given 25 doctors, a search matching the 1st to the 12th, so the count reads \"12 doctors\", and a department holding the 12th to the 25th, so only the 12th meets both, when that department is also chosen, then the count changes to \"1 doctor\"."
      - id: AC3
        text: "Given 25 doctors of which none has one specialization, when that specialization is chosen, then the count changes to \"0 doctors\"."
      - id: AC4
        text: "Given 25 doctors of which the 25th is Inactive, so 24 are Active, when the status filter is set to Active, then the count changes to \"24 doctors\"; when it is set to Inactive, then it changes to \"1 doctor\"."
      - id: AC5
        text: "Given a search that matches 1 doctor of 25 shows \"1 doctor\", when the search text is cleared, then the count changes back to \"25 doctors\"."
  - id: S-3
    title: The count while loading and after a failure
    trace: [REQ-1, REQ-7, REQ-10, REQ-11]
    acceptance_criteria:
      - id: AC1
        text: "Given the count reads \"25 doctors\" and the response to a new search has not arrived, when the page is viewed, then the count still reads \"25 doctors\"."
      - id: AC2
        text: "Given the count reads \"25 doctors\" and the response to a new search with 1 matching doctor is pending, when it arrives, then \"1 doctor\" replaces \"25 doctors\"."
      - id: AC3
        text: "Given the first doctor list request fails, when the page shows, then the error is shown and no count is shown."
      - id: AC4
        text: "Given the count reads \"25 doctors\", when the request after a filter change fails, then the error is shown and no count is shown."
      - id: AC5
        text: "Given the first doctor list request has not been answered, when the page shows, then the loading message is the same as before this change and no count, such as \"0 doctors\", is shown."
  - id: S-4
    title: Same look and announcement, nothing else changed
    trace: [REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given the patient list count and the doctor list count, when their text styles are compared, then both use the same style."
      - id: AC2
        text: "Given a screen reader is used, when the doctor count changes, then it is announced with the same announcement setting as the patient list count."
      - id: AC3
        text: "Given at least one doctor matches, when the list shows, then its search, filters, columns, rows and page controls are the same as before this change."
      - id: AC4
        text: "Given no doctor matches, when the list shows, then the empty-list message and page controls are the same as before this change."
      - id: AC5
        text: "Given the finished change, when it is compared with the base, then no API file and no database file differs."
---
# Stories: HMS-41

## Stories

### S-1 See the total above the doctor table
Traces: REQ-1, REQ-2, REQ-3
- AC1: Given 25 doctors, more than the 20 doctors per page, and no search or filter, when front-desk
  staff open the first page, then "25 doctors" shows above the doctor table.
- AC2: Given 25 doctors, so the second page holds the 21st to the 25th doctor, when front-desk staff
  open the second page, then the count above the table still reads "25 doctors".
- AC3: Given exactly 1 doctor matches the search, when the list shows, then the count reads "1 doctor".
- AC4: Given no doctor matches the search, when the list shows, then the count reads "0 doctors".
- AC5: Given 25 doctors of which the 25th is Inactive and the status filter is not set, when the list
  shows, then the Inactive doctor is counted and the count reads "25 doctors".

### S-2 The count follows the search and each filter
Traces: REQ-1, REQ-4
- AC1: Given the second page of 25 doctors shows "25 doctors", when a search that matches 1 doctor is
  typed, then the count changes to "1 doctor".
- AC2: Given 25 doctors, a search matching the 1st to the 12th, so the count reads "12 doctors", and a
  department holding the 12th to the 25th, so only the 12th meets both, when that department is also
  chosen, then the count changes to "1 doctor".
- AC3: Given 25 doctors of which none has one specialization, when that specialization is chosen, then
  the count changes to "0 doctors".
- AC4: Given 25 doctors of which the 25th is Inactive, so 24 are Active, when the status filter is set
  to Active, then the count changes to "24 doctors"; when it is set to Inactive, then it changes to
  "1 doctor".
- AC5: Given a search that matches 1 doctor of 25 shows "1 doctor", when the search text is cleared,
  then the count changes back to "25 doctors".

### S-3 The count while loading and after a failure
Traces: REQ-1, REQ-7, REQ-10, REQ-11
- AC1: Given the count reads "25 doctors" and the response to a new search has not arrived, when the
  page is viewed, then the count still reads "25 doctors".
- AC2: Given the count reads "25 doctors" and the response to a new search with 1 matching doctor is
  pending, when it arrives, then "1 doctor" replaces "25 doctors".
- AC3: Given the first doctor list request fails, when the page shows, then the error is shown and no
  count is shown.
- AC4: Given the count reads "25 doctors", when the request after a filter change fails, then the
  error is shown and no count is shown.
- AC5: Given the first doctor list request has not been answered, when the page shows, then the loading
  message is the same as before this change and no count, such as "0 doctors", is shown.
- Resolves F-1: S-3 AC5 now covers the first load: the same loading message as before and no count.

### S-4 Same look and announcement, nothing else changed
Traces: REQ-5, REQ-6, REQ-7, REQ-8, REQ-9
- AC1: Given the patient list count and the doctor list count, when their text styles are compared,
  then both use the same style.
- AC2: Given a screen reader is used, when the doctor count changes, then it is announced with the same
  announcement setting as the patient list count.
- AC3: Given at least one doctor matches, when the list shows, then its search, filters, columns, rows
  and page controls are the same as before this change.
- AC4: Given no doctor matches, when the list shows, then the empty-list message and page controls are
  the same as before this change.
- AC5: Given the finished change, when it is compared with the base, then no API file and no database
  file differs.

## Known
- S-1: built only from known requirements REQ-1, REQ-2 and REQ-3.
- S-2: built only from known requirements REQ-1 and REQ-4.
- S-3: built only from known requirements REQ-1, REQ-7, REQ-10 and REQ-11; the user confirmed REQ-10 and REQ-11.
- S-4: built only from known requirements REQ-5 to REQ-9.

## Assumed
None

## Unknown
None

## Open questions
None
