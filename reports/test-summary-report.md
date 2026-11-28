# Test Summary Report — Transfer Funds

| Document Control | Details |
|---|---|
| Document ID | QA-TSR-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 1.0 |
| Status | Interim — Transfer Funds Execution Completed |
| Reporting Date | 2026-11-28 |
| Related Jira Issue | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |

---

## 1. Executive Summary

This report consolidates the documented manual test execution results for the **Transfer Funds** functionality in the ParaBank public demonstration environment.

Six formal test cases were executed and recorded. Two cases passed. Four cases remain blocked because the expected behavior for the respective input or business-rule conditions has not been confirmed by an authoritative requirement.

The execution identified four potential defect observations for further requirement clarification. **No confirmed defects are reported in this summary.**

This is an interim feature-level report. It does not represent completion of the full project scope: Login and Accounts Overview remain planned for a later testing iteration.

## 2. Scope and Test Basis

### 2.1 Feature Covered

**Transfer Funds**

The executed conditions covered:

- A valid positive transfer between different accounts.
- Submission with an empty amount.
- Submission with alphabetic input.
- Submission with a negative amount.
- A transfer where source and destination are the same account.
- Consistency of transaction records and balances after a valid transfer.

### 2.2 Environment and Test Data

| Attribute | Details |
|---|---|
| Application | ParaBank public demonstration environment |
| Application URL | https://parabank.parasoft.com/parabank/index.htm |
| Test user | Fictitious demonstration user |
| Accounts used | 13344 and 12345 |
| Execution period | 2026-11-28 |
| Test approach | Manual functional testing |
| Tracking | Jira — BANKQA-1 |
| Documentation and evidence | GitHub repository |

Only fictitious demonstration data was used. The application environment and account data are controlled by the demonstration service and may change.

### 2.3 Test Design Approach

The test cases were designed around positive and negative functional conditions and transaction-data consistency. The Test Plan also identifies Equivalence Partitioning and Boundary Value Analysis as techniques to consider where applicable. The execution records do not claim that a complete formal equivalence-partition or boundary-value analysis was performed for every input field.

## 3. Execution Summary

### 3.1 Results by Test Case

| Test Case | Condition | Result | Execution Record |
|---|---|---|---|
| QA-TC-TRF-001 | Valid $10.50 transfer between accounts 13344 and 12345 | **Pass** | [QA-TR-001](../test-execution/QA-TR-001.md) |
| QA-TC-TRF-002 | Empty transfer amount | **Blocked** | [QA-TR-002](../test-execution/QA-TR-002.md) |
| QA-TC-TRF-003 | Alphabetic amount (`abc`) | **Blocked** | [QA-TR-003](../test-execution/QA-TR-003.md) |
| QA-TC-TRF-004 | Negative amount (-$10.00) | **Blocked** | [QA-TR-004](../test-execution/QA-TR-004.md) |
| QA-TC-TRF-005 | Same source and destination account | **Blocked** | [QA-TR-005](../test-execution/QA-TR-005.md) |
| QA-TC-TRF-006 | Transaction record and balance consistency after a $5.00 transfer | **Pass** | [QA-TR-006](../test-execution/QA-TR-006.md) |

### 3.2 Totals

| Status | Count |
|---|---:|
| Pass | 2 |
| Fail | 0 |
| Blocked | 4 |
| Not Run | 0 |
| **Total test cases with execution records** | **6** |

All six test cases have execution records. A Blocked result means that the application behavior was exercised and documented, but Pass or Fail could not be assigned because the expected result has not been established by an authoritative requirement. It does not mean that the test was skipped.

## 4. Key Results

### 4.1 Passed Tests

**QA-TC-TRF-001 — Valid transfer**

A transfer of $10.50 from account 13344 to account 12345 was confirmed. The source history displayed a $10.50 debit and the destination history displayed a matching $10.50 credit.

**QA-TC-TRF-006 — Transaction records consistency**

A transfer of $5.00 from account 13344 to account 12345 was confirmed. The source account balance changed from $1,241.10 to $1,236.10, and the destination account balance changed from -$3,020.00 to -$3,015.00. The debit, credit, transfer confirmation, and displayed final balances were consistent with the transaction amount.

### 4.2 Blocked Tests and Observations

| Test Case | Observed Application Behavior | Outstanding Clarification |
|---|---|---|
| QA-TC-TRF-002 | Empty amount submission displayed an internal error. | Required-field behavior and expected validation response. |
| QA-TC-TRF-003 | Alphabetic input `abc` displayed an internal error. | Accepted amount formats and expected invalid-input response. |
| QA-TC-TRF-004 | A negative amount of -$10.00 was accepted and recorded as negative debit and credit entries. | Whether negative transfer amounts are permitted. |
| QA-TC-TRF-005 | A $10.00 transfer to the same account was accepted; sent and received entries were recorded, while the displayed balance remained unchanged. | Whether same-account transfers are permitted and how they should be represented. |

These observations are documented in the [Potential Defect and Requirement Clarification Register](../defect-reports/potential-defects-register.md). They are not reported as confirmed defects because the applicable expected behavior has not been established by an authoritative requirement.

## 5. Evidence Summary

A total of **19 evidence files** are registered for the six Transfer Funds test cases.

The evidence set includes form inputs, application responses, account activity, and before/after balance views where captured.

See the [Evidence Register](../evidence/README.md) and the [Transfer Funds evidence directory](../evidence/transfer-funds/).

A separate screenshot of the success confirmation for QA-TC-TRF-001 was not retained. The confirmation was reported by the tester and the corresponding source and destination account-history screenshots were retained.

## 6. Potential Defects and Requirement Clarifications

Four observations require follow-up:

1. Empty amount submission results in an internal error.
2. Alphabetic amount submission results in an internal error.
3. Negative transfer amounts are accepted and recorded.
4. Transfers to the same source and destination account are accepted.

No severity or priority has been assigned to these observations. Such classification should follow confirmation of the applicable requirement and assessment of impact.

No formal defect is considered confirmed or closed by this report. The observations and clarification questions are tracked in the [Potential Defect and Requirement Clarification Register](../defect-reports/potential-defects-register.md) and Jira issue [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1).

## 7. Limitations and Risks

- This report covers Transfer Funds only. Login and Accounts Overview have not yet been formally executed in this project iteration.
- The reviewed project artifacts do not contain authoritative business requirements for all tested validation and account-transfer rules.
- The application is a public demonstration environment. Its data and behavior may change independently of this project.
- Testing was manual and limited to the documented test data and execution records.
- The destination account in QA-TC-TRF-006 had an initial balance of -$3,020.00 and an available balance of $0.00. The application accepted the $5.00 incoming transfer. This is recorded as an observation only; no conclusion about overdraft or transfer-eligibility rules is made.
- The original exploratory Jira note for an earlier successful transfer referenced account 15897. The formal QA-TR-001 execution used account 12345 in a separate session; these records are kept distinct.

## 8. Conclusion and Recommended Follow-up

The Transfer Funds execution set is complete for the six cases defined in this iteration: two passed and four remain blocked pending requirement clarification.

The valid-transfer and transaction-consistency checks passed for the specific data sets executed. However, the behavior observed for empty, alphabetic, and negative amounts, and for transfers to the same account, requires clarification before formal defect decisions can be made.

Recommended next activities:

1. Obtain or define an authoritative expected result for the four blocked conditions.
2. Reassess the four potential defect observations against those requirements and create formal Jira Bug issues only where a requirement violation is established.
3. Continue the planned functional testing of Login and Accounts Overview.
4. Update this report when additional scope is executed or requirement clarifications change the test outcomes.

The results in this report apply only to the documented ParaBank demonstration environment and executed test data. They do not establish that the overall application is defect-free.

---

**Document ID:** QA-TSR-001  
**Version:** 1.0  
**Status:** Interim — Transfer Funds Execution Completed
