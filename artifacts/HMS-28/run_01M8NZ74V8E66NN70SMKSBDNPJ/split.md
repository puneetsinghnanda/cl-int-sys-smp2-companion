---
schema: stories.v1
run_id: run_01M8NZ74V8E66NN70SMKSBDNPJ
step: split
attempt: 2
skill: story-split@1.6.0
inputs:
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md
    sha256: d42f3599fb0487227e613c8ae30ed016bb8906a25344c723197e1f2b255e87b2
  - path: context/glossary.md
    sha256: 430a90e14c50f969f7f757089c61cf254eb21596ed6e60abb8bf59286822b9ff
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Availability blocks store the weekday as a number, `1 = Monday` up to 7 = Sunday, so Sunday sorts last."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md#claim:C4"]
  - id: C2
    text: "An availability block's weekday is in `hospital local time`."
    cites: ["context/glossary.md#availability-block"]
  - id: C3
    text: "The hospital time zone is `Asia/Kolkata` (UTC+05:30)."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md#claim:C17"]
  - id: C4
    text: "The doctor list already has a `Today` column (HMS-6) that must keep working."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md#claim:C5"]
  - id: C5
    text: "The doctor list keeps its filters in the page address through `useSearchParams`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md#claim:C6"]
  - id: C6
    text: "The list API rejects an unknown filter value with `must be one of` the allowed values."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md#claim:C9"]
  - id: C7
    text: "An invalid weekday in the page address is handled as `Show error`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01"]
  - id: C8
    text: "The Works on column is placed `After Status`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-02"]
  - id: C9
    text: "The doctor list shows `20 per page`."
    cites: ["artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/req.md#item:REQ-13"]
  - id: C10
    text: "An Inactive doctor is `kept for history` but not offered for new use."
    cites: ["context/glossary.md#inactive"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-21]
known: [S-1, S-2, S-3, S-4, S-5]
assumed: []
unknown: []
questions: []
resolves:
  - id: F-1
    how: "S-3 AC4 now has as many non-Saturday doctors as Saturday ones, so a page count from the unfiltered total would wrongly offer a third page."
  - id: F-2
    how: "S-2 AC3 and S-3 AC4 now include a doctor with two Saturday blocks, who must be listed and counted once."
  - id: F-3
    how: "S-5 AC4 now checks name and code search, and new S-5 AC5 checks the department, specialization and status filters at Any day."
stories:
  - id: S-1
    title: See which weekdays each doctor works on the doctor list
    trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-19]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor A's availability blocks were entered as Saturday, then Monday, then Wednesday, when staff open the doctor list, then A's \"Works on\" cell shows \"Mon, Wed, Sat\" (fixed weekday order, comma and space between names, not the entry order)."
      - id: AC2
        text: "Given doctor B has a morning block and an afternoon block on Tuesday and one block on Sunday, when staff open the doctor list, then B's \"Works on\" cell shows \"Tue, Sun\": Tuesday appears once and Sunday comes last (weekdays are stored 1 = Monday to 7 = Sunday, so Sunday is not first)."
      - id: AC3
        text: "Given doctor C has no availability blocks, when staff open the doctor list, then C's \"Works on\" cell shows \"No availability\" and is not empty."
      - id: AC4
        text: "Given doctor D is Inactive and has one availability block on Friday, when staff choose the status filter Inactive, then D's row shows \"Fri\" in the \"Works on\" cell."
      - id: AC5
        text: "Given any doctors are listed, when staff open the doctor list, then the column headers read, in order, Code, Name, Specialization, Department, Fee, Status, Works on, Today: the new column sits after Status and before Today (per runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-02)."
  - id: S-2
    title: List only the doctors who work on a chosen weekday
    trace: [REQ-6, REQ-7, REQ-8, REQ-9]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor E works on Monday only and doctor C has no availability blocks, when staff open the doctor list without choosing a weekday, then the \"Works on\" filter shows \"Any day\" and both E and C are listed."
      - id: AC2
        text: "Given the doctor list is open, when staff open the \"Works on\" filter, then it offers \"Any day\" followed by Monday, Tuesday, Wednesday, Thursday, Friday, Saturday and Sunday, and only one of them can be chosen at a time."
      - id: AC3
        text: "Given doctor F has a morning block and an afternoon block on Saturday, doctor G works on Friday and Sunday but not Saturday, and doctor C has no availability blocks, when staff choose \"Works on\" Saturday, then F is listed exactly once (one row, not one per block) and neither G nor C is listed."
      - id: AC4
        text: "Given doctor H has one block on Monday starting at 00:30 hospital local time (Asia/Kolkata = UTC+05:30, so in UTC that start falls on Sunday at 19:00, before midnight local), when staff choose \"Works on\" Monday, then H is listed and H's \"Works on\" cell shows \"Mon\"; when staff choose Sunday, then H is not listed."
      - id: AC5
        text: "Given doctor F works on Saturday, when staff choose \"Works on\" Saturday and then choose \"Any day\" again, then the list again shows every doctor that matches the other filters, F and C included."
  - id: S-3
    title: Combine the weekday filter with search, the other filters and paging
    trace: [REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-20]
    acceptance_criteria:
      - id: AC1
        text: "Given doctors F and J both work on Saturday and doctor K, whose name also matches the search text, does not, when staff type text matching F and K in the search box and choose \"Works on\" Saturday, then only F is listed."
      - id: AC2
        text: "Given doctors F and L both work on Saturday, F in department X with specialization P and L in department Y, when staff choose department X, specialization P and \"Works on\" Saturday, then F is listed and L is not."
      - id: AC3
        text: "Given Active doctor F and Inactive doctor M both work on Saturday, when staff choose \"Works on\" Saturday with status Any status, then both are listed; with status Active only F is listed; with status Inactive only M is listed."
      - id: AC4
        text: "Given exactly 21 doctors work on Saturday (one past 20 per page), the first of them by name has two Saturday blocks, and as many again do not work on Saturday and sort between them by name (so the unfiltered list runs to a third page), when staff choose \"Works on\" Saturday, then the first page shows the first twenty Saturday doctors only, each once, the second page shows only the 21st, and the pager offers no third page."
      - id: AC5
        text: "Given doctors named Asha, Bina and Chetan all work on Saturday and were added in the order Chetan, Asha, Bina, when staff choose \"Works on\" Saturday, then they are listed as Asha, Bina, Chetan (sorted by name)."
  - id: S-4
    title: Keep the chosen weekday in the page address
    trace: [REQ-15, REQ-16, REQ-17, REQ-18]
    acceptance_criteria:
      - id: AC1
        text: "Given the doctor list shows Any day, when staff choose \"Works on\" Saturday, then the page address holds the chosen weekday next to the other filters; when staff choose \"Any day\" again, then the weekday is no longer in the page address."
      - id: AC2
        text: "Given staff chose department X and then \"Works on\" Saturday, when staff press the browser's back button once, then the list shows department X with \"Works on\" Any day, and pressing forward shows department X with Saturday again."
      - id: AC3
        text: "Given staff copied the address of the doctor list filtered by \"Works on\" Saturday and status Active, when the copied link is opened in a new tab, then the filter shows Saturday and Active and the same doctors are listed."
      - id: AC4
        text: "Given a page address whose weekday value is not a valid weekday (for example a hand-edited link), when staff open it, then the doctor list shows its error banner naming the allowed values (\"must be one of ...\") instead of a list, as for an invalid status (per runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/ide-answers.md#a-01)."
  - id: S-5
    title: The rest of the doctor list keeps working as before
    trace: [REQ-21]
    acceptance_criteria:
      - id: AC1
        text: "Given doctor A has a Scheduled appointment starting at 00:15 hospital local time today (Asia/Kolkata = UTC+05:30, so in UTC it starts at 18:45 on the previous date) and doctor B has none today, when staff open the doctor list, then A's Today cell shows 1 and links to A's appointments for today, and B's Today cell shows 0."
      - id: AC2
        text: "Given doctor F works on Saturday and has a Scheduled appointment today, when staff choose \"Works on\" Saturday, then F's Today cell still shows F's count for today and links to those appointments."
      - id: AC3
        text: "Given a doctor is listed, when staff open the doctor list, then the Code, Name, Specialization, Department, Fee and Status cells show the same values as before this change and the name still links to the doctor's own page."
      - id: AC4
        text: "Given doctor F has no availability blocks and doctor N's name does not match F's, with \"Works on\" left at Any day, when staff search first by F's code and then by part of F's name, then each time F is listed (showing \"No availability\") and N is not, exactly as before this change."
      - id: AC5
        text: "Given Active doctor F (department X, specialization P, no availability blocks) and Inactive doctor M (department Y, specialization Q, with a Saturday block), with \"Works on\" left at Any day, when staff filter by department X, then by specialization P, then by status Active, then by status Inactive, then the first three filters each list F and not M, and status Inactive lists M and not F, exactly as before this change."
---
# Stories: HMS-28

## Stories

### S-1 See which weekdays each doctor works on the doctor list
Traces: REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-19.
- AC1: Given doctor A's availability blocks were entered as Saturday, then Monday, then Wednesday, when staff open the doctor list, then A's "Works on" cell shows "Mon, Wed, Sat" (fixed weekday order, comma and space between names, not the entry order).
- AC2: Given doctor B has a morning block and an afternoon block on Tuesday and one block on Sunday, when staff open the doctor list, then B's "Works on" cell shows "Tue, Sun": Tuesday appears once and Sunday comes last (weekdays are stored 1 = Monday to 7 = Sunday, C1).
- AC3: Given doctor C has no availability blocks, when staff open the doctor list, then C's "Works on" cell shows "No availability" and is not empty.
- AC4: Given doctor D is Inactive (C10) and has one availability block on Friday, when staff choose the status filter Inactive, then D's row shows "Fri" in the "Works on" cell.
- AC5: Given any doctors are listed, when staff open the doctor list, then the column headers read, in order, Code, Name, Specialization, Department, Fee, Status, Works on, Today: the new column sits after Status and before Today (A-02, C8).

### S-2 List only the doctors who work on a chosen weekday
Traces: REQ-6, REQ-7, REQ-8, REQ-9.
- AC1: Given doctor E works on Monday only and doctor C has no availability blocks, when staff open the doctor list without choosing a weekday, then the "Works on" filter shows "Any day" and both E and C are listed.
- AC2: Given the doctor list is open, when staff open the "Works on" filter, then it offers "Any day" followed by Monday to Sunday, and only one of them can be chosen at a time.
- AC3: Given doctor F has a morning block and an afternoon block on Saturday, doctor G works on Friday and Sunday but not Saturday, and doctor C has no availability blocks, when staff choose "Works on" Saturday, then F is listed exactly once (one row, not one per block) and neither G nor C is listed.
- AC4: Given doctor H has one block on Monday starting at 00:30 hospital local time (Asia/Kolkata = UTC+05:30, so in UTC that start falls on Sunday at 19:00, before midnight local; C2, C3), when staff choose "Works on" Monday, then H is listed and shows "Mon"; when staff choose Sunday, then H is not listed.
- AC5: Given doctor F works on Saturday, when staff choose "Works on" Saturday and then "Any day" again, then the list again shows every doctor that matches the other filters, F and C included.

### S-3 Combine the weekday filter with search, the other filters and paging
Traces: REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-20.
- AC1: Given doctors F and J both work on Saturday and doctor K, whose name also matches the search text, does not, when staff search for text matching F and K and choose "Works on" Saturday, then only F is listed.
- AC2: Given doctors F and L both work on Saturday, F in department X with specialization P and L in department Y, when staff choose department X, specialization P and "Works on" Saturday, then F is listed and L is not.
- AC3: Given Active doctor F and Inactive doctor M both work on Saturday, when staff choose "Works on" Saturday with status Any status, then both are listed; with Active only F; with Inactive only M.
- AC4: Given exactly 21 doctors work on Saturday (one past 20 per page, C9), the first of them by name has two Saturday blocks, and as many again do not work on Saturday and sort between them (so the unfiltered list runs to a third page), when staff choose "Works on" Saturday, then the first page shows the first twenty Saturday doctors only, each once, the second page shows only the 21st, and the pager offers no third page.
- AC5: Given doctors named Asha, Bina and Chetan all work on Saturday and were added in the order Chetan, Asha, Bina, when staff choose "Works on" Saturday, then they are listed as Asha, Bina, Chetan.

### S-4 Keep the chosen weekday in the page address
Traces: REQ-15, REQ-16, REQ-17, REQ-18.
- AC1: Given the list shows Any day, when staff choose "Works on" Saturday, then the page address holds the chosen weekday next to the other filters (C5); when staff choose "Any day" again, then the weekday is no longer in the address.
- AC2: Given staff chose department X and then "Works on" Saturday, when staff press back once, then the list shows department X with Any day, and forward shows department X with Saturday again.
- AC3: Given staff copied the address of the list filtered by Saturday and status Active, when the link is opened in a new tab, then the filter shows Saturday and Active and the same doctors are listed.
- AC4: Given a page address whose weekday value is not a valid weekday, when staff open it, then the list shows its error banner naming the allowed values ("must be one of ...", C6) instead of a list, as for an invalid status (A-01, C7).

### S-5 The rest of the doctor list keeps working as before
Traces: REQ-21.
- AC1: Given doctor A has a Scheduled appointment starting at 00:15 hospital local time today (Asia/Kolkata = UTC+05:30, so in UTC it starts at 18:45 on the previous date) and doctor B has none today, when staff open the doctor list, then A's Today cell shows 1 and links to A's appointments for today, and B's shows 0 (C4).
- AC2: Given doctor F works on Saturday and has a Scheduled appointment today, when staff choose "Works on" Saturday, then F's Today cell still shows F's count for today and links to those appointments.
- AC3: Given a doctor is listed, when staff open the doctor list, then the Code, Name, Specialization, Department, Fee and Status cells show the same values as before and the name still links to the doctor's own page.
- AC4: Given doctor F has no availability blocks and doctor N's name does not match F's, with "Works on" left at Any day, when staff search first by F's code and then by part of F's name, then each time F is listed (showing "No availability") and N is not, exactly as before.
- AC5: Given Active doctor F (department X, specialization P, no availability blocks) and Inactive doctor M (department Y, specialization Q, with a Saturday block), with "Works on" left at Any day, when staff filter by department X, then by specialization P, then by status Active, then by status Inactive, then the first three filters each list F and not M, and status Inactive lists M and not F, exactly as before.

## Resolved findings
- F-1: S-3 AC4 now has as many non-Saturday doctors as Saturday ones, so a page count from the unfiltered total would wrongly offer a third page.
- F-2: S-2 AC3 and S-3 AC4 now include a doctor with two Saturday blocks, who must be listed and counted once.
- F-3: S-5 AC4 now checks name and code search, and new S-5 AC5 checks the department, specialization and status filters at Any day.

## Known
- S-1: built from known REQ-1 to REQ-5 and REQ-19 (ticket criteria 1, 2 and 6; column position from A-02).
- S-2: built from known REQ-6 to REQ-9 (ticket criterion 3; local weekday from the glossary).
- S-3: built from known REQ-10 to REQ-14 and REQ-20 (ticket criteria 4 and 6).
- S-4: built from known REQ-15 to REQ-18 (ticket criterion 5; invalid value from A-01).
- S-5: built from known REQ-21 (ticket criterion 7; the Today column, C4).

## Assumed
None. Every story rests on known requirements.

## Unknown
None. The intent has no unknowns or open questions.

## Open questions
None.
