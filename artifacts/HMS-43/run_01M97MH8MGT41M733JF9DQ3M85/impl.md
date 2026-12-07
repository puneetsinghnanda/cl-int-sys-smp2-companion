---
schema: change.v1
run_id: run_01M97MH8MGT41M733JF9DQ3M85
step: impl
attempt: 1
skill: implement@1.6.0
inputs:
  - {path: artifacts/HMS-43/run_01M97MH8MGT41M733JF9DQ3M85/plan.md, sha256: ab23be1fef7fdec8ba19c8dd9fe372b41a9469bc3fe9bc2ce0cf8c186894c936}
  - {path: context/conventions.md, sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - {repo: sample-system, base_sha: 7681f87749883d71abb4011d118366ca1242e1cc, head_sha: 59f03c8f4f806d7d97a9028aabecf67243986533, diff_sha256: e5edbcec63717148aa18a08591070dfae700db331814f988580f3a4508d7e6b9, files: [web/src/pages/DoctorsPage.tsx]}
claims:
  - {id: C1, text: "The count is rendered in `DoctorsPage`", cites: ["context/generated/module-map.json#sym:sample-system:web/src/pages/DoctorsPage.tsx:DoctorsPage"]}
  - {id: C2, text: "Lists answer with a `total` next to the page of items", cites: ["context/conventions.md#lists"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6]
assumed: []
unknown: []
questions: []
summary: "The doctor list shows the total number of matching doctors above the table, worded and styled like the patient list count."
---
# Change: HMS-43
## Summary
Component CO-1: `DoctorsPage` now shows the list response total above the table, as "1 doctor" or "<total> doctors", in a muted paragraph with `aria-live="polite"`. No API or database file changed.

## Changes
- `web/src/pages/DoctorsPage.tsx`: adds the count paragraph (CO-1).

## Known
- REQ-1: the response total is shown above the table.
- REQ-2: singular for 1, plural otherwise.
- REQ-3: the count renders from the reloaded list data.
- REQ-4: same class and live region as the patient list.
- REQ-5: no other markup changed.
- REQ-6: only a web page file changed.

## Assumed
None

## Unknown
None

## Open questions
None
