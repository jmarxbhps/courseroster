# NJSLEDS Course Roster Validator

Pre-submission validation for New Jersey NJSLEDS (formerly NJ SMART) Staff & Student
Course Roster files. Runs every check it can from the NJDOE Submission Handbooks
locally in the browser and produces a ranked fix ledger with handbook-sourced
resolution guidance, exportable as CSV or PDF.

## Privacy

**All processing happens client-side in the browser.** Roster files are never
uploaded to any server — the app is a single static HTML file with no backend,
no analytics, and zero network requests (a Content-Security-Policy meta tag
blocks all outbound connections; verify yourself with the F12 Network tab, or
run it offline). It is safe to host publicly; student and staff data never
leaves the user's computer.

Never commit real roster exports to this repository. Only the fake sample files
in `samples/` belong here.

## Usage

**Live app: https://jmarxbhps.github.io/courseroster/**

Open the live app (or download `index.html` and open it locally — it works
offline), set the school year, drop in the
Student Course Roster CSV and/or Staff Course Roster CSV (the same files you
upload to NJSLEDS), and click **Run validation**. Loading both files enables the
student↔staff linkage checks (CourseType S1/S2).

Sample files with seeded errors are in `samples/` for trying it out.

## Rule sources

- NJSLEDS Student Course Roster Submission Handbook v1.2 (May 2026)
- NJSLEDS Staff Course Roster Submission Handbook v1.1 (May 2026)
- NJSLEDS Staff & Student Course Roster FAQ
- NJSLEDS SCED Course Codes list (Feb 2026) — embedded in `index.html`

The tool cannot verify checks that depend on state-side data (exact match to
Student/Staff Management snapshots, SID/SMID issuance, county–district–school
combinations, non-operational schools).

## Maintenance

The SCED code list, county/district/school code lists, and OPE ID list are
embedded as JSON inside `index.html`. When NJDOE publishes updated lists
(annually), the embedded data needs to be regenerated from the new source
workbooks.
