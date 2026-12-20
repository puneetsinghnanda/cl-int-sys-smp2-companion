---
schema: change.v1
run_id: run_01MA9KM87G40A67PTWAE8FQNH8
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - path: artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/plan.md
    sha256: 17d54ddef6bd21dbca84a39d982a9813d1bcde162812d6eb99d20dd686a70223
  - path: context/conventions.md
    sha256: c67e329fec1e2a8306ea2fadd2047f451ca544ba2f2f7dac4eef2d2bfc9a4df8
  - path: context/generated/module-map.json
    sha256: e77d6e746d457f6fd21fbc33a3145ed88e3233693095aa17e28357f40d32e78d
pack_sha:
  sample-system: 032acadf92615bdfa995288be37bd8d21414babd
code:
  - repo: sample-system
    base_sha: 032acadf92615bdfa995288be37bd8d21414babd
    head_sha: 3fdcb284a2761e83ce01653a802026658ad0d362
    diff_sha256: 01b2feffd98379494821356cdf81253cb44d44f8189e9896fa3947c08fd9987a
    files:
      - web/src/__tests__/PatientsPage.test.tsx
      - web/src/pages/PatientsPage.tsx
      - web/src/styles.css
claims:
  - id: C1
    text: "The Name cell keeps its single link with class `cell-link` to the patient page; the tag is added as a sibling after it."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L102"]
  - id: C2
    text: "The hospital-local dates of today and of the registration instant come from the existing helper `todayIn`."
    cites: ["sample-system:web/src/lib/format.ts#L32"]
  - id: C3
    text: "The oldest day of the window comes from the existing helper `addDaysTo`, called with -6."
    cites: ["sample-system:web/src/lib/format.ts#L94"]
  - id: C4
    text: "PatientsPage already falls back to `Asia/Kolkata` for a missing or invalid zone, and the new window check copies that fallback."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L14-L19"]
  - id: C5
    text: "The tag's text colour is `#0B4F56`, the accent teal tint already paired with background #E7F1F2 by .picker-option.active."
    cites: ["sample-system:web/src/styles.css#L314"]
  - id: C6
    text: "The user chose the `Accent teal tint` for the New tag."
    cites: ["runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-01"]
  - id: C7
    text: "The user decided the tag ignores status: `Tag Active and Inactive`."
    cites: ["runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-02"]
  - id: C8
    text: "The user chose an `aria-hidden` visible \"New\" plus sr-only text for the accessible name."
    cites: ["runs/run_01MA9KM87G40A67PTWAE8FQNH8/ide-answers.md#a-03"]
  - id: C9
    text: "styles.css already has the visually hidden utility class `.sr-only`, reused for the \"New patient\" text."
    cites: ["sample-system:web/src/styles.css#L98"]
  - id: C10
    text: "The badge dot falls back to the text colour through `var(--dot, currentColor)`, so .badge-new keeps the dot without a new --dot value."
    cites: ["sample-system:web/src/styles.css#L215"]
  - id: C11
    text: "The .badge-new rule sits right after the later status badge block, which ends at `.badge-warning`, so no later rule overrides it."
    cites: ["sample-system:web/src/styles.css#L518-L524"]
  - id: C12
    text: "The plan names the window check as the local function `isNewPatient` in PatientsPage.tsx."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/plan.md#item:CO-2"]
  - id: C13
    text: "The plan asks for the new tests in their own describe block with a `fixed fake Date`, leaving the HMS-2 and LIVE-1 blocks unedited."
    cites: ["artifacts/HMS-50/run_01MA9KM87G40A67PTWAE8FQNH8/plan.md#item:CO-5"]
  - id: C14
    text: "All three changed files belong to the web module rooted at `web/package.json`."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
  - id: C15
    text: "A list response holds only items, page, `page_size` and total, so today is taken from the browser clock in the hospital zone."
    cites: ["context/conventions.md#lists"]
  - id: C16
    text: "Every patient list item already carries `registeredAt`, so no API change is needed."
    cites: ["sample-system:web/src/api/types.ts#L88"]
  - id: C17
    text: "Status badges keep their classes `badge-${status.toLowerCase()}`; the Inactive badge is untouched."
    cites: ["sample-system:web/src/components/StatusBadge.tsx#L6"]
  - id: C18
    text: "Logs must `never request bodies` or contact details; this change adds no logging."
    cites: ["context/conventions.md#logging-and-data"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17]
assumed: [AS-1]
unknown: []
questions: []
summary: "PatientsPage now shows a badge badge-new tag (aria-hidden \"New\" plus sr-only \"New patient\") after the name link when the patient's hospital-local registration day is today or one of the 6 days before, for Active and Inactive patients alike; styles.css gains a .badge-new rule in the accent teal tint; seven HMS-50 regression tests were appended. No API, database, column, order, filter, count or paging change."
---
# Change: HMS-50

## Summary
The patient list now tags patients registered in the last 7 days with a small "New" badge after their name. All three changed files are in the web module (C14). No API or database file changed: every list item already carries `registeredAt` (C16).

- CO-2 (new): `isNewPatient` is a local function in PatientsPage.tsx, as the plan says (C12). It takes the registration instant, the hospital zone from settings and the current time. It works out the hospital-local date of the registration and of today with `todayIn` (C2), and the oldest day of the window as `addDaysTo(today, -6)` (C3). It returns true when the registration date is from that day to today, inclusive. It ignores status, as the user decided (C7). It falls back to `Asia/Kolkata` for a missing or invalid zone, as `startsAt` already does (C4). Today comes from the browser clock, because the list response carries no hospital today (C15).
- CO-1 (changed): the Name cell keeps its one `cell-link` link (C1). When the patient is new, it gets a sibling after the link: `<span class="badge badge-new"><span aria-hidden="true">New</span><span class="sr-only">New patient</span></span>` (C8, C9). Status badges are untouched (C17). Columns, response order, search, status filter, count line and pagination are not touched.
- CO-3 (changed): styles.css gains `.badge-new { background: #E7F1F2; color: #0B4F56; }`, the accent teal tint (C5, C6). It sits right after the later status badge block (C11). The badge dot uses `var(--dot, currentColor)`, so the tag keeps a teal dot without a new value (C10).
- CO-5 (changed): a new `describe('PatientsPage New tag (HMS-50)')` block is appended with a fixed fake Date (C13). The HMS-2 and LIVE-1 blocks are not edited (REQ-17). Their fixture date lies outside the window, and the tag sits outside the link, so their name lookups still match.
- No logging was added (C18).

## Changes
- sample-system:web/src/pages/PatientsPage.tsx: CO-2 `isNewPatient` (window check in the hospital zone, fallback zone), and CO-1, the tag after the name link in the Name cell. It imports `addDaysTo` and `todayIn` from format.ts, which itself does not change (CO-4).
- sample-system:web/src/styles.css: CO-3, a `.badge-new` rule in the accent teal tint, placed after the status badge block.
- sample-system:web/src/__tests__/PatientsPage.test.tsx: CO-5, new describe block "PatientsPage New tag (HMS-50)" with these tests:
  - "REQ-1, REQ-3: a patient registered on the oldest day of the window shows the tag" (AC-1)
  - "REQ-1, REQ-3: a patient registered earlier today shows the tag" (AC-3)
  - "REQ-5: a patient registered the day before the window shows no tag" (AC-2)
  - "REQ-4: the registration date is the hospital-local day, not the UTC day" (AC-4)
  - "REQ-4: today is the hospital-local day just after local midnight" (AC-5)
  - "REQ-6: an Inactive patient in the window shows the tag and keeps its status badge" (AC-7)
  - "REQ-2, REQ-8: the name stays the only link and the tag reads \"New patient\"" (AC-6, AC-9)

## Known
- REQ-1, REQ-3, REQ-5: built by `isNewPatient` and the tag in the Name cell (C2, C3, C12).
- REQ-2: the name stays the only link and the tag is its sibling (C1).
- REQ-4: both dates are taken with `todayIn` in the hospital zone, with the `Asia/Kolkata` fallback (C2, C4).
- REQ-6: the check ignores status, per A-02 (C7).
- REQ-7: `.badge-new` uses the accent teal tint, per A-01 (C5, C6, C11).
- REQ-8: aria-hidden "New" plus an sr-only "New patient" span, per A-03 (C8, C9).
- REQ-9: the tag depends only on each item's `registeredAt`, so it shows on every page and with any filter (C16).
- REQ-10: only PatientsPage.tsx, styles.css and the patient list test changed (C14).
- REQ-11 to REQ-16: columns, `list.data.items.map` order, the search and filter `set` handler, the count line and Pagination are unchanged in PatientsPage.tsx.
- REQ-17: the existing test blocks are unedited (C13).

## Assumed
- AS-1: the gap between the name link and the tag is a plain space character (`{' '}`), not a new CSS margin. Basis: the plan names no spacing value, and rule 2 forbids inventing one. Trade-off: the gap follows the font's space width instead of a fixed pixel value, which keeps styles.css limited to the one rule the plan names (C11).

## Unknown
None. The local type-check and lint passed. No instruction-like text, credentials or personal data were found in the inputs.

## Open questions
No open questions. The plan's three choices are already answered in the IDE: A-01 colour (C6), A-02 Inactive patients (C7), A-03 accessible text (C8).
