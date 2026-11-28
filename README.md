# ParaBank — Quality Assurance Portfolio

**Project:** Banking QA Portfolio  
**Application Under Test:** ParaBank  
**Testing Approach:** Manual Functional Testing  
**Project Status:** Planned test execution completed; requirement clarifications open  
**Current Reporting Iteration:** Final — Transfer Funds, Login, and Accounts Overview  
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
| Login | Authentication behavior and input validation | Execution complete — 1 Pass, 3 Blocked pending requirement clarification |
| Accounts Overview | Account information, balances, and navigation to account and transaction details | Execution complete — 3 Pass, 1 Blocked pending reference clarification |
| Transfer Funds | Transfer behavior, input validation, and transaction consistency | Execution completed for the current six-case set |

### Out of Scope

- Open New Account
- Bill Pay
- Find Transactions
- Update Contact Info
- Request Loan

## 5. Overall Test Execution Results

All 14 planned test cases across the three in-scope functionalities have formal execution records.

| Functionality | Total | Pass | Blocked | Fail | Not Run |
|---|---:|---:|---:|---:|---:|
| Transfer Funds | 6 | 2 | 4 | 0 | 0 |
| Login | 4 | 1 | 3 | 0 | 0 |
| Accounts Overview | 4 | 3 | 1 | 0 | 0 |
| **Overall** | **14** | **6** | **8** | **0** | **0** |

Blocked cases were executed, but cannot be assessed as Pass or Fail until the expected behavior or reference data is clarified. No confirmed defects are reported.

The project has 29 uploaded evidence images across the three in-scope features. See the [Test Summary Report](reports/test-summary-report.md) and [Evidence Register](evidence/README.md).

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
