---
schema: secure-review.v1
run_id: run_01M8VCF14RW016D4BGFNMFWNYP
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-28/run_01M8VCF14RW016D4BGFNMFWNYP/impl.md
    sha256: 92a9707bb3d3a40a1904824ba1729fdc2daa6e7d5002331661000ad83564e7e4
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The new weekday condition passes its value as a bind parameter through `p(f.weekday)`, never as SQL text."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L100"]
  - id: C2
    text: "The weekday is accepted only from the fixed list `WEEKDAY_VALUES` ('1' to '7') before it reaches the repository."
    cites: ["sample-system:api/src/services/doctorService.ts#L17"]
  - id: C3
    text: "The service validates the query value with `f.oneOf('weekday', WEEKDAY_VALUES)`, so any other value is a field error."
    cites: ["sample-system:api/src/services/doctorService.ts#L46"]
  - id: C4
    text: "The weekdays sub-select is a fixed string with no user input; it correlates only on `ab.doctor_id = d.id`."
    cites: ["sample-system:api/src/repositories/doctorRepo.ts#L33"]
  - id: C5
    text: "GET /api/doctors stays behind `requirePermission('doctors:read')`; no route was added or changed."
    cites: ["sample-system:api/src/routes/doctors.ts#L14"]
  - id: C6
    text: "Every API request passes `identify` and routes declare `requirePermission`."
    cites: ["context/architecture.md#identity"]
  - id: C7
    text: "A rejected value answers with the standard error shape `ValidationError`, one message per field, with no SQL or stack."
    cites: ["context/conventions.md#errors"]
  - id: C8
    text: "Logs carry method, route and error message only, `never request bodies`; the change adds no logging."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C9
    text: "The page renders the weekday options from the constant `WEEKDAYS` list through React, which escapes text."
    cites: ["sample-system:web/src/pages/DoctorsPage.tsx#L64"]
  - id: C10
    text: "The new `weekdays` field holds only weekday numbers, no contact details or medical history."
    cites: ["sample-system:api/src/types.ts#L47"]
  - id: C11
    text: "The exclusion constraint `availability_block_no_overlap` keys on doctor_id and weekday, giving the EXISTS and sub-select an index."
    cites: ["sample-system:db/migrations/20261016T090100__create_doctors.sql#L30"]
trace: [REQ-10, REQ-19, REQ-25, REQ-26]
known: [REQ-10, REQ-25, REQ-26]
assumed: []
unknown: []
questions: []
scans:
  - kind: sast
    report_sha256: f4d529a446a7c72a95f1bdd3c07df93a444ce815fa0fb74fa020483f3ace6bca
  - kind: secrets
    report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131
findings: []
---
# Secure code review: HMS-28

## Summary
Overall risk is low, and the review found no security weakness. The change adds one optional query
parameter, `weekday`, and one read-only response field, `weekdays`, to an existing endpoint:
- **Input validation:** the value is accepted only from the fixed set '1' to '7' (C2, C3).
- **Query safety:** it is bound as a SQL parameter (C1), and the new sub-select contains no user
  input (C4).
- **Access:** the route keeps its read permission (C5, C6); no route was added.
- **Errors:** a bad value gets the standard field error, with no SQL or stack details (C7).
- **Logging and data:** nothing new is logged (C8), and the new field carries no personal data
  (C10). The page renders constant labels and numbers through React's escaping (C9).
- **Load:** the new EXISTS and sub-select are served by the existing exclusion-constraint index on
  `availability_block`, so they add no unindexed scans (C11).

The SAST and secrets scans from the verifier are attached unchanged by hash. No dependency, CI,
migration or secret file changed.

## Findings
None.

## Known
- REQ-10: the weekday filter is parameterised and validated (C1, C2, C3), and indexed (C11).
- REQ-25: a value outside 1 to 7 is rejected with the standard field error (C3, C7).
- REQ-26: the page shows that error message as text in the error banner, which escapes it, and the options are constants (C9).
- REQ-19: the weekday in the page address is passed through the same API validation (C3); nothing reads it unchecked.

## Assumed
None.

## Unknown
None.

## Open questions
None.
