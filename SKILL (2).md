---
name: beauty-review-data-validation
description: Independently validate data integrity, dashboard calculations, filters, and edge cases in the Beauty Review Dashboard. Use when reviewing Phase 3 feedback, investigating incorrect metrics, changing analytical logic, or verifying the final Streamlit deployment.
---

# Beauty Review Data Validation

## P — Purpose

Ensure that the Beauty Review Dashboard presents accurate, consistent, and reproducible analytical results so that users can make informed product comparisons based on review evidence.

## O — Outputs

Produce a reproducible validation report (`reports/data_validation_report.md`) containing:

- The feedback item or validation objective, affected user decision, and scope.
- Dataset version, repository commit, and deployment URL, where available.
- Exact dashboard selections, metric definition, expected result, observed result, difference, and supporting evidence for each test.
- Pass, Fail, Blocked, or Not Applicable status for every check, with reasons for blocked or inapplicable checks.
- Root cause, severity, affected files or functions, and proposed corrections for confirmed issues.
- At least two evidence-based recommendations when supported by findings; record the team's actual decision to accept, modify, or reject each recommendation and its rationale. Never invent a second finding or a human decision to satisfy the assignment.
- Regression tests under `tests/` for confirmed calculation defects and relevant edge cases.
- Before-and-after results, test commands and outcomes, and live deployment verification for approved improvements.
- Remaining limitations and a concise summary suitable for the Phase 5 response letter.

## R — Rules

### Data integrity

1. Inspect the actual schema and document the unit of observation, data types, product and review identifiers, and metric definitions before testing. Do not assume column names or features exist.
2. Compare original and processed data where available. Check row counts, missing values, duplicate review identifiers, invalid ratings, inconsistent product identifiers, and unexpected category values. Distinguish legitimate repeated reviews from erroneous duplicates.
3. Trace exclusions, joins, deduplication, and transformations. Check whether joins multiply or drop reviews unexpectedly. Document the effect on relevant metrics; do not silently alter source data.

### Calculation and filter correctness

4. Independently reproduce applicable displayed metrics from original data using separate validation logic, not the dashboard's aggregation functions. Use documented eligibility rules and disclose when only processed data is available.
5. Validate review counts, average ratings, rating distributions, sentiment counts or percentages, and product-level comparisons if those metrics exist. For sentiment outputs, validate label coverage, aggregation, and denominators; do not claim that this establishes model classification accuracy.
6. Verify that filters are applied consistently to all metrics that are intended to share the same scope. Distinguish intentionally global metrics from filtered metrics and check that the interface labels the difference clearly.
7. Explicitly document denominators, missing-value handling, aggregation level, and rounding. For example, average rating uses eligible nonmissing ratings; sentiment share uses the documented eligible sentiment population. Do not silently substitute total reviews for valid labeled reviews.
8. Require exact agreement for integer counts. Compare numerical results at full precision using an explicitly documented tolerance appropriate to the metric, then verify displayed rounding separately. Investigate every unexplained discrepancy.
9. Do not require percentages to sum to 100% unless categories are mutually exclusive and exhaustive for the stated denominator. Allow only documented rounding differences.

### Robustness and evidence

10. Test typical selections, single-product selections, combined filters, zero matching reviews, one matching review, missing values, and repeated filter changes where supported. Use a clearly labeled synthetic fixture for cases absent from real data; never report fixture results as live data.
11. Empty or invalid selections must not crash the app, produce misleading zero averages, or leave stale results. Undefined metrics should be presented as unavailable or accompanied by a clear explanation.
12. Preserve original data and unrelated functionality. Recommend the smallest evidence-backed fix; obtain team approval before modifying application code or deploying changes.
13. Never fabricate observations, source data, test results, screenshots, feedback, or team decisions. If the live app or source data is inaccessible, mark affected checks Blocked and distinguish local verification from live verification.
14. A finding is resolved only after the original failing case is retested, applicable regression tests pass, and the final live app is verified. Otherwise report the exact remaining limitation.

## T — Tools

Use only tools available and authorized in the execution environment:

- **Browser:** Inspect the live Streamlit dashboard, apply filters, record displayed results, and capture verification evidence.
- **Python and pandas:** Profile datasets and independently reproduce metrics.
- **Terminal:** Inspect repository structure, run validation scripts, and execute tests.
- **pytest:** Create and run reproducible calculation and regression tests.
- **Streamlit testing tools:** Test local widget interactions and application states when compatible with the project.
- **Git/GitHub:** Inspect changes, identify tested commits, and preserve validation evidence. Commit or deploy only when authorized.

## S — Sources

Use the following sources in order of relevance to the validation task:

- Phase 3 instructor and peer feedback and the team's Phase 5 action list, when provided.
- Original beauty review dataset and available data dictionary or data overview.
- Actual GitHub repository, including the Streamlit application, preprocessing code, analytical functions, sentiment outputs, and existing tests.
- Project documentation defining metric scope, inclusion criteria, and transformations.
- Live dashboard: https://beauty-review-dashboard-wreypodnm3p4ysb3kfsxql.streamlit.app/
- DSO 576 Phase 5 Project Instruction (due December 4, 2026), for deliverable and verification requirements.

Discover actual file paths from the repository. If sources conflict, document the conflict and seek clarification rather than treating the existing dashboard output as ground truth.

## Execution workflow

### 1. Scope and baseline

Read feedback, identify one actionable data-validation task, and state the affected user decision. Inspect the repository and available data. Record the current commit, dataset identity, metric definitions, and baseline dashboard behavior before changing anything.

### 2. Independently calculate expected results

Build a separate validation script or test fixture. Apply the same documented selection and eligibility rules without importing dashboard aggregation logic. Record intermediate row counts, denominators, and expected values.

### 3. Execute validation cases

Run applicable cases below. Add targeted tests for the feedback item and any confirmed defects. Record exact selections and evidence; do not mark unexecuted checks as passed.

| ID | Check | Expected behavior |
|---|---|---|
| DV-01 | Source-to-processed reconciliation | Row changes are explained by documented transformations. |
| DV-02 | Duplicate, missing, and invalid records | Data issues are identified and handled consistently with documented rules. |
| DV-03 | Default dashboard metrics | Displayed metrics match independent calculations. |
| DV-04 | Single-product metrics | Results use the correct product and eligible review population. |
| DV-05 | Combined filters | Results match the intended intersection of active filters. |
| DV-06 | Percentage denominators | Shares use the correct eligible population and rounding. |
| DV-07 | Zero or one matching review | No crash, stale result, or misleading undefined metric. |
| DV-08 | Product comparison | Each product uses its own correct review population and consistent metric definitions. |
| DV-09 | Filter changes and reset | Relevant metrics update correctly and reset restores the intended baseline. |
| DV-10 | Post-fix regression and deployment | Approved changes pass applicable tests and are verified on the final live app. |

### 4. Diagnose and recommend

For each confirmed discrepancy, trace the cause to the relevant transformation, filter, aggregation, or display logic. Classify severity as High (wrong decision-critical result or crash), Medium (localized discrepancy or misleading scope), or Low (minor presentation or documentation issue). Explain the expected benefit and tradeoffs of each proposed fix.

### 5. Human review and implementation

Present recommendations to the team. Record actual accepted, modified, or rejected decisions with reasons. Implement only approved changes within scope. Keep an independently calculated expected result in the regression test so that the original error can be detected again.

### 6. Verify and report

Repeat the original cases and run the applicable test suite (for example, `python -m pytest -q` if pytest is configured). Record actual outcomes and commands. After deployment, repeat the relevant selections on the live application and document whether displayed results match the independently verified values.

## Validation report template

Use the following structure for `reports/data_validation_report.md` (create it when executing the skill, not as fabricated evidence):

### Scope and sources

- Feedback item / objective:
- User decision affected:
- Repository commit and dataset version:
- Metric definitions and eligibility rules:
- Environment and unavailable sources:

### Validation results

| Test ID | Selections / inputs | Expected | Observed | Difference | Status | Evidence |
|---|---|---|---|---|---|---|

### Findings and human review

| Finding | Root cause / severity | Agent recommendation | Team decision | Rationale | Changed files |
|---|---|---|---|---|---|

### Before-and-after verification

| Test ID | Before | After | Regression test / command | Live verification | Status |
|---|---|---|---|---|---|

### Summary and limitations

State what was actually improved, which evidence demonstrates the improvement, and what remains unverified. Provide the skill's actual repository path, the accepted and modified/rejected recommendations, and the location of supporting tests for the Phase 5 response letter.

## Completion criteria

The audit is complete when all applicable checks have documented outcomes, confirmed defects have actionable recommendations, and approved improvements have reproducible verification evidence. Report blocked checks and unresolved defects explicitly. Do not claim that the assignment's refinement requirement is fulfilled until a real feedback-linked task, actual human review, and a verified meaningful improvement are documented.
