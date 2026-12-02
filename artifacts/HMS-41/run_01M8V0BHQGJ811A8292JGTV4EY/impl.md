---
schema: change.v1
run_id: run_01M8V0BHQGJ811A8292JGTV4EY
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md, sha256: af11f2e1284181526436b3a789908f379dfbc25a44eddd8c1f7d9e25b037fca3}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: 'The changed component is `DoctorsPage` in web/src/pages/DoctorsPage.tsx.', cites: ['context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage']}
  - {id: C2, text: 'The plan component CO-1 is the `Doctor list count`, a change to the web module only.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md#item:CO-1']}
  - {id: C3, text: 'The new count copies the patient list count paragraph, which uses `aria-live="polite"`.', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: C4, text: 'The patient list count paragraph has class `muted`, reused for the doctor count.', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L54']}
  - {id: C5, text: 'The patient count text pattern is `1 patient` for a total of 1, otherwise the total followed by "patients"; the doctor count uses the same pattern with "doctor"/"doctors".', cites: ['sample-system:web/src/pages/PatientsPage.tsx#L55']}
  - {id: C6, text: 'The doctor list reloads whenever the search parameters change, keyed on `params.toString()`, so the count follows search and filter changes with no new code.', cites: ['sample-system:web/src/pages/DoctorsPage.tsx#L26']}
  - {id: C7, text: 'The doctor list still loads its rows through `doctorsWithToday`, unchanged.', cites: ['sample-system:web/src/pages/DoctorsPage.tsx#L26']}
  - {id: C8, text: 'The empty message `No doctors match.` is left in place below the table.', cites: ['artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md#claim:C12']}
  - {id: C9, text: 'The web list response type already carries `total`, which the count reuses.', cites: ['sample-system:web/src/api/types.ts#L9']}
  - {id: C10, text: 'The doctor list service already returns `total` for the whole filtered set, so no API change is needed.', cites: ['sample-system:api/src/services/doctorService.ts#L59']}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9]
assumed: []
unknown:
  - {id: U-1, blocking: false}
questions:
  - id: Q-01
    blocking: false
    ask: tech lead
    text: 'While this step ran, the planned edit to web/src/pages/DoctorsPage.tsx appeared on the run branch from another writer (the head moved from f2b2e608 to 84d9a316) before this step''s own edit landed. The content matches the plan exactly. Is a second process or session writing to this run branch?'
    why: 'The change was not authored by this step; a concurrent writer on the run branch could cause conflicting edits in later steps.'
    evidence: ['sample-system:web/src/pages/DoctorsPage.tsx#L26', 'artifacts/HMS-41/run_01M8V0BHQGJ811A8292JGTV4EY/plan.md#item:CO-1']
    options: ['Expected (for example a tsl checkpoint commit); no action', 'Unexpected; check for another session on this branch before the next step']
    default: 'Expected (for example a tsl checkpoint commit); no action'
code:
  - repo: sample-system
    base_sha: 7681f87749883d71abb4011d118366ca1242e1cc
    head_sha: 84d9a316a90b2f4c574cf265dac57a9c7ddde67f
    diff_sha256: 5a9eda2cbfbf10b2514c29021f30a843d0001b8232269cc310c659a9c1ef09e0
    files: [web/src/pages/DoctorsPage.tsx]
summary: 'DoctorsPage now shows "1 doctor" or "<total> doctors" above the table, from the list response total, in a muted paragraph with aria-live="polite" like the patient list count. Web-only; no API, database or test changes.'
---
# Change: HMS-41

## Summary
CO-1 (Doctor list count, C1, C2): `DoctorsPage` now renders a `<p className="muted" aria-live="polite">` between the filters and the doctor table. It reads "1 doctor" when `list.data.total` is 1 and "<total> doctors" otherwise, copying the patient list count markup (C3, C4, C5). The total is the one the page already loads through `doctorsWithToday`, carried in the list response type (C7, C9), and it covers the whole filtered set (C10). So the count is the same on every page (REQ-1, AC-1, AC-2), and it updates when the search or filters change because the list reloads on every parameter change (C6, REQ-4). A one-line note for HMS-41 was added to the component's doc comment, next to the existing DOC-2 and HMS-6 notes. The filters, table columns, empty message and pagination are unchanged (C8, REQ-7). CO-2 (API total) is used as it is: no file under api/ or db/ changed (REQ-8, REQ-9).

## Changes
- web/src/pages/DoctorsPage.tsx: CO-1, adds the count paragraph above the table and the HMS-41 doc comment line.
- Tests: none. The plan names no regression tests, so none were written (rule 10); broad tests belong to the unit-test step.

## Known
- REQ-1: the count shows `list.data.total`, the total for the whole filtered set (C9, C10).
- REQ-2: a total of 1 renders "1 doctor" (C5).
- REQ-3: any other total renders "<total> doctors", including "0 doctors" (C5).
- REQ-4: the list reloads on every search parameter change, so the count follows it (C6).
- REQ-5: same `p` element and `muted` class as the patient count (C4).
- REQ-6: same `aria-live="polite"` as the patient count (C3).
- REQ-7: filters, table, empty message and pagination are untouched (C8).
- REQ-8: no api/ file changed; the page still calls `doctorsWithToday` (C7).
- REQ-9: no db/ file changed and no migration added.

## Assumed
None.

## Unknown
- U-1 (non-blocking): the planned edit appeared in the run branch from another writer while this step ran, before this step's own edit landed. Is a second process writing to this run branch? See Q-01.

## Open questions
- Q-01 (non-blocking, ask the tech lead): the edit to web/src/pages/DoctorsPage.tsx and a new branch head (84d9a316) came from another writer during this step. The content matches the plan. Default: treat it as expected, for example a tsl checkpoint commit, and take no action.
