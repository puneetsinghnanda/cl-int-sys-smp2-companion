---
schema: change.v1
run_id: run_01M97ZJP6RQDJCDW3A8T2RXGGJ
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - path: artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/plan.md
    sha256: e2f90935d78b1dbfdf9fe2e09c0dd64b4d8cbeec232cebfef7374229e5cf2c3f
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/generated/module-map.json
    sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: d301fc5d5c88b3ff9c9ceaff8b10646e362c11f0
    diff_sha256: 5af431b239bcfc8e221c76f1ddaa900369d861151021919565256f8366863dfc
    files:
      - web/src/pages/DoctorsPage.tsx
claims:
  - id: C1
    text: "The doctor list page loads its rows with `api.doctorsWithToday`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]
  - id: C2
    text: "The doctor list call is keyed on `params.toString()`, so it reloads whenever the search, a filter or the page changes."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L26"]
  - id: C3
    text: "`doctorsWithToday` returns a `Page<DoctorListRow>` from the doctor list endpoint."
    cites: ["sample-system:web/src/api/client.ts#L61"]
  - id: C4
    text: "List responses carry a `total` of all matching rows next to items, page and page_size."
    cites: ["context/conventions.md#lists"]
  - id: C5
    text: "The doctor list pagination already reads `total={list.data.total}` from the same response."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L96"]
  - id: C6
    text: "The patient list count is a paragraph with `aria-live=\"polite\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C7
    text: "The patient list count paragraph is styled with `className=\"muted\"`."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L54"]
  - id: C8
    text: "The patient list count text is `'1 patient'` for a total of 1, otherwise the total followed by patients."
    cites: ["sample-system:web/src/pages/PatientsPage.tsx#L55"]
  - id: C9
    text: "The doctor list empty message `No doctors match` stays below the table, unchanged."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L95"]
  - id: C10
    text: "The plan adds the count inline in `DoctorsPage`, copying the patient list markup, rather than a shared count component."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/plan.md#item:CO-1"]
  - id: C11
    text: "The engineer chose to `Plan on main as written`, so the change is built on the pinned main commit."
    cites: ["runs/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/ide-answers.md#a-01"]
  - id: C12
    text: "The doctor list endpoint lives in `api/src/routes/doctors.ts`, which this change does not touch."
    cites: ["artifacts/HMS-46/run_01M97ZJP6RQDJCDW3A8T2RXGGJ/plan.md#claim:C8"]
  - id: C13
    text: "The changed file belongs to the web module rooted at `web/package.json`."
    cites: ["context/generated/module-map.json#module:sample-system:web"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown: []
questions: []
summary: "DoctorsPage now shows a muted, aria-live=polite paragraph above the doctor table reading '1 doctor' or '<total> doctors' from the existing list response total (CO-1); no API, database or test files changed."
---
# Change: HMS-46

## Summary
CO-1 (Doctor list count, DoctorsPage) is implemented. The doctor list page loads its rows with `api.doctorsWithToday` (C1), which returns a page carrying `total` (C3, C4); the pagination already reads that total (C5). One paragraph was added directly before the doctor table, a copy of the patient list markup (C6, C7, C8): `<p className="muted" aria-live="polite">` with `'1 doctor'` when the total is 1 and `` `${total} doctors` `` otherwise. Because the list call is keyed on the URL params (C2), the count follows search, filter and page changes without new code, and it always shows the total over all pages, not the rows on the current page.

CO-2 (GET /api/doctors) and CO-3 (database) are existing and untouched (C12): no file under `api/` or `db/` changed, and no new request is made. Per A-01 the change is built on the pinned main commit (C11); the overlap with the HMS-45 branch is left to the reviewers, as the plan's out-of-scope section says.

Trade-off (default, no question): the new paragraph carries a one-line comment tagged `HMS-46`, in the style of the patient list's `LIVE-1` comment; it costs one line and points readers to the ticket.

## Changes
- web/src/pages/DoctorsPage.tsx: adds the count paragraph (muted, aria-live polite, singular/plural from `list.data.total`) before the table. Serves CO-1 (REQ-1 to REQ-7, AC-1 to AC-10).
- Tests: none. The plan names no regression test, and no existing test pins behaviour the plan marks changed; broad unit tests are the unit-test step's job.

## Known
- REQ-1: the count reads `list.data.total`, the total over all pages (C4, C5).
- REQ-2: total 1 renders exactly "1 doctor" (C8 pattern).
- REQ-3: any other total renders "<total> doctors", including "0 doctors" (C8 pattern).
- REQ-4: the list reloads on every search or filter change, so the count updates (C2).
- REQ-5: same `muted` paragraph placed directly before the table as on the patient list (C7).
- REQ-6: same `aria-live="polite"` live region as on the patient list (C6).
- REQ-7: search, filters, columns, rows, empty-list message and pagination are unchanged (C9, C5).
- REQ-8: no API change; only `web/src/pages/DoctorsPage.tsx` changed (C12, C13).
- REQ-9: no database change; no file under `db/` changed.

## Assumed
None.

## Unknown
None.

## Open questions
No open questions.

Answers used:
- A-01 (plan, Q-01): "Plan on main as written (proposed default)". The change is built on the pinned main commit (C11).
