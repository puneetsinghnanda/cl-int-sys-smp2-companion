# IDE answers: run_01M8P1T168Q555GDCGKXS5E1NJ

Written by the tsl post-tool hook from AskUserQuestion. Do not edit: artifacts cite these
entries as the user's own answers.

## A-01
- step: req
- attempt: 1
- asked_at: 2026-11-30T11:01:35Z
- answered_at: 2026-11-30T11:02:45Z
- answered_by: eng-dffd
- tool_use_id: toolu_01TNy9XiTpi8eKFTWvG41Vmu
- question: Q-01: When the doctor's specialization or department is itself Inactive, should the appointment page mark it? The doctor page appends " (Inactive)" to both; the doctors list shows the plain name.
- options: Append (Inactive) (proposed default) | Plain name, no marker
- answer: Append (Inactive) (proposed default)

## A-02
- step: req
- attempt: 1
- asked_at: 2026-11-30T11:01:35Z
- answered_at: 2026-11-30T11:02:45Z
- answered_by: eng-dffd
- tool_use_id: toolu_01TNy9XiTpi8eKFTWvG41Vmu
- question: Q-02: The glossary has no entries for Specialization, Department or Consultation fee. Should they mean what the data model says (a doctor has one specialization, one department and a fee in integer paise)?
- options: Use data model meaning (proposed default) | Ask the product owner
- answer: Use data model meaning (proposed default)

## A-03
- step: design
- attempt: 1
- asked_at: 2026-11-30T11:09:29Z
- answered_at: 2026-11-30T11:09:54Z
- answered_by: eng-dffd
- tool_use_id: toolu_01SSLRqiY6VjzBLycZcB1ws5
- question: Q-01: GET /api/appointments/:id has to carry the doctor's specialization, department and fee. Today its `doctor` object has only id, code and fullName. Which shape should the response use?
- options: Extend doctor (proposed default) | New doctorDetails object | Web calls GET /api/doctors/:id
- answer: Extend doctor (proposed default)
