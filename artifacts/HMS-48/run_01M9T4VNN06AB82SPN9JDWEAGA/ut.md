---
schema: ut-result.v1
run_id: run_01M9T4VNN06AB82SPN9JDWEAGA
step: ut
attempt: 4
skill: unit-test@1.6.0
inputs:
  - {path: artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/impl.md, sha256: eed5d4d832874279a9201e94382f5bc2aab2ec14d9cf42b8e5fa1689bee3a2ba}
  - {path: artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/plan.md, sha256: 3675e5140a10ee9c47fdd07743c7da2e5319934f50c75ec9e2f93f9c852d0857}
  - {path: context/test-strategy.md, sha256: f4bbc9d5d63dfc433c9fe466a7aa71a4fad0147baafe1f47db0c06e117ce6cba}
  - {path: context/generated/test-layout.json, sha256: c0752ab8543e23547679dbe34f6381f656d36b0eb5506efb2a56f94dcb729cd6}
pack_sha: {sample-system: 7681f87749883d71abb4011d118366ca1242e1cc}
code:
  - repo: sample-system
    base_sha: 83aa2f8cba938315b398d5b395033a2430a9c929
    head_sha: f92b9702d00aaa35ce0b88898d5978248df30a47
    diff_sha256: a4e90f39ac0f81e4e7c2ee2da7dcb6f255d5c5f598e8a19efd8a12b1cbad0988
    files:
      - web/src/__tests__/DoctorDetailPage.test.tsx
      - web/src/__tests__/DoctorsPage.test.tsx
      - web/src/__tests__/NavBar.test.tsx
      - web/src/__tests__/PatientsPage.test.tsx
      - web/src/__tests__/SettingsPage.test.tsx
      - web/src/__tests__/styles.test.ts
resolves:
  - {id: F-1, how: "The misleading rule-order test is replaced by a check that a flagged row uses the warning token, a todo for the hover case, and an Unknown item reporting that hover overrides the flagged colour."}
claims:
  - {id: C1, text: "Web tests use `Vitest with jsdom` and Testing Library.", cites: ["context/test-strategy.md#layers"]}
  - {id: C2, text: "Every test name starts with its requirement ID, as the strategy asks (`starts with its ID`).", cites: ["context/test-strategy.md#requirement-ids"]}
  - {id: C3, text: "The verifier skips coverage because the project has `no coverage script`.", cites: ["context/test-strategy.md#gaps"]}
  - {id: C4, text: "The patients list tests live in `web/src/__tests__/PatientsPage.test.tsx`.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/PatientsPage.test.tsx"]}
  - {id: C5, text: "The doctors list tests live in `web/src/__tests__/DoctorsPage.test.tsx`.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorsPage.test.tsx"]}
  - {id: C6, text: "The doctor page tests live in `web/src/__tests__/DoctorDetailPage.test.tsx`.", cites: ["context/generated/test-layout.json#test:sample-system:web/src/__tests__/DoctorDetailPage.test.tsx"]}
  - {id: C7, text: "All styling under test is in `web/src/styles.css`.", cites: ["artifacts/HMS-48/run_01M9T4VNN06AB82SPN9JDWEAGA/impl.md#claim:C1"]}
  - {id: C8, text: "Other link cells stay as they are (`Keep, style as quiet`), so a test checks the Today link is still there.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-01"]}
  - {id: C9, text: "Inactive uses the `Amber warning hue`, so a test fails if it shared the neutral Active look.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-02"]}
  - {id: C10, text: "`All numeric columns` are right-aligned, so Fee, Today, Age, Doctors, Booked and Free each get a test.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-03"]}
  - {id: C11, text: "The Settings table is included (`Yes, include Settings`), so it has its own test file.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-04"]}
  - {id: C12, text: "The token check reads raw colour values only inside `:root` (`Yes, confirm`).", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-05"]}
  - {id: C13, text: "The focus ring stays blue (`Keep blue focus ring`), so a test pins `--focus`.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-06"]}
  - {id: C14, text: "Danger, error and warning colours stay (`No, they stay`), so a test pins them.", cites: ["runs/run_01M9T4VNN06AB82SPN9JDWEAGA/ide-answers.md#a-07"]}
  - {id: C15, text: "The row hover rule is `tbody tr:hover td`, specificity (0,1,3).", cites: ["sample-system:web/src/styles.css#L128"]}
  - {id: C16, text: "The flagged row rule is `tr.flagged td`, specificity (0,1,2), so hover outranks it.", cites: ["sample-system:web/src/styles.css#L129"]}
trace: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18]
known: [REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, REQ-18]
assumed: [AS-1]
unknown:
  - {id: U-1, blocking: false}
  - {id: U-2, blocking: false}
  - {id: U-3, blocking: false}
questions: []
---
# Unit tests: HMS-48

## Summary
These tests cover the HMS-48 restyle in the web workspace, using Vitest with jsdom and Testing Library (C1). Each test name starts with its requirement ID (C2).

- **Rendered markup.** Page and component tests check what a user can see: the sidebar links and icons, the current-page marker, which cells link where, which cells are numeric, the muted em dash, badge classes and the full placeholder.
- **Stylesheet rules.** jsdom has no layout engine, so a new `styles.test.ts` reads `web/src/styles.css` (C7) as text. It checks the tokens, that no colour literal sits outside `:root`, that no rule sets a shadow, the 767 px media query, the table, badge and filter rules, and the badge contrast and hue, which it computes from the token values.
- **Your answers.** Each answer you gave has a test that fails if the code had followed the other option (C8 to C14).

Test results and coverage are not in this artifact. tsl records them in checks.json when it runs the verifier (H3). Coverage stays empty because the project has no coverage script (C3).

Review finding resolved:
- F-1: The misleading rule-order test is replaced by a check that a flagged row uses the warning token, a todo for the hover case, and an Unknown item reporting that hover overrides the flagged colour. The reviewer was right: `tbody tr:hover td` (C15) outranks `tr.flagged td` (C16) whatever their order. The bug is in the stylesheet, which this step does not change (U-3).

Earlier verifier failures (attempts 1 and 2): styles.test.ts now reads styles.css from disk by a path under the working directory. Attempt 1 imported the CSS with `?raw` and got an empty string; attempt 2 built a URL from `import.meta.url`, which `readFileSync` refused under jsdom. Both were faults in the test file, not in the code. In attempt 1 the other 8 web test files passed.

## Tests
`web/src/__tests__/styles.test.ts` (new):
- REQ-4 edge (AC-4): the stylesheet was actually read (it holds `:root` and more than 1000 characters), so the checks below cannot pass on an empty stub.
- REQ-1 (AC-1): `:root` holds a system font stack, 4 to 5 font sizes, spacing in multiples of 4 px and an 8 to 10 px radius.
- REQ-1 edge (AC-1): no border-radius, padding or gap outside `:root` uses a raw rem value; every radius is a token or 50%.
- REQ-2 (AC-2): the accent stays `#0b6e6e`, the focus ring `#1a73e8` (C13), danger and warning keep their values (C14), and links, the current nav item and the danger button use their tokens.
- REQ-2 edge (AC-2): the page, surface and border tokens are neutral, with channel spread of 12 or less.
- REQ-3 (AC-3): every box-shadow is `none`, and tables, tiles, details panels and the sidebar use the border token.
- REQ-4 (AC-4): no hex, rgb or hsl colour value outside `:root` (C12).
- REQ-4 (AC-4): no component `.tsx` file sets an inline colour or background, or holds a colour value.
- REQ-6 (AC-6): the current link has a tinted background and no underline.
- REQ-7 (AC-7): the shell has two columns, and the `max-width: 767px` media query switches it to one, so the sidebar stacks above the content.
- REQ-9 (AC-9): header labels are muted, rows have a border-token divider and a hover background.
- REQ-9 edge (AC-9): a flagged row that is not hovered uses the warning background token, and the hover rule does not use it.
- REQ-9 edge (AC-9), todo: a hovered flagged row keeps its warning colour. This is a known gap, not a passing test (U-3).
- REQ-10 (AC-10): `.num` is right-aligned with tabular digits.
- REQ-12 (AC-13): every badge has a dot drawn before its label.
- REQ-12 (AC-13), one case each for Scheduled, Active, Completed, Cancelled, No-show and Inactive: text contrast is at least 4.5:1 and the text hue is within 20° of the tint.
- REQ-12 edge (AC-13): the contrast helper fails a pale text colour, so the check above can fail.
- REQ-13 (AC-14): Active is neutral and differs from teal Scheduled; Inactive uses the amber warning tokens (C9); the old shared Active/Scheduled rule is gone.
- REQ-14 (AC-15): `--control-h` is 40px, and filter inputs, selects and the dashboard Period select use it.
- REQ-15 (AC-16): selects and date inputs drop the browser look and get a CSS-drawn chevron; the native date icon is hidden; the shared border radius applies.
- REQ-15 (AC-16): the search input is 20rem wide.

`web/src/__tests__/NavBar.test.tsx` (new):
- REQ-5 (AC-5): exactly five links in the same order, names unchanged; Settings still goes to `/settings`.
- REQ-5 (AC-5): each link starts with an svg that is aria-hidden and not focusable.
- REQ-6 (AC-6): on `/patients` only Patients is current (`aria-current="page"`).
- REQ-6 edge (AC-6): Dashboard is not current on `/patients`, because it matches only `/`.
- REQ-5, REQ-7 (AC-5, AC-7): `Layout` puts the sidebar first and `main` second inside one `.shell` grid.

`web/src/__tests__/DoctorsPage.test.tsx` (C5):
- REQ-8 (AC-8): Name links to `/doctors/1`, Code is plain text and Today is still a link (C8).
- REQ-10 (AC-10): Fee and Today cells and headers are numeric; the other columns are not (C10).
- Existing HMS-6 tests still check the Today link target and count; REQ-8 (AC-8) relies on them as well.

`web/src/__tests__/PatientsPage.test.tsx` (C4):
- REQ-11, REQ-18 (AC-11, AC-19): with no next appointment the cell shows a muted "—", not a link. This is the one existing assertion the plan allowed to change.
- REQ-11, REQ-8 (AC-12): with a next appointment the cell is still a link to `/appointments/7`, with no "—".
- REQ-10 (AC-10): the Age cell and header are numeric; Code and Name are not.
- REQ-15 (AC-16): the search box in the `.filters` row holds the full placeholder "Search name, P-000001 or phone".

`web/src/__tests__/DoctorDetailPage.test.tsx` (C6):
- REQ-10 (AC-10): in Next 7 days, Booked and Free cells and headers are numeric; Date is not.
- REQ-10 edge (AC-10): a day that is not available keeps its single "Not available" cell, not numeric.

`web/src/__tests__/SettingsPage.test.tsx` (new, C11):
- REQ-9, REQ-10 (AC-9, AC-10): the Settings table is a plain shared table (no own class), and the Doctors cell and header are numeric while Name is not.
- REQ-10 edge (AC-10): a zero doctor count is still a numeric cell.
- REQ-13 (AC-14): Active and Inactive rows render `badge-active` and `badge-inactive`.

## Known
- REQ-1, REQ-2, REQ-3, REQ-4, REQ-6, REQ-7, REQ-9, REQ-12, REQ-13, REQ-14, REQ-15: checked against the stylesheet rules and tokens.
- REQ-5, REQ-6, REQ-8, REQ-10, REQ-11, REQ-13, REQ-15: checked in rendered markup.
- REQ-18: the one changed assertion (AC-19) is named above; the verifier runs the full suite.

## Assumed
- AS-1: the jsdom tests cannot measure a rendered layout (the 40 px height, the sidebar position at 767 or 768 px, a cut-off placeholder), so they check the CSS rules that produce them. Basis: web tests use `Vitest with jsdom` (C1). Trade-off: a browser regression would be missed; there are no browser tests (context/test-strategy.md#gaps).

## Unknown
- U-1 (non-blocking): AC-17 and AC-18 (REQ-16, REQ-17) concern the diff itself: no change under `api/` or `db/`, the routes and API client unchanged, and package files byte-identical. A unit test cannot check a diff. The changed-file list in the change artifact shows only web files, and the verifier compares the branch diff. Does the tech lead want a separate diff check?
- U-2 (non-blocking): AC-19 asks that the whole web suite passes. Only the verifier run (H3) can show that; this step does not run tests.

- U-3 (non-blocking, code bug found by the review): the new hover rule `tbody tr:hover td` (C15) has higher specificity than `tr.flagged td` (C16). On the doctor page, a flagged appointment row (outside availability) loses its amber tint while the pointer is over it. The row's "Outside availability" badge stays, so no information is lost. Before this change there was no hover rule, so the tint always showed. Suggested fix in `web/src/styles.css`: raise the flagged rule to `tbody tr.flagged td`, or add `tbody tr.flagged:hover td`. Should the implement step make that fix?

## Open questions
None. U-1, U-2 and U-3 are notes for the tech lead and do not block.
