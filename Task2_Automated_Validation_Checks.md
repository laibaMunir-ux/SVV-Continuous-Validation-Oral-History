# Task 2: Automated Validation Checks

These checks run automatically in the CI pipeline on every push or pull request. The actual results below are from a sample pipeline run.

| ID | Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|----|-------------------|----------------------------|-----------------|---------------|-----------|
| T1 | Functional correctness | Unit test `test_publish_without_consent_rejected`: attempts to publish an interview with `consent_given=False` | Publish rejected; status remains "Unpublished" | Publish rejected; status remained "Unpublished" | **Pass** |
| T2 | Functional correctness | Unit test `test_incomplete_interview_rejected`: submits an interview without name, date, or recording (parameterized for each field) | Validation error returned for each missing field; nothing saved | Validation error returned for all 3 cases; 0 records saved | **Pass** |
| T3 | Reliability | Full regression suite run with `pytest` on every commit | 100% of tests pass | 128 of 128 tests passed | **Pass** |
| T4 | Reliability | Integration test `test_invalid_file_format_handled`: uploads a `.exe` file and null metadata | Clear error message; no crash; 0 unhandled exceptions | Error message returned; 0 unhandled exceptions | **Pass** |
| T5 | Performance | Performance test `test_search_10000_records`: seeds 10,000 interviews and times a keyword search | Response time of 2.0 s or less | Response time was 3.4 s | **Fail** |
| T6 | Security | Integration test `test_private_hidden_from_public_search`: unauthenticated search for a keyword matching a private interview | 0 private interviews in results | 0 private interviews in results | **Pass** |
| T7 | Security | API test `test_non_admin_cannot_publish`: a regular user calls the publish endpoint | HTTP 403 returned; no data changed | HTTP 403 returned; no data changed | **Pass** |
| T8 | Maintainability | `flake8`, `radon cc`, and `pytest --cov` run in the pipeline | 0 lint errors, complexity of 10 or less, coverage of 80% or more | 0 lint errors, max complexity 7, coverage 86% | **Pass** |
| T9 | Usability | UI/API test `test_form_error_messages`: submits the form with invalid data | Field-specific error message shown for each invalid field | Field-specific messages shown for all invalid fields | **Pass** |

## Summary of This Run

| Metric | Value |
|--------|-------|
| Total checks | 9 |
| Passed | 8 |
| Failed | 1 (T5 – Performance) |
| Pipeline status | **FAILED** (merge blocked) |

## Failure Analysis (T5)
The search took 3.4 s against a 2.0 s limit. The pipeline fails and blocks the merge. The likely cause is a missing database index on the searchable fields (title, keywords, interviewee name). Developers should add the index and re-run the pipeline, expecting T5 to pass.

## Sample Test Code

```python
def test_publish_without_consent_rejected(client, interview):
    interview.consent_given = False
    response = client.post(f"/interviews/{interview.id}/publish")
    assert response.status_code == 400
    assert interview.status == "Unpublished"

def test_private_hidden_from_public_search(client, private_interview):
    response = client.get("/search?q=" + private_interview.keyword)
    assert private_interview.id not in [r["id"] for r in response.json()]

@pytest.mark.performance
def test_search_10000_records(client, seed_10000):
    import time
    start = time.time()
    client.get("/search?q=history")
    assert time.time() - start <= 2.0
```
