---
schema: secure-review.v1
run_id: run_01M8NZ74V8E66NN70SMKSBDNPJ
step: secrev
attempt: 2
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-28/run_01M8NZ74V8E66NN70SMKSBDNPJ/impl.md
    sha256: ee67c9415a048d75084412d4dd41c9a1ee34d88bc8edc034b4f9620eebb85f0e
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The weekday filter is checked against a fixed allow-list, `WEEKDAY_VALUES` ('1' to '7')."
    cites: ["sample-system:api/src/services/doctorService.ts#L26"]
  - id: C2
    text: "The service reads the filter with `oneOf('weekday'`, so any other value is rejected before SQL is built."
    cites: ["sample-system:api/src/services/doctorService.ts#L49"]
  - id: C3
    text: "The EXISTS clause binds the weekday as a query parameter through `p(f.weekday)`, never as SQL text."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L95"]
  - id: C4
    text: "weekdaysByDoctor binds the page's ids as one array parameter, `ANY($1::int[])`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L152"]
  - id: C5
    text: "GET /api/doctors still requires `requirePermission('doctors:read')`; the change adds no route."
    cites: ["sample-system:api/src/routes/doctors.ts#L14"]
  - id: C6
    text: "In the MVP every request is the actor `staff` and every permission is granted."
    cites: ["context/architecture.md#identity"]
  - id: C7
    text: "A rejected oneOf value gets the fixed text `must be one of` the allowed values; the submitted value is not echoed."
    cites: ["sample-system:api/src/lib/validate.ts#L65"]
  - id: C8
    text: "The page builds the banner text from the API's field names and messages in `withFieldMessages`."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L15"]
  - id: C9
    text: "The banner renders its message as React text, `{message}`, not as HTML."
    cites: ["sample-system:web/src/components/ErrorBanner.tsx#L4"]
  - id: C10
    text: "Logs carry method, route and error message only, `never request bodies`, contact details or medical history."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C11
    text: "The secrets scan reported no results: `\"results\": []`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/verifier/impl/a1/secrets.sarif#L14"]
  - id: C12
    text: "One SAST hit is in the unchanged `/src/api/src/lib/codes.ts` (non-literal RegExp)."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/verifier/impl/a1/sast.sarif#L78"]
  - id: C13
    text: "One SAST hit is in the unchanged `/src/api/src/middleware/errorHandler.ts` (format string)."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/verifier/impl/a1/sast.sarif#L107"]
  - id: C14
    text: "Two SAST hits are mutable action tags in the unchanged `/src/.github/workflows/ci.yml`."
    cites: ["runs/run_01M8NZ74V8E66NN70SMKSBDNPJ/verifier/impl/a1/sast.sarif#L20"]
  - id: C15
    text: "The weekday labels come from the fixed `WEEKDAYS` list, not from user input."
    cites: ["sample-system:web/src/lib/format.ts#L3"]
  - id: C16
    text: "availability_block has the `availability_block_no_overlap` GiST exclusion constraint on doctor_id and weekday, whose index backs the per-doctor, per-weekday EXISTS lookup."
    cites: ["sample-system:db/migrations/20261016T090100__create_doctors.sql#L30"]
  - id: C17
    text: "The service calls `weekdaysByDoctor(ids)` once, with only the ids of the rows on the current page."
    cites: ["sample-system:api/src/services/doctorService.ts#L69"]
  - id: C18
    text: "Lists answer at most `20 per page`, which bounds the ids passed to weekdaysByDoctor."
    cites: ["context/conventions.md#lists"]
trace: [REQ-1, REQ-8, REQ-15, REQ-18, REQ-21]
known: [REQ-1, REQ-8, REQ-15, REQ-18, REQ-21]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: f4d529a446a7c72a95f1bdd3c07df93a444ce815fa0fb74fa020483f3ace6bca
  - kind: secrets
    report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings: []
resolves:
  - id: F-2
    how: "The Resource use bullet now cites the page-bounded weekdaysByDoctor call (C17, C18) and the availability_block exclusion-constraint index that backs the EXISTS lookup (C16)."
---
# Secure code review: HMS-28

## Summary
The risk is low and there are no findings. The change adds one optional query parameter to an
existing, permission-guarded read route (C5, C6), plus a read-only weekday list and a page filter
and column.

- **SQL injection.** The weekday input is checked against a fixed allow-list before any SQL is built
  (C1, C2). Both new SQL fragments bind their values as parameters, never as text (C3, C4).
- **Cross-site scripting.** The new banner text is made from the API's own field names and fixed
  messages, and the rejected value is not echoed (C7, C8). It is rendered as React text (C9), and
  the weekday labels come from a constant list (C15).
- **Data and logging.** The new data, which weekdays a doctor works, is already shown on the doctor
  page. It is not personal or medical data, and the change adds no logging (C10).
- **Scans.** The secrets scan is empty (C11). The 4 SAST hits are all in files this change does not
  touch (C12, C13, C14), so they are not counted here.

## Findings
None.

Checked and found clean:
- **Input validation.** `weekday` accepts only '1' to '7'. Anything else is a 400 VALIDATION before
  the repository runs (C1, C2, C7).
- **Injection.** The EXISTS clause binds the weekday with `p(...)`. weekdaysByDoctor binds the page's
  ids as `$1::int[]` and does not concatenate them (C3, C4).
- **Authorisation.** No new route. GET /api/doctors keeps `requirePermission('doctors:read')` (C5, C6).
- **Output encoding.** withFieldMessages builds a plain string, and ErrorBanner renders it as text.
  Field messages are fixed server strings that do not echo the input (C7, C8, C9).
- **Error leakage.** Only the field names and validation messages already in the 400 body are shown.
  There are no stack traces or SQL errors (C7, C8).
- **Personal data and logging.** Weekdays are working days, not patient or contact data. No log lines
  were added (C10).
- **Dependencies.** No package or lock file changed; the change touches 7 source and test files.
- **Resource use.** weekdaysByDoctor runs once per request, with only the ids on the current page
  (C17), which is at most 20 per page (C18). The EXISTS subquery matches on doctor_id and weekday,
  and the GiST index of the `availability_block_no_overlap` exclusion constraint on those columns
  backs it (C16). Neither query adds unbounded work or extra round trips per row.
- **Scans.** Secrets: no results (C11). SAST: 4 results, all in unchanged files: the non-literal
  RegExp in codes.ts (C12), the format string in errorHandler.ts (C13), and two mutable action tags
  in ci.yml (C14). None is in a file this change touches.

## Resolved findings
- F-2: The Resource use bullet now cites the page-bounded weekdaysByDoctor call (C17, C18) and the availability_block exclusion-constraint index that backs the EXISTS lookup (C16).

## Known
- REQ-1: the weekdays column data comes from a parameterised, read-only query (C4) and shows constant labels (C15).
- REQ-8: the weekday filter is allow-listed and bound as a parameter (C1, C2, C3).
- REQ-15: the weekday in the page address only reaches the API through the same allow-list (C2).
- REQ-18: an invalid value gets a fixed message that does not echo the input, rendered as text (C7, C9).
- REQ-21: the route's permission and the logging behaviour are unchanged (C5, C10).

## Assumed
None.

## Unknown
None.

## Open questions
None.
