---
schema: change.v1
run_id: run_01M9T4VNN06AB82SPN9JDWEAGA
step: impl
attempt: 2
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md, sha256: 3675e5140a10ee9c47fdd07743c7da2e5319934f50c75ec9e2f93f9c852d0857}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 6683a7d6f7f92e20b099240f13ec78c57a6627ef
    diff_sha256: 9f4940b6df225fbb3434b9e6da798810de8d255b61d837cb00cc5afa0c7e5398
    files:
      - web/src/__tests__/PatientsPage.test.tsx
      - web/src/components/Layout.tsx
      - web/src/components/NavBar.tsx
      - web/src/pages/DoctorDetailPage.tsx
      - web/src/pages/DoctorsPage.tsx
      - web/src/pages/PatientsPage.tsx
      - web/src/pages/SettingsPage.tsx
      - web/src/styles.css
resolves:
  - {id: F-1, how: "Date inputs in filter rows now share the select rule: appearance reset, shared border and radius, and the CSS-drawn chevron, with the native picker icon hidden but still clickable."}
claims:
  - {id: C1, text: "All web styling lives in one plain CSS file, `web/src/styles.css`, so the token set, sidebar, table, badge and filter styles are all written there.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C1"]}
  - {id: C2, text: "The accent token keeps the existing teal `#0b6e6e`.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C3"]}
  - {id: C3, text: "The focus ring keeps its own blue token, `--focus`.", cites: ["sample-system:web/src/styles.css#L12", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-06"]}
  - {id: C4, text: "The raw table-header colour `#eef1f4` outside `:root` was replaced by tokens.", cites: ["sample-system:web/src/styles.css#L67", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-05"]}
  - {id: C5, text: "The shared rule `.badge-active, .badge-scheduled` was split so Active is neutral and Scheduled stays teal.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C5"]}
  - {id: C6, text: "Inactive now shares the amber `.badge-warning` look.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C7", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-02"]}
  - {id: C7, text: "Filter rows are styled through the existing `.filters` class.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C10"]}
  - {id: C8, text: "The sidebar is the existing `NavBar` component with inline SVG icons added.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/NavBar.tsx:NavBar"]}
  - {id: C9, text: "The five links stay in order, the last being `Departments &amp; specializations`.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C12"]}
  - {id: C10, text: "The page shell `Layout` now wraps the navigation and main content in a grid.", cites: ["context/generated/module-map.json#sym:sample-system:web/src/components/Layout.tsx:Layout"]}
  - {id: C11, text: "The doctor list's Fee cell (`rupees`) is marked numeric.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L84"]}
  - {id: C12, text: "The Today link (`today_count`) keeps its target and is only marked numeric.", cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L86", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01"]}
  - {id: C13, text: "The patient list's Age cell (`p.age`) is marked numeric.", cites: ["sample-system:web/src/pages/PatientsPage.tsx#L74"]}
  - {id: C14, text: "The empty Next appointment cell changes from the hyphen `'-'` to a muted em dash.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C19"]}
  - {id: C15, text: "The one changed test assertion is the patients test's `toBe('-')`.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#claim:C20"]}
  - {id: C16, text: "The Settings Doctors cell (`doctorCount`) is marked numeric.", cites: ["sample-system:web/src/pages/SettingsPage.tsx#L61", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-04"]}
  - {id: C17, text: "The doctor page's Booked and Free cells (`n.booked`) are marked numeric.", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L119"]}
  - {id: C18, text: "The appointments filter's date inputs (`type=\"date\"`) get the 40 px filter style.", cites: ["sample-system:web/src/pages/AppointmentsPage.tsx#L36"]}
  - {id: C19, text: "The dashboard Period select sits in the `page-head` block, so the filter control style is also applied there.", cites: ["sample-system:web/src/pages/DashboardPage.tsx#L23"]}
  - {id: C20, text: "Appointment tables keep their Doctor and Patient name links (`a.doctor.fullName`) unchanged.", cites: ["sample-system:web/src/components/AppointmentTable.tsx#L37", "runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01"]}
  - {id: C21, text: "The web app reaches the API only through `web/src/api/client.ts`, which this change does not touch.", cites: ["context/architecture.md#components"]}
  - {id: C22, text: "The filter control height is `40 px`.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md#item:REQ-14"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
assumed: [AS-1, AS-2, AS-3, AS-4, AS-5]
unknown: []
questions: []
summary: "HMS-48 restyle: styles.css now holds the full token set (font, 5 sizes, 4/8 px spacing, 8 px radius, all colours) and every rule uses tokens; NavBar becomes a left sidebar with inline SVG icons inside a Layout grid that stacks below 768 px; tables get muted headers, hover and a num class for numeric cells; badges share one dotted style with Active neutral and Inactive amber; filter controls are 40 px with styled selects and date inputs. One test assertion follows the em dash."
---
# Change: HMS-48

## Summary
The change follows the approved plan, almost entirely in `web/src/styles.css` (C1, CO-1).

- **Tokens (REQ-1, REQ-2, REQ-4, CO-1).** The `:root` block now defines the system font stack, five font sizes, spacing on a 4/8 px scale, an 8 px radius, a pill radius, the 40 px control height and every colour. The accent stays the existing teal `#0b6e6e` (C2) and the focus ring keeps `--focus` (C3, A-06); the danger, error and warning colours stay (A-07). Raw colours that sat in rules, such as `#eef1f4` (C4), are now tokens, so no colour literal is left outside `:root` (A-05). No component sets inline colours.
- **Borders, not shadows (REQ-3).** No rule sets a shadow; tables, tiles, panels and the sidebar use the border token.
- **Sidebar (REQ-5, REQ-6, REQ-7, CO-2, CO-3).** `NavBar` (C8) keeps the same five links in order (C9), each with an inline SVG icon marked `aria-hidden`, so accessible names are unchanged. `Layout` (C10) wraps it and `main` in a `.shell` grid; below 768 px the grid becomes one column and the sidebar stacks above the content. The current link gets the accent tint instead of an underline.
- **Tables (REQ-8, REQ-9, REQ-10, REQ-11, CO-5 to CO-8).** Headers use the muted token, rows have a border-token divider and a hover background, in every table including Settings (A-04). A `num` class right-aligns with tabular digits the Fee and Today (C11, C12), Age (C13), Doctors (C16), Booked and Free (C17) cells and headers (A-03). The patients list's empty Next appointment cell shows a muted "—" instead of `'-'` (C14). All existing links keep their targets and look (C12, C20, A-01).
- **Badges (REQ-12, REQ-13, CO-4).** One badge style with a tinted background, same-hue text and a CSS `::before` dot; `StatusBadge` is untouched. The shared Active/Scheduled rule is split (C5): Active is neutral grey, Scheduled stays teal, Inactive uses the amber warning look (C6, A-02).
- **Filters (REQ-14, REQ-15).** Controls in `.filters` (C7), including the date inputs (C18), and the dashboard Period select (C19) are 40 px tall (C22). Selects and date inputs get a CSS-drawn chevron instead of the browser look, and the search input is wide enough for its full placeholder.
- **No behaviour or dependency change (REQ-16, REQ-17, CO-11).** No route, API client (C21), data, package or asset file changed.
- **Tests (REQ-18, CO-10).** Only the patients assertion `toBe('-')` (C15) changes, to the em dash.

Review findings resolved:
- F-1: Date inputs in filter rows now share the select rule: appearance reset, shared border and radius, and the CSS-drawn chevron, with the native picker icon hidden but still clickable.

## Changes
- `web/src/styles.css`: CO-1. Token set, sidebar shell, tables, `num` class, badges, filter controls; every colour moved into `:root`.
- `web/src/components/NavBar.tsx`: CO-2. Inline SVG `Icon` (aria-hidden) before each of the five links.
- `web/src/components/Layout.tsx`: CO-3. Fragment replaced by a `.shell` grid wrapper.
- `web/src/pages/DoctorsPage.tsx`: CO-5. `num` on the Fee and Today header and cells; the Today link is unchanged.
- `web/src/pages/PatientsPage.tsx`: CO-6. `num` on Age; the empty Next appointment cell is a muted "—".
- `web/src/pages/DoctorDetailPage.tsx`: CO-7. `num` on the Booked and Free header and cells.
- `web/src/pages/SettingsPage.tsx`: CO-8. `num` on the Doctors header and cell.
- `web/src/__tests__/PatientsPage.test.tsx`: CO-10. Test "HMS-2, REQ-11: shows a muted "—" …" now expects "—" instead of "-".

## Known
- REQ-1 to REQ-18: implemented as the approved plan states them (plan.md, A-01 to A-07); each maps to a component above.

## Assumed
- AS-1: the plan sets a type scale of `4 to 5 sizes` without values (ticket.md#L24-L26). I used 0.75, 0.875, 1, 1.25 and 1.75 rem, and spacing tokens of 4, 8, 12, 16, 24 and 32 px. Trade-off: headings and tile values are slightly smaller than before (1.75 rem instead of 2 rem for tile values).
- AS-2: placeholders must be `not cut off` (plan.md#item:REQ-15). The plain-text filter search inputs get a 20rem width (capped at 100%), so "Search name, P-000001 or phone" fits. Trade-off: a fixed width rather than a measured one.
- AS-3: each link has an `inline SVG icon` (plan.md#item:REQ-5). I hand-drew simple 24×24 stroke icons (grid, calendar, person, cross, building) and made the sidebar 240 px wide. Trade-off: generic shapes, no icon pack.
- AS-4: badges need contrast of at least `4.5:1` (ticket.md#L34-L35). The badge text and tint pairs reuse the existing colour values, which work out to about 5.9:1 or higher by the WCAG formula. Trade-off: no automated contrast test was added; the plan names none.

- AS-5: the hidden picker icon uses `::-webkit-calendar-picker-indicator`, which Chromium and Safari support; Firefox has no such element and opens its picker on click anyway. Basis: `CSS-drawn chevron` (plan.md#item:AC-16). Trade-off: a vendor-prefixed selector instead of a JavaScript date picker, which would need a library (REQ-17).

## Unknown
None.

## Open questions
None.
