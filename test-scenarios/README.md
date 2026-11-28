# TEST SCENARIOS

| Document Control | Details |
|---|---|
| Document ID | QA-TS-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 1.0 |
| Status | Draft — Requirements Review Required |

---

## 1. Purpose

This document identifies the high-level test scenarios planned for the Login, Accounts Overview, and Transfer Funds functionalities.

A test scenario defines **what** is to be verified. Detailed preconditions, test data, execution steps, and expected results will be specified in the corresponding test cases.

## 2. Preconditions

- The ParaBank demonstration application is accessible.
- A fictitious test user is available.
- The tester can access the functionalities included in the project scope.
- Test data is available or can be created within the demonstration environment.

## 3. Login Scenarios

| Scenario ID | Test Scenario | Test Type | Notes |
|---|---|---|---|
| QA-SCN-LOGIN-001 | Verify login using valid credentials. | Positive | Confirm the expected successful authentication behavior. |
| QA-SCN-LOGIN-002 | Verify login using an invalid username. | Negative | Expected handling must be confirmed against application requirements. |
| QA-SCN-LOGIN-003 | Verify login using an invalid password. | Negative | Expected handling must be confirmed against application requirements. |
| QA-SCN-LOGIN-004 | Verify login submission with required fields empty. | Negative | Confirm field validation and error feedback. |

## 4. Accounts Overview Scenarios

| Scenario ID | Test Scenario | Test Type | Notes |
|---|---|---|---|
| QA-SCN-ACC-001 | Verify that the authenticated user can access Accounts Overview. | Positive | Verify access after successful login. |
| QA-SCN-ACC-002 | Verify that the accounts associated with the user are displayed. | Functional | Compare displayed accounts with the available test data. |
| QA-SCN-ACC-003 | Verify that account balance and available amount are displayed. | Functional | Record displayed values and compare them with account activity where applicable. |
| QA-SCN-ACC-004 | Verify navigation from Accounts Overview to an account's activity details. | Functional | Confirm that the selected account details are opened. |

## 5. Transfer Funds Scenarios

| Scenario ID | Test Scenario | Test Type | Notes |
|---|---|---|---|
| QA-SCN-TRF-001 | Verify a transfer using a valid positive amount and different source and destination accounts. | Positive | A successful transfer of $10.50 was observed during exploratory testing. |
| QA-SCN-TRF-002 | Verify submission when the transfer amount is empty. | Negative | Exploratory observation: the application displayed an internal error. Expected validation behavior requires confirmation. |
| QA-SCN-TRF-003 | Verify submission when alphabetic characters are entered as the transfer amount. | Negative | Exploratory observation: the application displayed an internal error. Expected validation behavior requires confirmation. |
| QA-SCN-TRF-004 | Verify submission with a negative transfer amount. | Negative | Exploratory observation: the application accepted -$10.00 and recorded the transaction. The applicable business rule must be confirmed. |
| QA-SCN-TRF-005 | Verify a transfer when the source and destination accounts are the same. | Negative / Business Rule | Exploratory observation: the application accepted a $88.00 transfer to the same account and recorded sent and received entries. The applicable business rule must be confirmed. |
| QA-SCN-TRF-006 | Verify that a successful transfer is reflected in the source and destination account activity. | Functional | A $10.50 transfer was observed with corresponding debit and credit entries. |

## 6. Requirements and Assumptions

The scenarios above are based on the current project scope and exploratory observations.

The following points require confirmation before expected results are finalized:

- Required-field validation behavior on Login and Transfer Funds.
- Accepted numeric format and minimum transfer amount.
- Whether zero or negative transfer amounts are permitted.
- Whether transfers between the same source and destination account are permitted.
- Exact validation messages and error-handling requirements.

No unverified assumption in this document should be treated as an official ParaBank business rule.

## 7. Traceability

Detailed test cases will reference the scenario IDs defined in this document. Execution results and potential defects will be linked to the relevant test case or exploratory observation.

---

**Document ID:** QA-TS-001  
**Version:** 1.0  
**Status:** Draft — Requirements Review Required
