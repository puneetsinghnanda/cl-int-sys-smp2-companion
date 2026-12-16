---
schema: context-section.v1
section: test-strategy
owner: eng-db6b
origin: human
status: reviewed
verified_at: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
---

# Test strategy {#test-strategy}

## Layers {#layers}
API tests use Vitest and Supertest against a throwaway PostgreSQL 16 with a fixed clock. Web tests use
Vitest with jsdom and Testing Library. The db workspace tests the seed and the migrations.
Sources: sample-system:api/vitest.config.mts#L9-L10, sample-system:web/vitest.config.mts#L10

## Requirement IDs {#requirement-ids}
Every PRD requirement has at least one test whose name starts with its ID (DOC-1, APT-4, ...).
New requirements get new IDs and tests. The UX redesign's tests use UX-1 to UX-14; those IDs are named
in code and tests but not yet in `docs/PRD.md`.
Sources: sample-system:docs/PRD.md#L250, sample-system:api/test/ux-redesign.test.ts#L1, sample-system:web/src/__tests__/ux-redesign.test.tsx#L25

## Database for tests {#database-for-tests}
The harness starts a temporary cluster from PostgreSQL 16 binaries or uses `HMS_TEST_DATABASE_URL`.
Without either, database tests are skipped. Tests never touch Neon.
Sources: sample-system:db/testing/pg-harness.ts#L10-L11

## How to run {#how-to-run}
`npm run lint`, `npm run typecheck` and `npm test` at the repository root; CI runs the same on every
pull request.
Sources: sample-system:package.json#L17-L19

## Gaps {#gaps}
- Web tests cover the dashboard (tiles, outcomes, timeline), the app shell, global search, booking,
  the appointment list and side panel, the patient record, the patient list's Next appointment column,
  the doctor list's Today column, the doctor page's No-shows count, the slot picker and formatting.
  The doctor and patient forms and Settings have no web tests, and no page is tested end to end in a
  browser.
- The verifier skips coverage (the project has no coverage script), so no run reports coverage.
Sources: sample-system:web/src/__tests__/DashboardPage.test.tsx#L1, sample-system:web/src/__tests__/ux-redesign.test.tsx#L25, sample-system:web/src/__tests__/PatientsPage.test.tsx#L1, sample-system:web/src/__tests__/DoctorsPage.test.tsx#L1, sample-system:web/src/__tests__/DoctorDetailPage.test.tsx#L1
