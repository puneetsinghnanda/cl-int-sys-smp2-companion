---
schema: context-section.v1
section: architecture
owner: eng-db6b
origin: human
status: reviewed
verified_at: {sample-system: 032acadf92615bdfa995288be37bd8d21414babd}
---

# Architecture {#architecture}

## Components {#components}
The API is layered: routes parse input and declare a permission, services hold the rules and
transactions, repositories hold the SQL. Each resource has its own router mounted under `/api`.
The web app talks to the API only through `web/src/api/client.ts`.
Sources: sample-system:api/src/app.ts#L27-L34, sample-system:web/src/api/client.ts#L47

## Identity {#identity}
Every API request passes through `identify`, which sets the actor; routes call `requirePermission`.
In the MVP every request is the actor `staff` and every permission is granted. Sign-in replaces these
two functions only.
Sources: sample-system:api/src/auth/identity.ts#L25-L45

## Time and slots {#time-and-slots}
Instants are stored in UTC. Availability, slots and "today" use the hospital time zone
(`HOSPITAL_TZ`, default Asia/Kolkata). A slot starts at the start of an availability block and steps
by the doctor's slot length; it must end inside the block.
Sources: sample-system:api/src/config.ts#L33-L34, sample-system:api/src/lib/slots.ts#L10-L26

## Double-booking {#double-booking}
The database, not the service, is the final guard: exclusion constraints forbid overlapping Scheduled
appointments per doctor and per patient. The service turns those violations into 409 responses.
Sources: sample-system:db/migrations/20261016T090300__create_appointments.sql#L19-L26, sample-system:api/src/services/appointmentService.ts#L154-L164

## Read models for the UI {#read-models}
Some endpoints exist only to feed one screen and return counts and names, never contact details or
medical history. `GET /api/dashboard` adds `insights` (figures for the tiles) and `attention` (the
"Needs attention" list: past Scheduled appointments without an outcome, Inactive doctors still holding
bookings, and bookings outside a doctor's current availability). `GET /api/dashboard/schedule` returns one
local day doctor by doctor for the timeline. `GET /api/search` searches patients, doctors and
appointment codes for the top bar, five results per group. `GET /api/doctors/:id/availability-days` gives
consecutive local days with their free-slot counts for the booking date strip.
Sources: sample-system:api/src/services/dashboardService.ts#L14-L48, sample-system:api/src/services/dashboardService.ts#L76-L85, sample-system:api/src/services/searchService.ts#L20-L23, sample-system:api/src/routes/doctors.ts#L62-L68

## Web shell {#web-shell}
Every page renders inside one layout: a sidebar (`NavBar`) and a top bar (`TopBar`) with the global
search, Register patient and Book appointment. Pages are client-side routes in `web/src/App.tsx`.
Sources: sample-system:web/src/components/Layout.tsx#L8-L13, sample-system:web/src/App.tsx#L24-L41

## Deployment shape {#deployment-shape}
Render builds all workspaces, then runs migrate, seed-if-empty and the API, which also serves
`web/dist`. Health check: `GET /api/health`.
Sources: sample-system:render.yaml#L12-L14

## Open points {#open-points}
- No background jobs exist yet. Reminders or clean-ups would be the first.
