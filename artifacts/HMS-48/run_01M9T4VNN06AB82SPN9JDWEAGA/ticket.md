---
schema: ticket-snapshot.v1
run_id: run_01M9T4VNN06AB82SPN9JDWEAGA
ticket: HMS-48
source: file
fetched_at: '2026-12-14T11:26:28Z'
title: Give the HMS a consistent, modern look for navigation, tables, status badges
  and filters
issue_type: Story
source_sha256: e849e5a8ed0c4ccc0efbb19ac34e82a24b3930dc5995e93534f88a7d2cf7945d
---
# HMS-48 Give the HMS a consistent, modern look for navigation, tables, status badges and filters

As hospital staff, I want the app to look calm and consistent on every screen, so that I can
scan lists quickly and trust the system.

The web app (React, plain CSS in web/src/styles.css) has a top teal bar, underlined links in
every table column, small pale status pills and browser-default filter controls. This ticket
changes only how existing screens look. Visual reference: the design canvas
https://claude.ai/artifact/MHEMZmm4ofWZzjXqMwuKX5 (Dashboard and Appointments artboards).
Use it for inspiration only: do not add any library, UI kit, icon pack or web font.

Acceptance criteria:
1. styles.css defines shared design tokens and every screen uses them: a system font stack, a
   type scale of 4 to 5 sizes, spacing on a 4/8 px scale, neutral page and surface colours,
   the existing teal as the only accent, 8 to 10 px corner radius, and borders instead of shadows.
2. Navigation is a left sidebar with the same five links in the same order, each with an
   inline SVG icon, and the current page shown with a tinted background instead of an
   underline. On screens narrower than 768 px the sidebar stacks above the content.
3. In list tables (appointments, patients, doctors, the dashboard and detail pages) only the
   record's code or name is a link. Header labels are muted, rows have a divider and a hover
   state, numbers such as Fee are right-aligned with tabular digits, and empty cells show a
   muted "—".
4. All statuses use one badge style: a tinted background, text of the same hue with contrast
   of at least 4.5:1, and a small dot. Active is shown in a neutral colour so that other
   statuses stand out.
5. Filter rows use one control height (40 px), styled selects and date inputs instead of the
   browser defaults, and placeholders that are not cut off.
6. No route, behaviour, API, data or dependency changes: web/package.json and
   package-lock.json are unchanged. Existing tests pass, changed only where visible text or
   classes changed.
