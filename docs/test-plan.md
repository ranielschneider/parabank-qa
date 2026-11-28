# TEST PLAN

| Document Control | Details |
|---|---|
| Document ID | QA-TP-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 1.0 |
| Status | Completed — Planned Scope Executed |
| Document Type | Test Plan |
| Testing Type | Manual Functional Testing |

---

## 1. Purpose

This Test Plan defines the objectives, scope, approach, resources, entry criteria, exit criteria, and deliverables for the manual functional testing activities performed on selected ParaBank functionalities.

## 2. Test Objectives

Evaluate the main authentication, account overview, and fund transfer functionalities of the ParaBank application in order to identify inconsistent behavior, assess input validation, and document potential defects.

## 3. Application Under Test

**Application:** ParaBank  
**URL:** https://parabank.parasoft.com/parabank/index.htm  
**Environment:** Public demonstration environment

The project is independent and uses fictitious test data. The application environment and its data may change without notice.

## 4. Scope

### 4.1 In Scope

| ID | Functionality | Test Focus |
|---|---|---|
| TS-FN-01 | Login | Authentication behavior and input validation |
| TS-FN-02 | Accounts Overview | Account information and balance visualization |
| TS-FN-03 | Transfer Funds | Transfer operations and input validation |

### 4.2 Out of Scope

The following functionalities are excluded from this project iteration:

- Open Account
- Bill Pay
- Find Transactions
- Update Contact Info
- Request Loan

## 5. Test Approach

Testing will be performed manually. The following approaches and test design techniques will be considered where applicable:

- **Positive Testing:** verify behavior with valid inputs and expected user flows.
- **Negative Testing:** verify system behavior with invalid, missing, or unexpected inputs.
- **Equivalence Partitioning:** divide input data into classes expected to be processed similarly.
- **Boundary Value Analysis:** examine values at and around identified input boundaries.
- **Exploratory Testing:** investigate application behavior to identify risks and areas requiring further testing.

Exploratory observations will be recorded separately from formal test case execution. Expected results must be based on documented requirements or clearly identified assumptions. Assumptions are not treated as confirmed business rules.

## 6. Test Environment and Data

- A supported web browser.
- Access to the public ParaBank demonstration environment.
- A registered fictitious test user.
- Fictitious account and transaction data provided by the demonstration application.

No real banking credentials, personal financial information, or production banking systems are within the scope of this project.

## 7. Tools

| Tool | Purpose |
|---|---|
| ParaBank | Application Under Test |
| Jira | Activity and potential defect tracking |
| GitHub | Version control and publication of project documentation |

## 8. Entry Criteria

Testing may begin when:

- The ParaBank demonstration application is accessible.
- A fictitious test user is available.
- The functionality under test is accessible.
- The relevant test conditions and required data have been identified.

## 9. Exit Criteria

The planned testing activity may be considered complete when:

- The selected test cases have been executed or their blocked status documented.
- Actual results and execution statuses have been recorded.
- Supporting evidence has been attached where applicable.
- Identified potential defects have been documented and tracked in Jira.
- A test summary report has been prepared.

Completion of the project does not imply that the application is defect-free.

## 10. Deliverables

| Deliverable | Repository Location |
|---|---|
| Test Plan | `docs/test-plan.md` |
| Test Scenarios | `test-scenarios/` |
| Test Cases | `test-cases/` |
| Test Execution Results | `test-execution/` |
| Defect Reports | `defect-reports/` |
| Evidence | `evidence/` |
| Test Summary Report | `reports/` |

## 11. Risks and Constraints

- The demonstration environment may be unavailable or change during testing.
- Application behavior may not be accompanied by complete formal business requirements.
- Account balances and transaction histories may be affected by test operations.
- Observed behavior must not be classified as a confirmed defect without a supported expected result.
- Test data is controlled by the demonstration application and may not be persistent.

## 12. Assumptions and Clarifications

Where official requirements are unavailable, the expected behavior will be marked as an assumption or as requiring clarification. Such assumptions will be documented and will not be represented as requirements provided by the application owner.

## 13. Approval and Maintenance

This document is maintained as part of an independent QA portfolio project. It will be updated when the project scope, approach, or testing conditions change.

---

**Document ID:** QA-TP-001  
**Version:** 1.0  
**Status:** Completed — Planned Scope Executed
