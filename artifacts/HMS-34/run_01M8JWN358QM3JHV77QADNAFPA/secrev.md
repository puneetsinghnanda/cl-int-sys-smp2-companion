---
schema: secure-review.v1
run_id: run_01M8JWN358QM3JHV77QADNAFPA
step: secrev
attempt: 1
skill: secure-code-review@1.4.0
inputs:
  - path: artifacts/HMS-34/run_01M8JWN358QM3JHV77QADNAFPA/impl.md
    sha256: d4950ff2886f01d504f115f14e00741b95a9d1f19f1939fb9655903c8ef4b0d8
  - path: context/conventions.md
    sha256: dc53d94ec34eb193eeb06fdd0db19eb86a24c29f7d3c434e7c212d61038ca852
  - path: context/architecture.md
    sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a
pack_sha:
  sample-system: 7681f87749883d71abb4011d118366ca1242e1cc
claims:
  - id: C1
    text: "The sweep's SQL binds the cutoff and actor as parameters (`[cutoff, actor]`), with no string-built values."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L181"]
  - id: C2
    text: "The sweep updates every due row in one statement (`WHERE status = 'SCHEDULED' AND starts_at <= $1`), with no row limit."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L173"]
  - id: C3
    text: "A failed sweep logs only the error message (`stale sweep failed`), never row data, as the logging rule asks."
    cites: ["sample-system:api/src/server.ts#L24"]
  - id: C4
    text: "Logs carry method, route and error message only, never request bodies, contact details or `medical` history."
    cites: ["context/conventions.md#logging-and-data"]
  - id: C5
    text: "Every API request passes through `identify`, and routes declare a permission; the change adds no route."
    cites: ["context/architecture.md#identity"]
  - id: C6
    text: "The sweep writes the fixed actor `SYSTEM_ACTOR`, which no request can set."
    cites: ["sample-system:api/src/services/appointmentService.ts#L17"]
  - id: C7
    text: "The new migration only replaces two CHECK constraints (`DROP CONSTRAINT appointment_status_check`); it adds no grants, roles or data."
    cites: ["sample-system:db/migrations/20261129T060000__appointment_stale_status.sql#L3"]
trace: [REQ-2, REQ-6, REQ-7, REQ-8]
known: [SF-1]
assumed: []
unknown: []
questions: []
scans:
  - {kind: sast, report_sha256: 6c2fb09e87b4b30480c58fca70729c18b149e4b220a17e3b8414a97965c58f42}
  - {kind: secrets, report_sha256: 44db21a7136e1c4b99facc372571da85962dce6bfd05d6bdf4ade5a119c96131}
findings:
  - id: SF-1
    severity: minor
    text: "The hourly sweep marks every due appointment in one unbounded UPDATE, so its first run after deploy (or after a long idle sleep) can lock many appointment rows at once and delay staff requests; batch it with a row limit per run."
    cites: ["sample-system:api/src/repositories/appointmentRepo.ts#L173"]
---
# Secure code review: HMS-34

## Summary
Overall risk is low. The change adds no route, no dependency and no new input from requests. Existing routes keep their `identify` and permission checks (C5). The new SQL is parameterised (C1). The sweep writes a fixed actor that no request can set (C6), and its failure log carries only the error message, in line with the logging rule (C3, C4). The migration only replaces two CHECK constraints (C7).
The one finding is minor and about availability. The sweep updates every due row in a single unbounded statement (C2). After a deploy, or after the service wakes from a long sleep, that one statement can hold locks on many appointment rows at once (SF-1).
The attached SAST and secrets reports are included by hash only; I added no result of my own for them.

## Findings
- SF-1 (minor): the hourly sweep is a single unbounded UPDATE over all due appointments (sample-system:api/src/repositories/appointmentRepo.ts#L173). Fix direction: limit the rows each run changes and loop until none are left.

## Known
- SF-1: read directly in the changed repository code (C2).

## Assumed
None.

## Unknown
None.

## Open questions
None.
