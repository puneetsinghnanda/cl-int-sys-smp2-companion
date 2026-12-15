---
schema: impact.v1
run_id: run_01M9WQMJ9R59455TG3J6NDMYYP
step: impact
attempt: 1
skill: impact-analysis@1.6.0
inputs:
  - {path: artifacts/HMS-47/run_01M9WQMJ9R59455TG3J6NDMYYP/req.md, sha256: 912c5c35a8e07ffdf690cae25256fa22da706bfa610dd430d668f667e4f16749}
  - {path: context/generated/module-map.json, sha256: 4158c8fcd239c22cb8f1029dd11f61d8839867ff8088bd9ab76197e2db96db4b}
  - {path: context/generated/api-inventory.json, sha256: ba024ab1b4b4151d26ce1afa77bd2dab1cec645ea737ce37f98e0e8674f795e9}
  - {path: context/generated/db-schema.json, sha256: e2a9d2990f6618ea5d55994a16c6264b0186b851cc3216014b812c4a4b98908a}
  - {path: context/architecture.md, sha256: 9faab093d10933a46f6473b25c80728f8745e597100e650cd2537bbafb2b595a}
  - {path: context/data-model.md, sha256: 2386ae151d54a73cdbe4fd9e0b69f8e8539c2870f5e52c12e5ed0191cfa95e55}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
claims:
  - {id: C1, text: "The doctor page is the component `DoctorDetailPage`", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L25"]}
  - {id: C2, text: "The web client reads one day of slots through the `/slots` endpoint of a doctor", cites: ["sample-system:web/src/api/client.ts#L68"]}
  - {id: C3, text: "The slot state of a day is computed by `slotStates`, shared by the day schedule and the Next 7 days summary", cites: ["sample-system:api/src/services/doctorService.ts#L158"]}
  - {id: C4, text: "The slots route of a doctor is the generated fact in `api/src/routes/doctors.ts`", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors/:id/slots"]}
  - {id: C5, text: "A day's appointments are read with `occupyingBetween`, which reads the appointment table without changing it", cites: ["sample-system:api/src/services/doctorService.ts#L149"]}
  - {id: C6, text: "Weekly availability is stored as `availability_block` rows with weekday and local wall-clock times", cites: ["context/data-model.md#doctors"]}
  - {id: C7, text: "An appointment has a status of SCHEDULED, COMPLETED, `CANCELLED` or NO_SHOW and spans starts_at to ends_at", cites: ["context/data-model.md#appointments"]}
  - {id: C8, text: "The doctor detail route is the generated fact in `api/src/routes/doctors.ts`; it already returns the doctor's status and availability", cites: ["context/generated/api-inventory.json#http:GET:/api/doctors/:id"]}
  - {id: C9, text: "An Inactive doctor gets no Next 7 days summary, shown by `INACTIVE`, so the same status check can hide the Week calendar", cites: ["sample-system:api/src/services/doctorService.ts#L75"]}
  - {id: C10, text: "The web module holds the doctor page and its client: `web/package.json`", cites: ["context/generated/module-map.json#module:sample-system:web"]}
  - {id: C11, text: "The api module holds the doctors router and the doctor service: `api/package.json`", cites: ["context/generated/module-map.json#module:sample-system:api"]}
  - {id: C12, text: "The doctor page facts are read from the product code of `DoctorDetailPage` because the context pack is behind the product repo", cites: ["sample-system:web/src/pages/DoctorDetailPage.tsx#L25", "runs/run_01M9WQMJ9R59455TG3J6NDMYYP/ide-answers.md#a-05"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
assumed: []
unknown: []
questions: []
modules:
  - {id: "module:sample-system:web", change: changed, cites: ["context/generated/module-map.json#module:sample-system:web", "sample-system:web/src/pages/DoctorDetailPage.tsx#L25", "runs/run_01M9WQMJ9R59455TG3J6NDMYYP/ide-answers.md#a-06"]}
  - {id: "module:sample-system:api", change: existing, cites: ["context/generated/module-map.json#module:sample-system:api", "sample-system:api/src/services/doctorService.ts#L158", "runs/run_01M9WQMJ9R59455TG3J6NDMYYP/ide-answers.md#a-06"]}
apis:
  - {id: "http:GET:/api/doctors/:id/slots", change: existing, cites: ["context/generated/api-inventory.json#http:GET:/api/doctors/:id/slots", "sample-system:web/src/api/client.ts#L68", "runs/run_01M9WQMJ9R59455TG3J6NDMYYP/ide-answers.md#a-06"]}
  - {id: "http:GET:/api/doctors/:id", change: existing, cites: ["context/generated/api-inventory.json#http:GET:/api/doctors/:id", "sample-system:api/src/services/doctorService.ts#L75"]}
tables:
  - {id: "table:appointment", change: existing, cites: ["context/data-model.md#appointments", "sample-system:api/src/services/doctorService.ts#L149"]}
  - {id: "table:availability_block", change: existing, cites: ["context/data-model.md#doctors"]}
  - {id: "table:doctor", change: existing, cites: ["context/data-model.md#doctors"]}
answers:
  - {id: A-05, kind: question, about: Q-01, answer: "Go on with the pack (proposed default)", decides: [C12]}
  - {id: A-06, kind: question, about: Q-02, answer: "Reuse the existing slots endpoint (proposed default)", decides: ["module:sample-system:web", "module:sample-system:api", "http:GET:/api/doctors/:id/slots"]}
---
# Impact analysis: HMS-47

## Summary
The Week calendar is a change to the web module's doctor page: it adds a section, week navigation and cell links, and reads a week of slots from the existing slots endpoint, once per day, as decided in A-06. The api module, both doctor routes and the three tables it reads (appointment, availability_block, doctor) are only read. The main risks are keeping the calendar on the same slot-state rule as the day schedule and a pack that is behind the product repo by 4 commits and 27 files (E-CTX-10), which the user accepted in A-05 by choosing to read the doctor page and slot code directly.

## Impacted modules
- module:sample-system:web: changed. The doctor page (`DoctorDetailPage`) gains the Week calendar, its week controls and links (REQ-1 to REQ-12, REQ-15, REQ-18). Its tests change too (REQ-16).
- module:sample-system:api: existing. Its slot rule (`slotStates`) is reused as is (REQ-14, REQ-17). A new week endpoint was not chosen (A-06).
- http:GET:/api/doctors/:id/slots: existing. The calendar calls it once per day of the shown week (A-06).
- http:GET:/api/doctors/:id: existing. It already gives the doctor's status and availability for the Inactive check (REQ-12, REQ-5).
- table:appointment: existing. Read through the slots endpoint, including Cancelled appointments that must not show as Booked (REQ-3, REQ-4).
- table:availability_block: existing. Read for the slot rows and the unavailable cells (REQ-5, REQ-18).
- table:doctor: existing. Read for status and slot length (REQ-12, REQ-14).

## Known
- REQ-1 to REQ-18: all known from the intent; each is covered by the web change above or by reuse of the existing api and tables.

## Assumed
None

## Unknown
None

## Open questions
None open.

Answered in the IDE:
- A-05, Q-01, context pack behind the product repo (E-CTX-10): user chose "Go on with the pack (proposed default)"; decided C12.
- A-06, Q-02, how the calendar gets a week of slots: user chose "Reuse the existing slots endpoint (proposed default)"; decided module:sample-system:web, module:sample-system:api and http:GET:/api/doctors/:id/slots.
