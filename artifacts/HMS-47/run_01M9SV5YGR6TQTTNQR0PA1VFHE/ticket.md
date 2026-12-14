---
schema: ticket-snapshot.v1
run_id: run_01M9SV5YGR6TQTTNQR0PA1VFHE
ticket: HMS-47
source: file
fetched_at: '2026-12-14T08:37:19Z'
title: Show the period's appointment outcomes as a ring chart on the Dashboard
issue_type: Story
source_sha256: 4a3724d3ffb7d7beea514274cc5cf29a87858a570f31a0889ad74db3a97adafd
---
# HMS-47 Show the period's appointment outcomes as a ring chart on the Dashboard

As a hospital manager, I want the Dashboard to show at a glance how the appointments in the
selected period ended, so that I can see the completion rate and how many were lost to
cancellations and no-shows without adding up the tiles.

The Dashboard (PRD §4.4) shows Completed, Cancelled and No-shows for the selected period
(DSH-5, DSH-6, DSH-7) as three separate number tiles. The dashboard response already sends all
three counts (`totals.completed`, `totals.cancelled`, `totals.noShows`), so nothing new is needed
from the API.

Acceptance criteria:
1. Below the tiles and above "Next appointments", the Dashboard shows a section with the heading
   "Appointment outcomes (<period label>)", using the same period labels as the tiles, for example
   "Appointment outcomes (Last 7 days)".
2. The section shows a ring (donut) chart with one segment each for Completed, Cancelled and
   No-shows, in that order clockwise from the top. Each segment's share of the ring is its count
   divided by the sum of the three counts.
3. The segments use the colours the app already uses for these statuses: Completed `#1e6b34`,
   Cancelled `#9b1c13`, No-shows `#5b2b9b`.
4. The centre of the ring shows the completion rate in large text, the Completed count divided by
   the sum of the three counts as a whole percent (rounded half up), with the word "completed"
   below it. For example 9 completed, 2 cancelled, 4 no-shows shows "60%" and "completed".
5. Next to the ring, a legend lists each outcome with a colour swatch, its label, its count and its
   percent, for example "Completed 9 (60%)", "Cancelled 2 (13%)", "No-shows 4 (27%)". Each percent
   is rounded on its own; they need not add up to 100. The legend is plain text, not links (the
   tiles above already link to the lists).
6. When all three counts are 0, the ring is a plain grey ring (`#d5dae1`), the centre shows
   "No outcomes yet", and the legend shows each count as 0 (0%).
7. Changing the period redraws the ring, the centre and the legend with the counts for the new
   period, together with the tiles.
8. The chart has `role="img"` and an accessible name that states the same numbers, for example
   "Appointment outcomes, Today: 9 completed (60%), 2 cancelled (13%), 4 no-shows (27%)".
9. The ring is drawn with CSS only. No chart library or other package is added.
10. Only `web/src/pages/DashboardPage.tsx` and `web/src/styles.css` change (plus the Dashboard
    test). No API or database change is made. The tiles, their links and the "Next appointments"
    table are unchanged, and the existing Dashboard tests pass unchanged.
