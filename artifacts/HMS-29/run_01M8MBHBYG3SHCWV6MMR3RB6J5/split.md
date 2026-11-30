---
schema: stories.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
step: split
attempt: 2
skill: story-split@1.5.0
inputs:
  - path: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md
    sha256: 52801b82aad00427f5adc5cb1d2598f3a429c868a102360db811abac8616ec14
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "A department's count in the `Doctors column` links to the doctor list filtered to that department."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-1"]
  - id: C2
    text: "A specialization's count links to the doctor list `filtered to that specialization`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-2"]
  - id: C3
    text: "The linked doctor list leaves the status filter at `Any status`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-3"]
  - id: C4
    text: "The linked list shows `the same number of doctors` as the Settings count."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-4"]
  - id: C5
    text: "A `count of 0` is plain text, not a link."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-5"]
  - id: C6
    text: "The link works the same for `Active and Inactive` entries."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-6"]
  - id: C7
    text: "The accessible name follows the example `3 doctors in Cardiology`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-7"]
  - id: C8
    text: "For a count of 1 the accessible name is singular, for example `1 doctor in Cardiology`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-8", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-01"]
  - id: C9
    text: "The link opens the doctor list in the `same tab`."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#item:REQ-11", "runs/run_01M8MBHBYG3SHCWV6MMR3RB6J5/ide-answers.md#a-02"]
  - id: C10
    text: "An entry used by any doctor `cannot be` deleted."
    cites: ["artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md#claim:C2"]
  - id: C11
    text: "An `Inactive` department or specialization is kept for history but not offered for new use."
    cites: ["context/glossary.md#inactive"]
  - id: C12
    text: "The Settings page shows a second list of entries for `specializations` beside departments."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L17"]
  - id: C13
    text: "Each list on the Settings page has a form that adds a new entry with an `Add` button."
    cites: ["sample-system:web/src/pages/SettingsPage.tsx#L79"]
resolves:
  - id: F-1
    how: "S-5 now checks specialization rows and the Add form, and the doctor list checks moved to S-6."
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [S-1, S-2, S-3, S-4, S-5, S-6]
assumed: []
unknown: []
questions: []
stories:
  - id: S-1
    title: Open the doctors of a department from its Settings count
    trace: [REQ-1, REQ-3, REQ-4, REQ-6, REQ-11]
    acceptance_criteria:
      - id: AC1
        text: "Given the Cardiology department is used by 3 doctors, one of them Inactive, when staff select its count on the Settings page, then the doctor list opens filtered to the Cardiology department."
      - id: AC2
        text: "Given the Cardiology department is used by 3 doctors, one of them Inactive, when the linked doctor list opens, then its status filter shows \"Any status\" and it lists all 3 doctors, including the Inactive one, matching the Settings count of 3."
      - id: AC3
        text: "Given an Inactive department used by 3 doctors, when staff select its count on the Settings page, then the doctor list opens filtered to that department and lists the same 3 doctors as the count."
      - id: AC4
        text: "Given staff are on the Settings page, when they select a department's count, then the doctor list opens in the same tab and the browser's Back returns them to the Settings page."
  - id: S-2
    title: Open the doctors of a specialization from its Settings count
    trace: [REQ-2, REQ-3, REQ-4, REQ-6, REQ-11]
    acceptance_criteria:
      - id: AC1
        text: "Given a specialization used by 3 doctors, one of them Inactive, when staff select its count on the Settings page, then the doctor list opens filtered to that specialization, not to a department."
      - id: AC2
        text: "Given a specialization used by 3 doctors, one of them Inactive, when the linked doctor list opens, then its status filter shows \"Any status\" and it lists all 3 doctors, including the Inactive one, matching the Settings count of 3."
      - id: AC3
        text: "Given an Inactive specialization used by 3 doctors, when staff select its count on the Settings page, then the doctor list opens filtered to that specialization and lists the same 3 doctors as the count."
      - id: AC4
        text: "Given staff are on the Settings page, when they select a specialization's count, then the doctor list opens in the same tab and the browser's Back returns them to the Settings page."
  - id: S-3
    title: A count of 0 stays plain text
    trace: [REQ-5]
    acceptance_criteria:
      - id: AC1
        text: "Given a department used by no doctor, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link."
      - id: AC2
        text: "Given a specialization used by no doctor, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link."
      - id: AC3
        text: "Given an Inactive department used by no doctor, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link."
      - id: AC4
        text: "Given a department used by exactly 1 doctor (the first count above 0), when staff view the Settings page, then its Doctors count 1 is a link."
  - id: S-4
    title: The count link says what it opens
    trace: [REQ-7, REQ-8]
    acceptance_criteria:
      - id: AC1
        text: "Given the Cardiology department is used by 3 doctors, when a screen reader reads its count link, then the link's accessible name is \"3 doctors in Cardiology\"."
      - id: AC2
        text: "Given the Cardiology department is used by 1 doctor, when a screen reader reads its count link, then the link's accessible name is \"1 doctor in Cardiology\", in the singular."
      - id: AC3
        text: "Given a specialization used by 3 doctors, when a screen reader reads its count link, then the link's accessible name is \"3 doctors in <that specialization's name>\"."
  - id: S-5
    title: The rest of the Settings page is unchanged
    trace: [REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given a department used by 3 doctors, when staff view its row on the Settings page, then its name, status, Rename and Activate/Deactivate actions are shown as before and no Delete action is offered."
      - id: AC2
        text: "Given a department used by no doctor, when staff view its row on the Settings page, then its name, status, Rename, Activate/Deactivate and Delete actions are shown as before."
      - id: AC3
        text: "Given a specialization used by 3 doctors, when staff view its row on the Settings page, then its name, status, Rename and Activate/Deactivate actions are shown as before and no Delete action is offered."
      - id: AC4
        text: "Given a specialization used by no doctor, when staff view its row on the Settings page, then its name, status, Rename, Activate/Deactivate and Delete actions are shown as before."
      - id: AC5
        text: "Given staff type a new department name and a new specialization name in the Add forms on the Settings page, when they select Add in each, then each new entry appears in its list with a Doctors count of 0 as plain text, as before."
  - id: S-6
    title: The doctor list is unchanged
    trace: [REQ-10]
    acceptance_criteria:
      - id: AC1
        text: "Given staff open the doctor list from the main navigation, not from a count link, when the list loads, then no department or specialization filter is set and the status filter shows \"Any status\", as before."
      - id: AC2
        text: "Given the doctor list was opened from a department's count link, when staff change the department, specialization or status filter, then the list updates as it does today for a filter set by hand."
---
# Stories: HMS-29

## Stories

**S-1 Open the doctors of a department from its Settings count** — traces REQ-1, REQ-3, REQ-4, REQ-6, REQ-11.
- AC1: Given the Cardiology department is used by 3 doctors, one of them Inactive, when staff select its count on the Settings page, then the doctor list opens filtered to the Cardiology department.
- AC2: Given the Cardiology department is used by 3 doctors, one of them Inactive, when the linked doctor list opens, then its status filter shows "Any status" and it lists all 3 doctors, including the Inactive one, matching the Settings count of 3.
- AC3: Given an Inactive department used by 3 doctors, when staff select its count on the Settings page, then the doctor list opens filtered to that department and lists the same 3 doctors as the count.
- AC4: Given staff are on the Settings page, when they select a department's count, then the doctor list opens in the same tab and the browser's Back returns them to the Settings page.

**S-2 Open the doctors of a specialization from its Settings count** — traces REQ-2, REQ-3, REQ-4, REQ-6, REQ-11.
- AC1: Given a specialization used by 3 doctors, one of them Inactive, when staff select its count on the Settings page, then the doctor list opens filtered to that specialization, not to a department.
- AC2: Given a specialization used by 3 doctors, one of them Inactive, when the linked doctor list opens, then its status filter shows "Any status" and it lists all 3 doctors, including the Inactive one, matching the Settings count of 3.
- AC3: Given an Inactive specialization used by 3 doctors, when staff select its count on the Settings page, then the doctor list opens filtered to that specialization and lists the same 3 doctors as the count.
- AC4: Given staff are on the Settings page, when they select a specialization's count, then the doctor list opens in the same tab and the browser's Back returns them to the Settings page.

**S-3 A count of 0 stays plain text** — traces REQ-5.
- AC1: Given a department used by no doctor, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link.
- AC2: Given a specialization used by no doctor, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link.
- AC3: Given an Inactive department used by no doctor, when staff view the Settings page, then its Doctors count shows 0 as plain text and is not a link.
- AC4: Given a department used by exactly 1 doctor (the first count above 0), when staff view the Settings page, then its Doctors count 1 is a link.

**S-4 The count link says what it opens** — traces REQ-7, REQ-8.
- AC1: Given the Cardiology department is used by 3 doctors, when a screen reader reads its count link, then the link's accessible name is "3 doctors in Cardiology".
- AC2: Given the Cardiology department is used by 1 doctor, when a screen reader reads its count link, then the link's accessible name is "1 doctor in Cardiology", in the singular.
- AC3: Given a specialization used by 3 doctors, when a screen reader reads its count link, then the link's accessible name is "3 doctors in <that specialization's name>".

**S-5 The rest of the Settings page is unchanged** — traces REQ-9.
- AC1: Given a department used by 3 doctors, when staff view its row on the Settings page, then its name, status, Rename and Activate/Deactivate actions are shown as before and no Delete action is offered.
- AC2: Given a department used by no doctor, when staff view its row on the Settings page, then its name, status, Rename, Activate/Deactivate and Delete actions are shown as before.
- AC3: Given a specialization used by 3 doctors, when staff view its row on the Settings page, then its name, status, Rename and Activate/Deactivate actions are shown as before and no Delete action is offered.
- AC4: Given a specialization used by no doctor, when staff view its row on the Settings page, then its name, status, Rename, Activate/Deactivate and Delete actions are shown as before.
- AC5: Given staff type a new department name and a new specialization name in the Add forms on the Settings page, when they select Add in each, then each new entry appears in its list with a Doctors count of 0 as plain text, as before.

**S-6 The doctor list is unchanged** — traces REQ-10.
- AC1: Given staff open the doctor list from the main navigation, not from a count link, when the list loads, then no department or specialization filter is set and the status filter shows "Any status", as before.
- AC2: Given the doctor list was opened from a department's count link, when staff change the department, specialization or status filter, then the list updates as it does today for a filter set by hand.

**Resolved findings**
- F-1: S-5 now checks specialization rows and the Add form, and the doctor list checks moved to S-6.

## Known
- S-1: built from known REQ-1, REQ-3, REQ-4, REQ-6 and REQ-11 (C1, C3, C4, C6, C9).
- S-2: built from known REQ-2, REQ-3, REQ-4, REQ-6 and REQ-11 (C2, C3, C4, C6, C9).
- S-3: built from known REQ-5 (C5).
- S-4: built from known REQ-7 and REQ-8 (C7, C8); the singular form was confirmed in A-01.
- S-5: built from known REQ-9; it checks both lists, `specializations` as well as departments (C12), and the `Add` form (C13); the Delete partition follows the rule that an entry in use `cannot be` deleted (C10).
- S-6: built from known REQ-10.

## Assumed
None. Every requirement in the intent is known.

## Unknown
None. The intent has no open unknowns or questions.

## Open questions
None.
