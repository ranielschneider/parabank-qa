# Test Summary Report — Banking QA Portfolio

| Document Control | Details |
|---|---|
| Document ID | QA-TSR-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 2.0 |
| Status | Final — Planned Scope Execution Completed; Requirement Clarifications Open |
| Reporting Date | 2026-11-28 |
| Related Jira Issue | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |

---

## 1. Executive Summary

This report consolidates the manual functional testing performed for the three in-scope ParaBank functionalities: **Transfer Funds, Login, and Accounts Overview**.

A total of **14 formal test cases** were executed and documented in 14 execution records.

| Overall Result | Count |
|---|---:|
| Pass | 6 |
| Blocked | 8 |
| Fail | 0 |
| Not Run | 0 |
| **Total** | **14** |

Six test cases passed. Eight were executed but remain Blocked because an authoritative expected result, business rule, or reference inventory was not available to determine Pass or Fail. No test case was left unexecuted within the defined 14-case scope.

The project documented four potential defect observations related to Transfer Funds. **No confirmed defects are reported.** The potential findings and outstanding requirement questions remain open for clarification.

The planned test execution scope is complete. This does not mean that all expected behaviors have been approved, that all tests passed, or that the application is defect-free.

## 2. Scope and Test Basis

### 2.1 Application and Environment

| Attribute | Details |
|---|---|
| Application | ParaBank |
| Application URL | https://parabank.parasoft.com/parabank/index.htm |
| Environment | Public demonstration environment |
| Test user and data | Fictitious demonstration user, accounts, and transactions |
| Execution date | 2026-11-28 |
| Testing type | Manual functional testing |
| Tracking | Jira — [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Test documentation and evidence | [GitHub repository](https://github.com/ranielschneider/parabank-qa) |

Only fictitious demonstration data was used. No production banking system or real customer financial information was within scope. The demonstration environment and its data may change without notice.

### 2.2 In-Scope Functionalities

| Functionality | Test focus | Test cases |
|---|---|---:|
| Login | Authentication behavior and input validation | 4 |
| Accounts Overview | Account information, balances, and navigation to account and transaction details | 4 |
| Transfer Funds | Transfer operations, input validation, and transaction consistency | 6 |
| **Total** |  | **14** |

The following ParaBank features were out of scope for this project iteration: Open New Account, Bill Pay, Find Transactions, Update Contact Info, and Request Loan.

### 2.3 Test Design Approach

Testing was manual. The defined cases covered positive and negative conditions, account and transaction data display, navigation, and transaction consistency. Exploratory inspection was used to identify interface behavior and points requiring clarification.

The Test Plan identifies Equivalence Partitioning and Boundary Value Analysis as techniques to consider where applicable. The execution records do not claim that a complete formal equivalence-partition or boundary-value analysis was performed for every input field.

## 3. Overall Execution Results

### 3.1 Results by Functionality

| Functionality | Total | Pass | Blocked | Fail | Not Run |
|---|---:|---:|---:|---:|---:|
| Transfer Funds | 6 | 2 | 4 | 0 | 0 |
| Login | 4 | 1 | 3 | 0 | 0 |
| Accounts Overview | 4 | 3 | 1 | 0 | 0 |
| **Overall** | **14** | **6** | **8** | **0** | **0** |

A **Blocked** status means that the scenario was executed and the actual behavior was recorded, but a formal Pass or Fail decision could not be made because the expected result or authoritative comparison basis remained unresolved.

### 3.2 Complete Test Case Results

| Test Case | Condition | Result | Execution Record |
|---|---|---|---|
| QA-TC-TRF-001 | Valid $10.50 transfer from account 13344 to 12345 | **Pass** | [QA-TR-001](../test-execution/QA-TR-001.md) |
| QA-TC-TRF-002 | Transfer submitted with empty amount | **Blocked** | [QA-TR-002](../test-execution/QA-TR-002.md) |
| QA-TC-TRF-003 | Transfer submitted with alphabetic amount (`abc`) | **Blocked** | [QA-TR-003](../test-execution/QA-TR-003.md) |
| QA-TC-TRF-004 | Negative transfer amount (-$10.00) | **Blocked** | [QA-TR-004](../test-execution/QA-TR-004.md) |
| QA-TC-TRF-005 | Same source and destination account | **Blocked** | [QA-TR-005](../test-execution/QA-TR-005.md) |
| QA-TC-TRF-006 | Transaction and balance consistency after a $5.00 transfer | **Pass** | [QA-TR-006](../test-execution/QA-TR-006.md) |
| QA-TC-LOGIN-001 | Login with valid credentials | **Pass** | [QA-TR-007](../test-execution/QA-TR-007.md) |
| QA-TC-LOGIN-002 | Login with invalid username | **Blocked** | [QA-TR-008](../test-execution/QA-TR-008.md) |
| QA-TC-LOGIN-003 | Login with invalid password | **Blocked** | [QA-TR-009](../test-execution/QA-TR-009.md) |
| QA-TC-LOGIN-004 | Login form with both fields empty and each field empty individually | **Blocked** | [QA-TR-010](../test-execution/QA-TR-010.md) |
| QA-TC-ACC-001 | Access Accounts Overview after authentication | **Pass** | [QA-TR-011](../test-execution/QA-TR-011.md) |
| QA-TC-ACC-002 | Verify accounts associated with the authenticated user are displayed | **Blocked** | [QA-TR-014](../test-execution/QA-TR-014.md) |
| QA-TC-ACC-003 | Compare Balance and Available Amount between account views | **Pass** | [QA-TR-012](../test-execution/QA-TR-012.md) |
| QA-TC-ACC-004 | Navigate from Accounts Overview to Account Details and Transaction Details | **Pass** | [QA-TR-013](../test-execution/QA-TR-013.md) |

## 4. Key Results by Functionality

### 4.1 Transfer Funds

**Result: 2 Pass, 4 Blocked.**

The valid transfer of $10.50 from account 13344 to account 12345 was confirmed. The source activity showed a matching debit and the destination activity showed a matching credit.

The transaction-consistency test also passed for a $5.00 transfer. The source balance changed from $1,241.10 to $1,236.10, and the destination balance changed from -$3,020.00 to -$3,015.00. The confirmation, account activity, and displayed balances were consistent with the submitted amount.

Four cases remain Blocked:

| Test Case | Observed behavior | Outstanding clarification |
|---|---|---|
| QA-TC-TRF-002 | Submitting an empty amount displayed an internal error. | Whether the amount is mandatory and what validation response is required. |
| QA-TC-TRF-003 | Submitting `abc` displayed an internal error. | Accepted amount formats and expected handling of non-numeric input. |
| QA-TC-TRF-004 | A negative amount of -$10.00 was accepted and recorded in account histories. | Whether negative transfer amounts are permitted and how they should be handled. |
| QA-TC-TRF-005 | A $10.00 transfer to the same account was accepted and produced sent and received entries. | Whether same-account transfers are permitted and how they should be represented. |

These observations are maintained in the [Potential Defect and Requirement Clarification Register](../defect-reports/potential-defects-register.md). They are not confirmed defects.

### 4.2 Login

**Result: 1 Pass, 3 Blocked.**

The valid-credentials case passed. ParaBank accepted the fictitious demo user's credentials and displayed the authenticated Account Services area, including Accounts Overview.

The three negative cases were executed, and the application responses were recorded:

| Test Case | Observed behavior | Outstanding clarification |
|---|---|---|
| QA-TC-LOGIN-002 | Invalid username attempt displayed “The username and password could not be verified.” | Approved authentication response and expected error handling for an invalid username. |
| QA-TC-LOGIN-003 | Invalid password attempt displayed “The username and password could not be verified.” | Approved authentication response and expected error handling for an invalid password. |
| QA-TC-LOGIN-004 | All three empty-field variations displayed “Please enter a username and password.” | Required-field rules and whether the same combined message is the approved response for all variations. |

The negative cases remain Blocked because the project materials do not include an authoritative authentication specification defining the expected messages and handling. No confirmed defect is asserted.

### 4.3 Accounts Overview

**Result: 3 Pass, 1 Blocked.**

The following cases passed:

- **QA-TC-ACC-001:** The authenticated landing page displayed Accounts Overview and the account table immediately after successful login. The existing Login evidence was reused rather than duplicated.
- **QA-TC-ACC-003:** For account 12345, Balance was -$2,295.55 and Available Amount was $0.00 in both Accounts Overview and Account Details. The values matched across the two views at the time of inspection.
- **QA-TC-ACC-004:** Selecting account 12345 opened Account Details. Selecting Check #1111 opened Transaction Details for transaction ID 12145, displaying its date, description, type, and amount.

**QA-TC-ACC-002** remains Blocked. The tester inspected the table to its last visible row and recorded 18 account identifiers, ending with account 54321. The table displayed a total of $1,248.67 and a footnote stating that Balance includes deposits that may be subject to holds. However, an authoritative expected account inventory was not available to confirm whether every account associated with the user was displayed.

The observed account list and total are specific to the inspected demonstration session. No missing account or defect is asserted.

## 5. Evidence Summary

A total of **29 evidence image files** are uploaded and registered in the repository.

| Feature | Evidence files | Repository directory |
|---|---:|---|
| Transfer Funds | 19 | [evidence/transfer-funds](../evidence/transfer-funds/) |
| Login | 6 | [evidence/login](../evidence/login/) |
| Accounts Overview | 4 | [evidence/accounts-overview](../evidence/accounts-overview/) |
| **Total** | **29** | [Evidence Register](../evidence/README.md) |

Evidence is referenced by the related test cases and execution records. Where a single screenshot supports more than one test case, it is stored once and cross-referenced rather than duplicated.

A separate screenshot of the transfer confirmation for QA-TC-TRF-001 was not retained. The tester confirmed the message, and the corresponding source and destination account-history screenshots were retained.

## 6. Potential Defects and Requirement Clarifications

The project maintains four potential findings related to Transfer Funds:

1. Empty amount submission displays an internal error.
2. Alphabetic amount submission displays an internal error.
3. Negative transfer amounts are accepted and recorded.
4. Transfers to the same source and destination account are accepted.

No severity or priority has been assigned because the applicable business rules have not been confirmed. No formal defect is considered confirmed or closed by this report.

In addition to those four potential findings, the following clarification items affect the blocked Login and Accounts Overview cases:

- Expected responses and validation rules for invalid Login credentials and empty Login fields.
- An authoritative list of accounts expected for the fictitious demo user.

These are documented as requirement or reference gaps. They are not additional confirmed defects.

See the [Potential Defect and Requirement Clarification Register](../defect-reports/potential-defects-register.md) and Jira issue [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1).

## 7. Limitations and Risks

- The application is a public demonstration environment. Its data and behavior may change independently of this project.
- Account balances, available amounts, account lists, and transaction histories may change after test operations or between sessions. Values in this report are observations from the documented executions, not permanent expected values.
- Authoritative requirements were not available for all validation, authentication, and account-list completeness decisions.
- The eight Blocked cases cannot be converted to Pass or Fail until the expected result or reference data is clarified.
- Testing was manual and limited to the defined scope, test data, and documented execution records.
- The destination account in QA-TC-TRF-006 had an initial balance of -$3,020.00 and an available balance of $0.00. ParaBank accepted the $5.00 incoming transfer. This is recorded as an observation only; no conclusion about overdraft or transfer-eligibility rules is made.
- The earlier exploratory Jira note for a successful transfer referenced account 15897. The formal QA-TR-001 execution used account 12345 in a separate session; these records remain distinct.

## 8. Conclusion and Recommended Follow-up

The planned manual execution scope is complete: all 14 defined test cases across Transfer Funds, Login, and Accounts Overview have execution records. Six cases passed and eight remain Blocked pending requirement or reference clarification. No Fail results and no confirmed defects were recorded.

The results demonstrate successful execution of the documented positive transfer, valid login, Accounts Overview access, balance consistency comparison, and account-to-transaction navigation scenarios for the specific demonstration data used.

Recommended follow-up:

1. Obtain or agree authoritative expected behavior for the four blocked Transfer Funds scenarios.
2. Confirm authentication validation requirements and expected responses for invalid credentials and empty fields.
3. Obtain an authoritative account inventory for the demo user so the completeness of Accounts Overview can be assessed.
4. Reassess the eight Blocked cases and the four potential Transfer Funds findings when clarifications are available. Create formal Jira Bug issues only where an approved expected result is shown to be violated.
5. Update the execution records, test cases, requirement clarification register, and this report if any status changes.

This report closes the execution of the currently planned scope. Requirement clarification remains open, and the results do not establish that the overall ParaBank application is defect-free.

---

**Document ID:** QA-TSR-001  
**Version:** 2.0  
**Status:** Final — Planned Scope Execution Completed; Requirement Clarifications Open
