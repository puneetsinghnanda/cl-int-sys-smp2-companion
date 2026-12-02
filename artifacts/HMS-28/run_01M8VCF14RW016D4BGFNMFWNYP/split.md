---
schema: stories.v1
run_id: run_01M8VCF14RW016D4BGFNMFWNYP
step: split
attempt: 2
skill: story-split@1.7.0
inputs:
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/req.md
    sha256: ffa4eb8dcb4de0f795761361a82803c200e1b2c57751fd00c948ba5e4a738456
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The doctor list header already ends with a `Today` column (HMS-6)."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L74"]
  - id: C2
    text: "Changing any doctor list filter drops the page number from the address (`next.delete('page')`), so the list returns to its first page."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L32"]
  - id: C3
    text: "An empty doctor list shows `No doctors match.`"
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L91"]
  - id: C4
    text: "The Today cell shows the doctor's `today_count` as a link to that doctor's appointments today."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L86"]
  - id: C5
    text: "Fees on the doctor list are printed with `rupees`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L84"]
  - id: C6
    text: "`rupees` formats paise as Indian rupees with the `en-IN` locale and two decimals."
    cites: ["sample-system:web/src/lib/format.ts#L11"]
  - id: C7
    text: "Availability blocks are stored with `weekday 1 = Monday`, so Sunday is weekday 7."
    cites: ["context/data-model.md#doctors"]
  - id: C8
    text: "The doctor list API already rejects a bad status value against `RECORD_STATUSES`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/req.md#claim:C3"]
  - id: C9
    text: "The HMS-41 count line is not in the pinned code; at the pinned commit paging uses the list `total`."
    cites: ["artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/req.md#claim:C5"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21, REQ-22, REQ-23, REQ-24, REQ-25, REQ-26]
known: [S-1, S-2, S-3, S-4, S-5, S-6, S-7]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "S-4 AC2 to AC4 give every Saturday doctor two Saturday blocks, so counting block rows instead of doctors fails the page, pager and count checks."
stories:
  - id: S-1
    title: See on the doctor list which weekdays each doctor works
    trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-22]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor A has availability blocks entered in the order Saturday, Monday, Wednesday, plus a second Monday block, when staff open the doctor list, then A's Works on cell reads exactly \"Mon, Wed, Sat\" (each weekday once, short names, Monday-first order, comma and space between)."
      - id: AC2
        text: "Given doctor B has blocks on Sunday and Monday (Sunday is weekday 7 because weekday 1 = Monday), when staff open the doctor list, then B's Works on cell reads \"Mon, Sun\", not \"Sun, Mon\"."
      - id: AC3
        text: "Given doctor C has no availability blocks, when staff open the doctor list, then C's Works on cell reads \"No availability\"."
      - id: AC4
        text: "Given doctor D is Inactive and has blocks on Tuesday and Thursday, when staff open the doctor list with status \"Any status\", then D's row shows Works on \"Tue, Thu\"."
      - id: AC5
        text: "Given the doctor list is open, when staff read the table header, then the columns are, in order, Code, Name, Specialization, Department, Fee, Status, Works on, Today."
  - id: S-2
    title: List only the doctors who work on a chosen weekday
    trace: [REQ-7, REQ-8, REQ-9, REQ-10]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor A has blocks on Monday and Saturday, doctor B only on Monday and doctor C none, when staff open the doctor list without choosing a weekday, then the Works on filter shows \"Any day\" and A, B and C are all listed."
      - id: AC2
        text: "Given the doctor list is open, when staff open the Works on filter, then its choices are, in order, Any day, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday, and only one can be chosen."
      - id: AC3
        text: "Given doctor A has blocks on Monday and Saturday, doctor B only on Monday and doctor C none, when staff choose Saturday, then only A is listed."
      - id: AC4
        text: "Given doctor A has two blocks on Saturday (morning and afternoon) and no other doctor works Saturday, when staff choose Saturday, then A is listed exactly once."
      - id: AC5
        text: "Given doctor E has a block only on Sunday (weekday 7, as weekday 1 = Monday) and doctor F only on Monday, when staff choose Sunday, then only E is listed."
  - id: S-3
    title: Combine the weekday filter with search and the other filters
    trace: [REQ-11, REQ-12, REQ-13, REQ-14, REQ-23]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor \"Asha Rao\" works Saturday, doctor \"Asha Menon\" works only Monday and doctor \"Ravi Kumar\" works Saturday, when staff search \"Asha\" and choose Saturday, then only Asha Rao is listed."
      - id: AC2
        text: "Given doctor A (Cardiology department) works Saturday, doctor B (Cardiology) works only Monday and doctor C (Neurology) works Saturday, when staff choose department Cardiology and Saturday, then only A is listed."
      - id: AC3
        text: "Given doctor A (specialization Cardiologist) works Saturday, doctor B (Cardiologist) works only Monday and doctor C (Neurologist) works Saturday, when staff choose specialization Cardiologist and Saturday, then only A is listed."
      - id: AC4
        text: "Given doctor A is Active and works Saturday, doctor B is Inactive and works Saturday and doctor C is Inactive and works only Monday, when staff choose status Inactive and Saturday, then only B is listed."
      - id: AC5
        text: "Given doctors A (Active), B (Inactive) and C (Active, no availability blocks) and Works on left at Any day, when staff choose status Active, then A and C are listed and B is not, as before this change."
  - id: S-4
    title: Keep the weekday-filtered list sorted by name and paged correctly
    trace: [REQ-15, REQ-16, REQ-17, REQ-18]
    acceptance_criteria:
      - id: AC1
        text: "Given doctors \"Zara Khan\", \"Anil Shah\" and \"Meera Iyer\", created in that order, all work Saturday, when staff choose Saturday, then they are listed as Anil Shah, Meera Iyer, Zara Khan."
      - id: AC2
        text: "Given 25 doctors work Saturday, each with two Saturday blocks (morning and afternoon), and 20 more work only Monday, with the list at 20 per page (REQ-16), when staff choose Saturday, then the first page lists the 1st to the 20th Saturday doctor by name, each once, and no Monday-only doctor."
      - id: AC3
        text: "Given the same 25 Saturday doctors with two Saturday blocks each and 20 Monday-only doctors, when staff choose Saturday and go to page 2, then it lists the 21st to the 25th Saturday doctor by name and the pager offers no page 3 (25 matching doctors at 20 per page give 2 pages; counting the 50 Saturday blocks or the unfiltered 45 doctors would give 3)."
      - id: AC4
        text: "Given the HMS-41 count line is on the doctor list (it is not in the pinned code) and the same 25 Saturday doctors with two Saturday blocks each and 20 Monday-only doctors, when staff choose Saturday, then the count line reads \"25 doctors\", not \"50 doctors\" or \"45 doctors\"."
  - id: S-5
    title: Keep the chosen weekday in the page address
    trace: [REQ-19, REQ-20, REQ-21]
    acceptance_criteria:
      - id: AC1
        text: "Given the doctor list is open with no weekday chosen, when staff choose Saturday, then the page address changes to include the chosen weekday."
      - id: AC2
        text: "Given staff chose Saturday, doctor A works Saturday and doctor B only Monday, when staff open A's page and then go back, then the doctor list shows Works on Saturday and lists A and not B."
      - id: AC3
        text: "Given staff chose department Cardiology and Saturday and copied the page address, when they open that address in a new tab, then the list shows department Cardiology and Works on Saturday and lists the same doctors."
      - id: AC4
        text: "Given 45 doctors and the unfiltered list on page 2, when staff choose Saturday, then the list shows its first page, as it does after changing any other filter."
  - id: S-6
    title: Reject a Works on value that is not a weekday
    trace: [REQ-25, REQ-26]
    acceptance_criteria:
      - id: AC1
        text: "Given a request to the doctor list API with the Works on value \"Funday\", when the API handles it, then it answers with a validation error, the same kind of response a status value of \"Funday\" gets, and returns no doctors."
      - id: AC2
        text: "Given a doctor list page address with the Works on value \"Funday\", when staff open it, then the page shows the error in the error banner and lists no doctors."
  - id: S-7
    title: Leave the rest of the doctor list unchanged
    trace: [REQ-24]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor A (D-0007, \"Asha Rao\", Cardiologist, Cardiology, fee 150000 paise, Active) and Works on left at Any day, when staff open the doctor list, then A's row shows D-0007, Asha Rao (linking to A's page), Cardiologist, Cardiology, ₹1,500.00 (150000 paise / 100, en-IN grouping) and Active."
      - id: AC2
        text: "Given doctor A works Saturday and has two appointments starting today in the hospital time zone, when staff choose Saturday, then A's Today cell shows 2 and links to the appointment list for A from today to today."
      - id: AC3
        text: "Given doctor A has two appointments today and Works on is left at Any day, when staff open the doctor list, then A's Today cell shows 2, as before this change."
      - id: AC4
        text: "Given doctor A (D-0007) works only Monday and Works on is left at Any day, when staff search \"D-0007\", then only A is listed, as before this change."
      - id: AC5
        text: "Given no doctor works Sunday, when staff choose Sunday, then the list shows \"No doctors match.\" and no rows."
---
# Stories: HMS-28

## Stories

### S-1 See on the doctor list which weekdays each doctor works
Traces: REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-22.
- AC1: Given doctor A has availability blocks entered in the order Saturday, Monday, Wednesday, plus a second Monday block, when staff open the doctor list, then A's Works on cell reads exactly "Mon, Wed, Sat" (each weekday once, short names, Monday-first order, comma and space between).
- AC2: Given doctor B has blocks on Sunday and Monday (Sunday is weekday 7 because `weekday 1 = Monday`, C7), when staff open the doctor list, then B's Works on cell reads "Mon, Sun", not "Sun, Mon".
- AC3: Given doctor C has no availability blocks, when staff open the doctor list, then C's Works on cell reads "No availability".
- AC4: Given doctor D is Inactive and has blocks on Tuesday and Thursday, when staff open the doctor list with status "Any status", then D's row shows Works on "Tue, Thu".
- AC5: Given the doctor list is open, when staff read the table header, then the columns are, in order, Code, Name, Specialization, Department, Fee, Status, Works on, Today. The `Today` column exists today (C1).

### S-2 List only the doctors who work on a chosen weekday
Traces: REQ-7, REQ-8, REQ-9, REQ-10.
- AC1: Given doctor A has blocks on Monday and Saturday, doctor B only on Monday and doctor C none, when staff open the doctor list without choosing a weekday, then the Works on filter shows "Any day" and A, B and C are all listed.
- AC2: Given the doctor list is open, when staff open the Works on filter, then its choices are, in order, Any day, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday, and only one can be chosen.
- AC3: Given doctor A has blocks on Monday and Saturday, doctor B only on Monday and doctor C none, when staff choose Saturday, then only A is listed.
- AC4: Given doctor A has two blocks on Saturday (morning and afternoon) and no other doctor works Saturday, when staff choose Saturday, then A is listed exactly once.
- AC5: Given doctor E has a block only on Sunday (weekday 7, as weekday 1 = Monday) and doctor F only on Monday, when staff choose Sunday, then only E is listed.

### S-3 Combine the weekday filter with search and the other filters
Traces: REQ-11, REQ-12, REQ-13, REQ-14, REQ-23.
- AC1: Given doctor "Asha Rao" works Saturday, doctor "Asha Menon" works only Monday and doctor "Ravi Kumar" works Saturday, when staff search "Asha" and choose Saturday, then only Asha Rao is listed.
- AC2: Given doctor A (Cardiology department) works Saturday, doctor B (Cardiology) works only Monday and doctor C (Neurology) works Saturday, when staff choose department Cardiology and Saturday, then only A is listed.
- AC3: Given doctor A (specialization Cardiologist) works Saturday, doctor B (Cardiologist) works only Monday and doctor C (Neurologist) works Saturday, when staff choose specialization Cardiologist and Saturday, then only A is listed.
- AC4: Given doctor A is Active and works Saturday, doctor B is Inactive and works Saturday and doctor C is Inactive and works only Monday, when staff choose status Inactive and Saturday, then only B is listed.
- AC5: Given doctors A (Active), B (Inactive) and C (Active, no availability blocks) and Works on left at Any day, when staff choose status Active, then A and C are listed and B is not, as before this change.

### S-4 Keep the weekday-filtered list sorted by name and paged correctly
Traces: REQ-15, REQ-16, REQ-17, REQ-18.
- AC1: Given doctors "Zara Khan", "Anil Shah" and "Meera Iyer", created in that order, all work Saturday, when staff choose Saturday, then they are listed as Anil Shah, Meera Iyer, Zara Khan.
- AC2: Given 25 doctors work Saturday, each with two Saturday blocks (morning and afternoon), and 20 more work only Monday, with the list at 20 per page (REQ-16), when staff choose Saturday, then the first page lists the 1st to the 20th Saturday doctor by name, each once, and no Monday-only doctor.
- AC3: Given the same 25 Saturday doctors with two Saturday blocks each and 20 Monday-only doctors, when staff choose Saturday and go to page 2, then it lists the 21st to the 25th Saturday doctor by name and the pager offers no page 3 (25 matching doctors at 20 per page give 2 pages; counting the 50 Saturday blocks or the unfiltered 45 doctors would give 3).
- AC4: Given the HMS-41 count line is on the doctor list (it is not in the pinned code, C9) and the same 25 Saturday doctors with two Saturday blocks each and 20 Monday-only doctors, when staff choose Saturday, then the count line reads "25 doctors", not "50 doctors" or "45 doctors".

Resolves F-1: S-4 AC2 to AC4 give every Saturday doctor two Saturday blocks, so counting block rows instead of doctors fails the page, pager and count checks.

### S-5 Keep the chosen weekday in the page address
Traces: REQ-19, REQ-20, REQ-21.
- AC1: Given the doctor list is open with no weekday chosen, when staff choose Saturday, then the page address changes to include the chosen weekday.
- AC2: Given staff chose Saturday, doctor A works Saturday and doctor B only Monday, when staff open A's page and then go back, then the doctor list shows Works on Saturday and lists A and not B.
- AC3: Given staff chose department Cardiology and Saturday and copied the page address, when they open that address in a new tab, then the list shows department Cardiology and Works on Saturday and lists the same doctors.
- AC4: Given 45 doctors and the unfiltered list on page 2, when staff choose Saturday, then the list shows its first page, as it does after changing any other filter (`next.delete('page')`, C2).

### S-6 Reject a Works on value that is not a weekday
Traces: REQ-25, REQ-26.
- AC1: Given a request to the doctor list API with the Works on value "Funday", when the API handles it, then it answers with a validation error, the same kind of response a status value of "Funday" gets (`RECORD_STATUSES` check, C8), and returns no doctors.
- AC2: Given a doctor list page address with the Works on value "Funday", when staff open it, then the page shows the error in the error banner and lists no doctors.

### S-7 Leave the rest of the doctor list unchanged
Traces: REQ-24.
- AC1: Given doctor A (D-0007, "Asha Rao", Cardiologist, Cardiology, fee 150000 paise, Active) and Works on left at Any day, when staff open the doctor list, then A's row shows D-0007, Asha Rao (linking to A's page), Cardiologist, Cardiology, ₹1,500.00 (150000 paise / 100, en-IN grouping) and Active. Fees use `rupees` (C5, C6).
- AC2: Given doctor A works Saturday and has two appointments starting today in the hospital time zone, when staff choose Saturday, then A's Today cell shows 2 and links to the appointment list for A from today to today (`today_count`, C4).
- AC3: Given doctor A has two appointments today and Works on is left at Any day, when staff open the doctor list, then A's Today cell shows 2, as before this change.
- AC4: Given doctor A (D-0007) works only Monday and Works on is left at Any day, when staff search "D-0007", then only A is listed, as before this change.
- AC5: Given no doctor works Sunday, when staff choose Sunday, then the list shows "No doctors match." and no rows (`No doctors match.`, C3).

## Known
- S-1: REQ-1 to REQ-6 and REQ-22 are known (ticket acceptance criteria 1, 2 and 6; column position from A-01, runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-01).
- S-2: REQ-7 to REQ-10 are known (ticket acceptance criterion 3; full-name choices from A-03, runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-03).
- S-3: REQ-11 to REQ-14 and REQ-23 are known (ticket acceptance criteria 4 and 6).
- S-4: REQ-15 to REQ-18 are known (ticket acceptance criterion 4; count line from A-04, runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-04). AC4 applies only once HMS-41's count line is on main (C9).
- S-5: REQ-19 to REQ-21 are known (ticket acceptance criterion 5).
- S-6: REQ-25 and REQ-26 are known (A-02, runs/run_01M8VCF14RW016D4BGFNMFWNYP/ide-answers.md#a-02).
- S-7: REQ-24 is known (ticket acceptance criterion 7).

No time-zone boundary AC is needed: an availability block's weekday is stored as a weekday in hospital local time, not derived from an instant. S-7 AC2 keeps the existing "today in the hospital time zone" rule unchanged.

## Assumed
None. Every requirement in the intent is known.

## Unknown
None.

## Open questions
None.
