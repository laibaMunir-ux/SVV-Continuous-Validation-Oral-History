# Task 1: Software Quality Validation Criteria

## Digital Oral History Archive

| ID | Quality Attribute | Validation Criterion | Expected Result |
|----|-------------------|----------------------|-----------------|
| C1 | Functional correctness | Publishing an interview is attempted when `consent_given = false` | The system rejects the publish request and the interview status remains "Unpublished" |
| C2 | Functional correctness | Interview is submitted with a missing mandatory field (interviewee name, interview date, or recording file) | The system rejects the submission with a validation error naming the missing field; 0 incomplete records are saved |
| C3 | Reliability | The full automated regression suite runs on every code change | 100% of existing test cases pass; no previously working feature fails after a change |
| C4 | Reliability | Application is given invalid or corrupted input (e.g., unsupported file format, null values) | The application handles it with a clear error message and does not crash (0 unhandled exceptions) |
| C5 | Performance | A keyword search is run against a dataset of 10,000 interviews | The search returns results in 2 seconds or less |
| C6 | Security | A public (unauthenticated) user searches for a keyword that matches a private interview | Private interviews appear in 0% of public search results; only approved, public interviews are returned |
| C7 | Security | A non-administrator user attempts to change publication permission or publish an interview | The system returns "403 Forbidden" and no change is made |
| C8 | Maintainability | Static analysis (linting and cyclomatic complexity) is run on the source code | 0 lint errors, each function has complexity of 10 or less, and unit test coverage is at least 80% |
| C9 | Usability | The submission form is submitted with invalid data | A clear, field-specific error message is displayed for each invalid field |

## Notes
- Every criterion is measurable (a count, a percentage, a time limit, or a status code).
- Each criterion maps directly to a problem identified in the scenario.

| Scenario Problem | Criteria |
|------------------|----------|
| Published without permission | C1, C7 |
| Private interviews in public search | C6 |
| Incomplete information accepted | C2, C9 |
| Slow searching | C5 |
| Code changes cause failures | C3, C4, C8 |
