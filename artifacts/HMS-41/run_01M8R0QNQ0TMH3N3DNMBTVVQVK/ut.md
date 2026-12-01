---
schema: ut-result.v1
run_id: run_01M8R0QNQ0TMH3N3DNMBTVVQVK
step: ut
attempt: 1
skill: unit-test@1.5.0
inputs:
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/impl.md
    sha256: a86fd2ba1b1c8a0485fc06e0faa1523d1eaca427869ee53e517cbfbd3b35bea5
  - path: artifacts/HMS-41/run_01M8R0QNQ0TMH3N3DNMBTVVQVK/split.md
    sha256: 2921962ec485c095dcaf9637c74b097efac78076513435e86ef69a7363b5ada5
  - path: context/test-strategy.md
    sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba
  - path: context/generated/test-layout.json
    sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "Web tests use `Vitest with jsdom` and Testing Library."
    cites: ["context/test-strategy.md#layers"]
  - id: C2
    text: "The doctor list page tests live in `web/src/__tests__/DoctorsPage.test.tsx`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]
  - id: C3
    text: "The patient list has the match count tests this file follows: `PatientsPage match count (LIVE-1)`."
    cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]
  - id: C4
    text: "The API test for the list total with search and filters exists: `DOC-2: lists 20 per page by name, with search and filters`."
    cites: ["context/generated/test-layout.json#test:sample-system:api/test/doctors.test.ts"]
  - id: C5
    text: "The verifier reports no coverage because `the project has no coverage script`."
    cites: ["context/test-strategy.md#gaps"]
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-10, REQ-11]
assumed: []
unknown: [{id: U-1, blocking: false}]
questions: []
code:
  - repo: sample-system
    base_sha: 5e0b78b7d12569eba00e766dc8c4c178a4b87f42
    head_sha: 3259c704fea14f443072b3384b9257d5a6c81b5b
    diff_sha256: 70bb7955593dbe2e0abc65663f2cb75f75a0425ed6d6634c31d5918678363ccc
    files: ["web/src/__tests__/DoctorsPage.test.tsx"]
---
# Unit tests: HMS-41

## Summary
The new tests cover the doctor count on the doctor list page: its text, its place above the table, its
total over all pages, search and each filter, loading, failure, style, announcement and the unchanged
rest of the page. They use 25 invented doctors answered by a stubbed API that filters and cuts pages of
20 like the real one, so a count of the rows on the page fails. No network call is made. tsl records the
test result in checks.json when it runs the verifier (H3); the verifier reports no coverage because the
project has no coverage script.

## Tests
`web/src/__tests__/DoctorsPage.test.tsx`, block "DoctorsPage match count (HMS-41)":

- The first page of 25 doctors shows "25 doctors" directly above the table, with only 20 rows below it:
  REQ-1, REQ-3, S-1 AC1.
- The second page, with the 21st to the 25th doctor, still shows "25 doctors": REQ-1, S-1 AC2.
- One match reads "1 doctor": REQ-2, S-1 AC3.
- No match reads "0 doctors": REQ-3, S-1 AC4.
- The 25th doctor, Inactive, is counted when the status filter is not set: REQ-1, S-1 AC5.
- A search typed on the second page changes "25 doctors" to "1 doctor": REQ-4, S-2 AC1.
- A department chosen on top of a search changes "12 doctors" to "1 doctor", only the 12th meets both:
  REQ-1, REQ-4, S-2 AC2.
- A specialization that no doctor has changes the count to "0 doctors": REQ-4, S-2 AC3.
- The status filter gives "24 doctors" for Active, then "1 doctor" for Inactive: REQ-4, S-2 AC4.
- Clearing the search changes "1 doctor" back to "25 doctors": REQ-4, S-2 AC5.
- While a search change loads, "25 doctors" stays, then "1 doctor" replaces it: REQ-11, S-3 AC1, S-3 AC2.
- While a filter change loads, "25 doctors" stays, then "1 doctor" replaces it: REQ-11 for a filter. The
  search and the filter case both fail if the count is hidden while loading, the option the user did not
  choose.
- A failed first request shows the error and no count: REQ-10, S-3 AC3.
- A failed request after a filter change shows the error and no count: REQ-10, S-3 AC4. It fails if the
  last count is kept, the option the user did not choose.
- The first load shows the loading message and no count: REQ-1, REQ-7, S-3 AC5.
- The count has the same element, class and inline style as the patient list count: REQ-5, S-4 AC1; and
  the same announcement attributes: REQ-6, S-4 AC2.
- A new total changes the text inside the same live region, so it is announced: REQ-6, S-4 AC2.
- With matching doctors, the search, filters, columns, rows, their order and the page controls are
  unchanged: REQ-7, S-4 AC3.
- With no match, the empty-list message and the page controls are unchanged: REQ-7, S-4 AC4.
- The page sends one unchanged doctor list request and no other for the count: REQ-8, part of S-4 AC5.

## Known
- REQ-1: total over all pages, place above the table, combined search and filter, no count on first load.
- REQ-2: singular text.
- REQ-3: plural text, also for zero.
- REQ-4: search, department, specialization, status and cleared search.
- REQ-5: same element, class and inline style as the patient list count.
- REQ-6: same announcement attributes, and the same live region across a change.
- REQ-7: unchanged page with and without matches, and on first load.
- REQ-8: the doctor list request is unchanged.
- REQ-10: error and no count, on the first and on a later request.
- REQ-11: previous count kept for a pending search and a pending filter.

## Assumed
None

## Unknown
- U-1 (non-blocking): the file comparison of S-4 AC5 (no API file and no database file differs; REQ-8 and
  REQ-9) is a property of the diff and cannot be unit-tested. The change artifact lists the only
  production file changed, `web/src/pages/DoctorsPage.tsx`. Question it raises: none is put to anyone; the
  diff itself answers it.

## Open questions
None
