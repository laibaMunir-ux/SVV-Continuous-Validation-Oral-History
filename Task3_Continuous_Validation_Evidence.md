# Task 3: Continuous Validation Evidence

The following evidence is generated and preserved on **every** CI pipeline execution (including failed runs) as downloadable build artifacts.

| Evidence Required | Information to Be Recorded | Example (Sample Run) | Source / Storage |
|-------------------|----------------------------|----------------------|------------------|
| Validation test results | Number of tests passed and failed (plus skipped and total) | Total: 129, Passed: 128, Failed: 1, Skipped: 0 | `report.xml` (JUnit XML) |
| Quality check outcomes | Each quality criterion (C1–C9) marked satisfied or not satisfied | C1 ✔, C2 ✔, C3 ✔, C4 ✔, C5 ✘, C6 ✔, C7 ✔, C8 ✔, C9 ✔ | `validation_summary.txt` |
| Failed validation conditions | Details of unsuccessful checks: test name, expected vs actual value, error message, and log | `test_search_10000_records`: expected ≤ 2.0 s, actual 3.4 s | Pipeline logs and `report.xml` |
| Software version | Git commit identifier (SHA), branch, and author | Commit `a3f9c21`, branch `main` | `${{ github.sha }}` |
| Pipeline execution status | Successful or failed, with run number, date/time, and duration | FAILED, Run #42, 2026-12-02 10:15 UTC, 3 min 12 s | GitHub Actions run page |
| Validation report | Overall validation summary: criteria satisfied (8 of 9), pass rate, coverage, and recommendation | 8/9 criteria satisfied, coverage 86%, **Do not merge: fix performance** | `validation_report.md` (uploaded artifact) |

## Sample Validation Report (generated per run)

```
=====================================
 VALIDATION REPORT
=====================================
Project        : Digital Oral History Archive
Commit ID      : a3f9c21
Branch         : main
Run Date       : 2026-12-02 10:15 UTC

Tests Passed   : 128
Tests Failed   : 1
Code Coverage  : 86%

Criteria Satisfied     : 8 / 9
Criteria Not Satisfied : C5 (Performance)

Failed Conditions:
 - test_search_10000_records
   Expected: <= 2.0 s | Actual: 3.4 s

Pipeline Status : FAILED
Recommendation  : Do not merge. Optimize search and re-run.
=====================================
```

## Evidence Retention
- Artifacts are uploaded with `if: always()` so evidence is kept even when the pipeline fails.
- Evidence is retained for 90 days (the GitHub default) and linked to the commit ID for traceability.
- Pipeline failure blocks merging, so only validated code reaches production.
