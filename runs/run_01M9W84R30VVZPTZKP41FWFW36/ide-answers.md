# IDE answers: run_01M9W84R30VVZPTZKP41FWFW36

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:05:58Z
- answered_at: 2026-12-15T07:13:22Z
- answered_by: eng-3c51
- tool_use_id: toolu_01FCDajdBhJohAjTGUjYy1Hw
- question: Q-01: The ticket groups appointments, completed, cancelled and no-shows under "Today". Today, completed, cancelled and no-shows follow a Period selector (Today / Last 7 days / Last 30 days) and "Appointments today" is always today (DashboardPage.tsx#L10-L14, #L43-L59). The ticket forbids behaviour changes. What should the second group's heading say?
- options: Follow the period (default) | Always "Today" | "Today" + period group
- answer: Follow the period (default)

## A-02
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:05:58Z
- answered_at: 2026-12-15T07:13:22Z
- answered_by: eng-3c51
- tool_use_id: toolu_01FCDajdBhJohAjTGUjYy1Hw
- question: Q-02: With group headings, what should the dashboard tile labels say? Today they read "Total patients", "Appointments today", "Completed (Today)" and so on (DashboardPage.tsx#L41-L59). Existing tests find the tiles by those names.
- options: Short labels (default) | Keep current labels
- answer: Short labels (Patients, Doctors, Upcoming / Completed, Cancelled, No-shows), except keep "Appointments today" as the full label, because that tile always shows today and does not follow the period selector. Update the tests to match.

## A-03
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:05:58Z
- answered_at: 2026-12-15T07:13:22Z
- answered_by: eng-3c51
- tool_use_id: toolu_01FCDajdBhJohAjTGUjYy1Hw
- question: Q-03: Counts get thousands separators. The app already formats rupees with en-IN (format.ts#L11), which groups in lakhs: 1,47,700. International grouping gives 147,700. Both print 1,477. Which grouping should counts use?
- options: Indian en-IN (default) | International
- answer: Indian en-IN (default)

## A-04
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:05:58Z
- answered_at: 2026-12-15T07:13:22Z
- answered_by: eng-3c51
- tool_use_id: toolu_01FCDajdBhJohAjTGUjYy1Hw
- question: Q-04: Time slots must not show their state by colour alone. Today, booked slots are struck through and past slots are only faded (styles.css#L161-L162), and the doctor page writes "Past" as text (DoctorDetailPage.tsx#L177). How should the states be marked?
- options: Text + shape (default) | Shape only
- answer: Text + shape (default)

## A-05
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:13:31Z
- answered_at: 2026-12-15T07:14:49Z
- answered_by: eng-3c51
- tool_use_id: toolu_01EhpKvJr3f93eAKLfdhfXbc
- question: Q-05: Forms need fields grouped under section headings. Only the patient form has one today, "Medical history" (PatientFormPage.tsx#L138). Which sections should the three forms use?
- options: Proposed set (default) | Fewer sections
- answer: Use the proposed set. Book: Who (Doctor, Patient), When (Date, Time), Details (Reason for visit). Patient: Personal details (Full name, Date of birth, Gender, Status), Contact (Phone, Email, Address), Emergency contact (name, phone), Medical history (Blood group, Allergies, Chronic conditions, Current medications, Medical notes). Doctor: Profile (Full name, Specialization, Department), Contact (Phone, Email), Practice (Consultation fee, Slot length, Status).

## A-06
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:13:31Z
- answered_at: 2026-12-15T07:14:49Z
- answered_by: eng-3c51
- tool_use_id: toolu_01EhpKvJr3f93eAKLfdhfXbc
- question: Q-06: The ticket asks for skeleton rows while a list loads. Detail and form pages also show "Loading…" today (DoctorDetailPage.tsx#L50, PatientFormPage.tsx#L96). What should they show while loading?
- options: Skeleton block (default) | Lists only
- answer: Skeleton block on detail and form pages too, from one shared Loading component. Keep a screen-reader-only "Loading…" text with aria-live="polite" (or role="status") so the state is still announced; tests that look for "Loading…" by accessible text keep working.

## A-07
- step: plan
- attempt: 1
- asked_at: 2026-12-15T07:13:31Z
- answered_at: 2026-12-15T07:14:49Z
- answered_by: eng-3c51
- tool_use_id: toolu_01EhpKvJr3f93eAKLfdhfXbc
- question: Q-07: Should the error summary at the top of a form list only errors found in the browser, or also the field errors the API returns on a 400? Today the API's field errors already show under each field (BookAppointmentPage.tsx#L59).
- options: Both (default) | Browser checks only
- answer: Q-07: choose 1, "Both". An error summary that skips the API's field errors would be incomplete. Keeping the banner only for errors that aren't tied to a field avoids showing the same error twice.
