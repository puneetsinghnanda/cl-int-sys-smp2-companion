---
schema: ticket-snapshot.v1
run_id: run_01M8XJYFYGA8MTJGB9PGRQTAQ0
ticket: HMS-901
source: file
fetched_at: '2026-12-03T09:14:42Z'
title: HMS-901 Show the number of doctors above the doctor list
source_sha256: eb637355f44319d9170cb2eb05298e9c88a2012f7629b2c7e7e8bb6fc930685f
---
# HMS-901 Show the number of doctors above the doctor list

As front-desk staff, I want to see how many doctors match my search and filters on the doctor
list, so that I know the size of the result without paging through it.

The doctor list (PRD DOC-2) shows 20 doctors per page and no total above the table. The patient
list already shows one ("12 patients", LIVE-1).

Acceptance criteria:
1. Above the doctor table, the page shows the total number of doctors that match the current
   search and filters, on all pages, not only the current one.
2. The text is "1 doctor" when the total is 1, otherwise "<total> doctors" (for example
   "25 doctors", "0 doctors").
3. When a search or filter changes the results, the count shows the new total.
4. The count uses the same style and screen-reader announcement as the count on the patient list.
5. The rest of the doctor list is unchanged, and no API or database change is made.
