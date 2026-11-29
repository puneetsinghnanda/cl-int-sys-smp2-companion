---
schema: stories.v1
run_id: run_01M8M6HYCG60A9NQDZA1DKKF7C
step: split
attempt: 3
skill: story-split@1.5.0
inputs:
  - path: artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md
    sha256: 4ee87faf04c058dab019f4cd16988907b94fab9231c5fa12de8545fc93349dba
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The Settings page is the web route `/settings`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#claim:C1"]
  - id: C2
    text: "The doctor list is the web route `/doctors`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#claim:C2"]
  - id: C3
    text: "A `department` count on the Settings page links to the doctor list filtered to that department."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-1"]
  - id: C4
    text: "A `specialization` count on the Settings page links to the doctor list filtered to that specialization."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-2"]
  - id: C5
    text: "The linked doctor list leaves the status filter at `Any status`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-3"]
  - id: C6
    text: "The linked doctor list shows the `same number` of doctors as the Settings count, as its total across all pages."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-4"]
  - id: C7
    text: "A Doctors count of 0 is shown as `plain text`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-5"]
  - id: C8
    text: "The count link behaves the same for Active and `Inactive` entries."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-6"]
  - id: C9
    text: "The link's accessible name follows the example `3 doctors in Cardiology`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-7"]
  - id: C10
    text: "Apart from the count link, the Settings page is `unchanged`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-8"]
  - id: C11
    text: "The doctor list is unchanged; the link uses its `existing filters`."
    cites: ["artifacts/HMS-29/run_01M8M6HYCG60A9NQDZA1DKKF7C/req.md#item:REQ-9"]
  - id: C12
    text: "An `Inactive` department or specialization is kept for history but not offered for new use."
    cites: ["context/glossary.md#inactive"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "S-6 checks a filter change after arriving from a department count and from a specialization count."
stories:
  - id: S-1
    title: Open a department's doctors from its Doctors count
    trace: [REQ-1, REQ-3, REQ-4, REQ-6]
    acceptance_criteria:
      - id: AC1
        text: "Given department Cardiology is used by 3 doctors, one of them Inactive, and other doctors share those doctors' specializations but sit in other departments, when staff select the Doctors count 3 of Cardiology on the Settings page, then the doctor list opens with the department filter set to Cardiology, no specialization filter set, and it lists exactly those 3 doctors."
      - id: AC2
        text: "Given department Cardiology is used by 3 doctors, one of them Inactive, when staff open the doctor list from its Doctors count on the Settings page, then the status filter shows Any status and the Inactive doctor is in the list."
      - id: AC3
        text: "Given a department is used by more doctors than one page of the doctor list shows, when staff open the doctor list from its Doctors count, then the list's total across all pages equals the Settings count and the first doctor on the second page is reached through the list's existing paging."
      - id: AC4
        text: "Given department Cardiology is Inactive and used by 3 doctors, when staff select its Doctors count on the Settings page, then the doctor list opens filtered to Cardiology with the status filter at Any status and lists those 3 doctors, the same as for an Active department."
  - id: S-2
    title: Open a specialization's doctors from its Doctors count
    trace: [REQ-2, REQ-3, REQ-4, REQ-6]
    acceptance_criteria:
      - id: AC1
        text: "Given specialization Cardiology is used by 3 doctors, one of them Inactive, and other doctors share those doctors' departments but have other specializations, when staff select the Doctors count 3 of specialization Cardiology on the Settings page, then the doctor list opens with the specialization filter set to Cardiology, no department filter set, and it lists exactly those 3 doctors."
      - id: AC2
        text: "Given specialization Cardiology is used by 3 doctors, one of them Inactive, when staff open the doctor list from its Doctors count on the Settings page, then the status filter shows Any status and the Inactive doctor is in the list."
      - id: AC3
        text: "Given a specialization is used by more doctors than one page of the doctor list shows, when staff open the doctor list from its Doctors count, then the list's total across all pages equals the Settings count and the first doctor on the second page is reached through the list's existing paging."
      - id: AC4
        text: "Given specialization Cardiology is Inactive and used by 3 doctors, when staff select its Doctors count on the Settings page, then the doctor list opens filtered to that specialization with the status filter at Any status and lists those 3 doctors, the same as for an Active specialization."
  - id: S-3
    title: A Doctors count of 0 stays plain text
    trace: [REQ-5, REQ-6]
    acceptance_criteria:
      - id: AC1
        text: "Given an Active department used by 0 doctors, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link."
      - id: AC2
        text: "Given an Active specialization used by 0 doctors, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link."
      - id: AC3
        text: "Given an Inactive department used by 0 doctors, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link."
  - id: S-4
    title: The count link's accessible name says what it opens
    trace: [REQ-7]
    acceptance_criteria:
      - id: AC1
        text: "Given department Cardiology is used by 3 doctors, when a screen reader user reaches its Doctors count link on the Settings page, then the link's accessible name is \"3 doctors in Cardiology\"."
      - id: AC2
        text: "Given specialization Cardiology is used by 1 doctor, when a screen reader user reaches its Doctors count link on the Settings page, then the link's accessible name is \"1 doctor in Cardiology\", with \"doctor\" singular."
      - id: AC3
        text: "Given specialization Cardiology is used by 3 doctors, when a screen reader user reaches its Doctors count link on the Settings page, then the link's accessible name is \"3 doctors in Cardiology\", the same pattern as for a department."
  - id: S-5
    title: The rest of the Settings page stays as it is
    trace: [REQ-8]
    acceptance_criteria:
      - id: AC1
        text: "Given a department used by 3 doctors, when staff view the Settings page, then its name, status and actions show as before HMS-29 and only the Doctors number has become a link."
      - id: AC2
        text: "Given a department used by 0 doctors, when staff view the Settings page, then its whole row, including its actions, shows exactly as before HMS-29."
      - id: AC3
        text: "Given a specialization used by 3 doctors and another specialization used by 0 doctors, when staff view the Settings page, then the name, status and actions of both specialization rows show as before HMS-29, and only the Doctors number 3 has become a link."
  - id: S-6
    title: The doctor list stays as it is
    trace: [REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given staff open the doctor list directly, not from a Settings count, when it loads, then its filters, columns and paging are as before HMS-29."
      - id: AC2
        text: "Given staff opened the doctor list from a department's Doctors count, when they change the department filter to another department, then the list updates the same way a filter change did before HMS-29."
      - id: AC3
        text: "Given staff opened the doctor list from a specialization's Doctors count, when they change the specialization filter to another specialization, then the list updates the same way a filter change did before HMS-29."
      - id: AC4
        text: "Given staff opened the doctor list from a specialization's Doctors count, when they also set a department filter, then the list shows only doctors matching both filters, the same way combined filters did before HMS-29."
---
# Stories: HMS-29

## Stories

**S-1 Open a department's doctors from its Doctors count.** Traces REQ-1, REQ-3, REQ-4, REQ-6.
- AC1: Given department Cardiology is used by 3 doctors, one of them Inactive, and other doctors share their specializations but sit in other departments, when staff select the count 3 on the Settings page (C1), then the doctor list (C2) opens filtered to Cardiology with no specialization filter, and it lists exactly those 3 doctors (C3).
- AC2: The status filter shows Any status and the Inactive doctor is listed (C5).
- AC3: When the department has more doctors than one page of the doctor list shows, the total across all pages equals the count and the first doctor on the second page is reached through existing paging (C6).
- AC4: An Inactive department's count links the same way as an Active one's (C8, C12).

**S-2 Open a specialization's doctors from its Doctors count.** Traces REQ-2, REQ-3, REQ-4, REQ-6.
- AC1: Specialization Cardiology with 3 doctors, one of them Inactive, opens the doctor list filtered to that specialization with no department filter, listing exactly those 3 doctors (C4).
- AC2: Any status, Inactive doctor listed (C5).
- AC3: The total across all pages equals the count, with the first doctor on the second page reached through existing paging (C6).
- AC4: An Inactive specialization's count links the same way as an Active one's (C8).

**S-3 A Doctors count of 0 stays plain text.** Traces REQ-5, REQ-6.
- AC1: An Active department with 0 doctors shows 0 as plain text, not a link (C7).
- AC2: An Active specialization with 0 doctors shows 0 as plain text, not a link.
- AC3: An Inactive department with 0 doctors shows 0 as plain text, not a link (C8).

**S-4 The count link's accessible name says what it opens.** Traces REQ-7.
- AC1: Department Cardiology with 3 doctors has the accessible name "3 doctors in Cardiology" (C9).
- AC2: Specialization Cardiology with 1 doctor has the accessible name "1 doctor in Cardiology", with "doctor" singular.
- AC3: Specialization Cardiology with 3 doctors has the accessible name "3 doctors in Cardiology", the same pattern as for a department.

**S-5 The rest of the Settings page stays as it is.** Traces REQ-8.
- AC1: In a department row with 3 doctors, name, status and actions are as before; only the number became a link (C10).
- AC2: A department row with 0 doctors is exactly as before, including its actions.
- AC3: Specialization rows with 3 doctors and with 0 doctors keep their name, status and actions as before; only the number 3 became a link.

**S-6 The doctor list stays as it is.** Traces REQ-9.
- AC1: The doctor list opened directly shows its filters, columns and paging as before (C11).
- AC2: After arriving from a department count, changing the department filter behaves as before.
- AC3: After arriving from a specialization count, changing the specialization filter behaves as before.
- AC4: After arriving from a specialization count, adding a department filter narrows the list to doctors matching both, as before.

Resolves F-1: S-6 checks a filter change after arriving from a department count and from a specialization count.

## Known
- S-1: built from known REQ-1, REQ-3, REQ-4 and REQ-6.
- S-2: built from known REQ-2, REQ-3, REQ-4 and REQ-6.
- S-3: built from known REQ-5 and REQ-6.
- S-4: built from known REQ-7.
- S-5: built from known REQ-8.
- S-6: built from known REQ-9.

## Assumed
None. The intent has no assumed requirements.

## Unknown
None. The intent has no unknowns, and every requirement is covered.

## Open questions
None new. The run's open question runs/run_01M8M6HYCG60A9NQDZA1DKKF7C/open-questions.md#q-01, on which code base design and implement start from, does not change these stories.
