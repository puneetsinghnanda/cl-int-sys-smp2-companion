---
schema: ticket-snapshot.v1
run_id: run_01M97X9Q80R9PB2KXWRAAMSCCE
ticket: HMS-43
source: file
fetched_at: '2026-12-07T09:28:00Z'
title: Add a Clear search link to the patient list
issue_type: Story
source_sha256: ee0ebbf06320e5b5c74292baf46b2d590b359a1e6825af7781633b92d58be8d1
---
# HMS-43 Add a Clear search link to the patient list

As front-desk staff, I want to clear my search on the patient list in one step, so that I can get
back to the full list without deleting the text by hand.

The patient list has a search box but no way to clear it other than deleting the text.

Acceptance criteria:
1. When the patient search box has text in it, a "Clear search" link shows next to the patient
   count.
2. When the search box is empty, the link is not shown.
3. Selecting "Clear search" empties the search box, shows the full patient list from the first
   page, and updates the count.
4. After the search is cleared, keyboard focus moves to the search box.
5. The rest of the patient list is unchanged, and no API or database change is made.
