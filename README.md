# ParaBank — Quality Assurance Portfolio

**Project:** Banking QA Portfolio  
**Application Under Test:** ParaBank  
**Testing Approach:** Manual Functional Testing  
**Project Status:** In Progress  
**Current Reporting Iteration:** Login — Execution In Progress; Transfer Funds — Execution Completed  
**Document Language:** English

---

## 1. Project Overview

This repository contains the documentation and deliverables for an independent manual Quality Assurance portfolio project based on the ParaBank demonstration banking application.

The project demonstrates test planning, scenario and test case design, manual execution, evidence management, requirement clarification, potential defect analysis, and test reporting.

## 2. Objectives

- Assess the behavior of selected application functionalities.
- Design test scenarios and test cases based on available requirements and explicitly documented assumptions.
- Apply appropriate test design techniques.
- Execute manual tests and record objective results.
- Maintain traceability between Jira activities, test cases, execution records, and evidence.
- Document potential defects without presenting unverified assumptions as confirmed requirements.
- Produce clear test execution and summary reports.

## 3. Application Under Test

**ParaBank:** https://parabank.parasoft.com/parabank/index.htm

ParaBank is used as a public demonstration environment. This project is independent and is not affiliated with or endorsed by Parasoft.

Only fictitious demonstration data is intended to be used. No production banking systems or real customer financial data are within scope.

## 4. Scope

### In Scope

| Functionality | Test focus | Current status |
|---|---|---|
| Login | Authentication behavior and input validation | Execution of all 4 test cases completed — 1 Pass, 3 Blocked pending requirement clarification |
| Accounts Overview | Account information, balances, and navigation to account and transaction details | In progress — 3 Pass, 1 Blocked pending requirement clarification |
| Transfer Funds | Transfer behavior, input validation, and transaction consistency | Execution completed for the current six-case set |

### Out of Scope

- Open New Account
- Bill Pay
- Find Transactions
- Update Contact Info
- Request Loan

## 5. Current Test Results — Transfer Funds

The Transfer Funds feature has six formal execution records. Accounts Overview has three passing execution records: QA-TC-ACC-001 ([QA-TR-011](test-execution/QA-TR-011.md)), QA-TC-ACC-003 ([QA-TR-012](test-execution/QA-TR-012.md)), and QA-TC-ACC-004 ([QA-TR-013](test-execution/QA-TR-013.md)). The evidence captured during exploratory inspection is reserved for the agreed batch upload. QA-TC-ACC-002 was executed and is Blocked ([QA-TR-014](test-execution/QA-TR-014.md)) because an authoritative expected account inventory is not available. The related Accounts Overview evidence files have been uploaded and linked in QA-TR-012, QA-TR-013, and QA-TR-014. For Login, QA-TC-LOGIN-001 passed ([QA-TR-007](test-execution/QA-TR-007.md)) and QA-TC-LOGIN-002 is Blocked pending requirement clarification ([QA-TR-008](test-execution/QA-TR-008.md)). QA-TC-LOGIN-003 is Blocked ([QA-TR-009](test-execution/QA-TR-009.md)) and QA-TC-LOGIN-004 is Blocked after all three empty-field variations ([QA-TR-010](test-execution/QA-TR-010.md)).

| Result | Count |
|---|---:|
| Pass | 2 |
| Blocked | 4 |
| Fail | 0 |
| Not Run | 0 |
| **Total** | **6** |

The four blocked cases have recorded application behavior, but require authoritative business-rule clarification before Pass or Fail can be assigned. No confirmed defects are reported at this stage.

See the [Test Summary Report](reports/test-summary-report.md) for scope, detailed outcomes, limitations, and follow-up actions.

## 6. Test Approach

The project uses manual functional testing. Techniques are selected according to test conditions and available requirements:

- Positive and negative testing
- Equivalence Partitioning
- Boundary Value Analysis
- Exploratory Testing

Exploratory observations are distinguished from formal test execution results. Expected results are based on documented requirements or explicitly identified assumptions. Unverified assumptions are not treated as confirmed business rules.

## 7. Tools

| Tool | Purpose |
|---|---|
| ParaBank | Application Under Test |
| Jira | Activity tracking, requirement clarification, and potential defect tracking |
| GitHub | Test documentation, execution records, evidence, and portfolio versioning |

**Jira project:** [BANKQA — Banking QA Portfolio](https://ranielschneider.atlassian.net/browse/BANKQA-1)

## 8. Repository Structure

```text
parabank-qa/
├── README.md
├── docs/
│   └── test-plan.md
├── test-scenarios/
│   └── README.md
├── test-cases/
│   ├── README.md
│   ├── login-test-cases.md
│   ├── accounts-overview-test-cases.md
│   └── transfer-funds-test-cases.md
├── test-execution/
│   ├── README.md
│   ├── QA-TR-001.md
│   ├── QA-TR-002.md
│   ├── QA-TR-003.md
│   ├── QA-TR-004.md
│   ├── QA-TR-005.md
│   ├── QA-TR-006.md
│   ├── QA-TR-007.md
│   ├── QA-TR-008.md
│   ├── QA-TR-009.md
│   ├── QA-TR-010.md
│   ├── QA-TR-011.md
│   ├── QA-TR-012.md
│   ├── QA-TR-013.md
│   └── QA-TR-014.md
├── defect-reports/
│   ├── README.md
│   └── potential-defects-register.md
├── evidence/
│   ├── README.md
│   ├── accounts-overview/
│   ├── login/
│   └── transfer-funds/
└── reports/
    ├── README.md
    └── test-summary-report.md
```

## 9. Key Deliverables

| Deliverable | Location |
|---|---|
| Test Plan | [docs/test-plan.md](docs/test-plan.md) |
| Test Scenarios | [test-scenarios/README.md](test-scenarios/README.md) |
| Login Test Cases | [test-cases/login-test-cases.md](test-cases/login-test-cases.md) |
| Accounts Overview Test Cases | [test-cases/accounts-overview-test-cases.md](test-cases/accounts-overview-test-cases.md) |
| Transfer Funds Test Cases | [test-cases/transfer-funds-test-cases.md](test-cases/transfer-funds-test-cases.md) |
| Test Execution Records | [test-execution/](test-execution/) |
| Potential Defect Register | [defect-reports/potential-defects-register.md](defect-reports/potential-defects-register.md) |
| Evidence Register | [evidence/README.md](evidence/README.md) |
| Test Summary Report | [reports/test-summary-report.md](reports/test-summary-report.md) |

## 10. Project Management and Traceability

Jira is used to track project activities, exploratory observations, requirement clarifications, and potential defects. GitHub stores the formal test documentation, execution records, evidence register, and summary reports.

The primary Jira activity is [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1). Test execution records link back to this issue, and Jira comments link to the corresponding GitHub documentation.

## 11. Disclaimer

This is an independent educational portfolio project using a publicly available demonstration application. Any business rule not supported by an official requirement or specification is identified as requiring clarification and must not be presented as a confirmed application requirement.
