---
schema: ticket-snapshot.v1
run_id: run_01M9W84R30VVZPTZKP41FWFW36
ticket: HMS-49
source: file
fetched_at: '2026-12-15T07:02:20Z'
title: Polish the dashboard, forms and page states
issue_type: Story
source_sha256: 8837ac55410a9c2c89b7c6405af0fa5a25218ac9c563db5819078d1fa937ac08
---
# HMS-49 Polish the dashboard, forms and page states

As hospital staff, I want the dashboard, forms and loading states to look finished and
clear, so that I can book and register without hunting for fields or errors.

HMS-48 added shared design tokens, the sidebar, the table style and the badge style. Today the
dashboard's 7 count cards wrap onto a second row, the doctor and patient pickers are scroll
boxes of underlined links, form errors appear only as small text, and loading shows plain
"Loading…". This ticket changes only how existing screens look. Visual reference: the
design canvas https://claude.ai/artifact/MHEMZmm4ofWZzjXqMwuKX5 (Dashboard and Book
appointment artboards). Use it for inspiration only: do not add any library, UI kit, icon
pack or web font.

Acceptance criteria:
1. The dashboard count cards are grouped under "All time" (patients, doctors, upcoming) and
   "Today" (appointments, completed, cancelled, no-shows), fit in one row at 1280 px or wider,
   and show zero values in a muted colour.
2. The book appointment, patient and doctor forms have labels above fields and fields grouped
   under section headings. A failed submit shows an error under each field that has one and
   an error summary at the top that links to those fields.
3. The doctor and patient pickers look like a search field with a list of options below. The
   search, selection and "Change" behaviour stays the same.
4. Time slots are buttons with clearly different selected, booked and past states, not shown
   by colour alone.
5. While a list loads it shows skeleton rows, and an empty list shows a one-line message.
   Counts are written with thousands separators and correct plurals, for example
   "1,477 appointments" and "1 appointment" instead of "appointment(s)".
6. Every screen meets WCAG 2.2 AA for text contrast, a visible focus ring and 24 px minimum
   targets. No route, behaviour, API, data or dependency changes: web/package.json and
   package-lock.json are unchanged.
