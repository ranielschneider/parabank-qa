# ParaBank — Quality Assurance Portfolio

**Project:** Banking QA Portfolio  
**Application Under Test:** ParaBank  
**Testing Approach:** Manual Functional Testing  
**Project Status:** In Progress  
**Document Language:** English

---

## 1. Project Overview

This repository contains the documentation and deliverables for an independent manual Quality Assurance (QA) portfolio project based on the ParaBank demonstration banking application.

The project focuses on evaluating selected application functionalities, designing and executing functional tests, documenting test evidence, and reporting potential defects.

## 2. Objectives

- Assess the behavior of selected application functionalities.
- Design test scenarios and test cases based on available requirements and explicitly documented assumptions.
- Apply appropriate test design techniques.
- Execute manual tests and record objective results.
- Document and track potential defects.
- Summarize testing activities and outcomes.

## 3. Application Under Test

**ParaBank:** https://parabank.parasoft.com/parabank/index.htm

ParaBank is used as a demonstration environment. This project is independent and is not affiliated with or endorsed by Parasoft.

Only fictitious test data is intended to be used.

## 4. Scope

### In Scope

| Functionality | Test focus |
|---|---|
| Login | Authentication behavior and input validation |
| Accounts Overview | Account information and balance display |
| Transfer Funds | Transfer behavior and input validation |

### Out of Scope

- Open Account
- Bill Pay
- Find Transactions
- Update Contact Info
- Request Loan

## 5. Test Approach

The project uses manual functional testing. Techniques are selected according to the test conditions and available requirements:

- Positive and negative testing
- Equivalence Partitioning
- Boundary Value Analysis
- Exploratory Testing

Exploratory observations are distinguished from formal test execution results.

## 6. Tools

| Tool | Purpose |
|---|---|
| ParaBank | Application Under Test |
| Jira | Activity and defect tracking |
| GitHub | Documentation and portfolio versioning |

## 7. Repository Structure

```text
parabank-qa/
├── README.md
├── docs/
│   └── test-plan.md
├── test-scenarios/
│   └── README.md
├── test-cases/
│   └── README.md
├── test-execution/
│   └── README.md
├── defect-reports/
│   └── README.md
├── evidence/
│   └── README.md
└── reports/
    └── README.md
```

## 8. Project Deliverables

- Test Plan
- Test Scenarios
- Test Cases
- Test Execution Results
- Defect Reports
- Test Summary Report
- Supporting Evidence

Deliverables will be added as the corresponding activities are completed. No unexecuted test or unverified result is represented as completed.

## 9. Project Management

Project activities and exploratory observations are tracked in Jira under the **Banking QA Portfolio** project. Formal test documentation and portfolio artifacts are maintained in this repository.

## 10. Disclaimer

This is an independent educational portfolio project using a publicly available demonstration application. Any business rule not supported by an official requirement or specification is identified as an assumption and must not be presented as a confirmed application requirement.
