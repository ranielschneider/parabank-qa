# Transfer Funds — Test Cases

**Document ID:** QA-TC-TRF-001  
**Version:** 1.0  
**Status:** Draft — Requirements Review Required  
**Application:** ParaBank  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Last Updated:** 2026-11-28

---

## 1. Purpose

This document defines the test cases for the Transfer Funds feature. The cases are derived from the exploratory scenarios documented in [QA-TS-001](../test-scenarios/README.md).

The expected results for cases involving business-rule decisions remain subject to confirmation. No unverified business rule is treated as an approved requirement.

## 2. Preconditions

- ParaBank is accessible.
- The tester can authenticate using an authorised fictitious demo account.
- At least two accessible accounts are available for transfer testing.
- The tester can access the Transfer Funds feature.
- Account balances and transaction histories can be inspected.

## 3. Test Cases

### QA-TC-TRF-001 — Transfer a valid amount between distinct accounts

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-TRF-001 |
| Priority | High |
| Type | Positive / Functional |
| Status | Pass — see [QA-TR-001](../test-execution/QA-TR-001.md) |

**Test data**
- Source account: 13344.
- Destination account: 12345.
- Amount: $10.50.

**Steps**
1. Sign in to ParaBank.
2. Open Transfer Funds.
3. Select account 13344 as the source account.
4. Select account 12345 as the destination account.
5. Enter $10.50 as the transfer amount.
6. Submit the transfer.
7. Review the confirmation message.
8. Inspect the transaction histories of both accounts.

**Expected result**
- The application processes the transfer and displays a transaction confirmation.
- The source account records the outgoing transaction.
- The destination account records the corresponding incoming transaction.
- The transaction amount is consistent in both records.

**Execution reference:** A transfer of $10.50 from account 13344 to account 12345 was formally executed and passed on 2026-11-28. See [QA-TR-001](../test-execution/QA-TR-001.md). The earlier exploratory transfer involving account 15897 belongs to a different session and is documented separately.

---

### QA-TC-TRF-002 — Submit a transfer with an empty amount

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-TRF-002 |
| Priority | High |
| Type | Negative / Input Validation |
| Status | Blocked — see [QA-TR-002](../test-execution/QA-TR-002.md) |

**Test data**
- Source account: an accessible account.
- Destination account: a different accessible account.
- Amount: empty.

**Steps**
1. Sign in to ParaBank.
2. Open Transfer Funds.
3. Select the source and destination accounts.
4. Leave the amount field empty.
5. Submit the transfer.
6. Observe the application response.

**Expected result**
- The expected validation behaviour must be confirmed against an approved requirement.
- The application response, including any error message or technical error, must be recorded.
- Verify whether any transaction was created.

**Exploratory reference:** An internal error was observed when the amount was left empty. The required validation behaviour has not been confirmed.

---

### QA-TC-TRF-003 — Submit a transfer with alphabetic characters in the amount field

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-TRF-003 |
| Priority | High |
| Type | Negative / Input Validation |
| Status | Blocked — see [QA-TR-003](../test-execution/QA-TR-003.md) |

**Test data**
- Source account: an accessible account.
- Destination account: a different accessible account.
- Amount: `abc`.

**Steps**
1. Sign in to ParaBank.
2. Open Transfer Funds.
3. Select the source and destination accounts.
4. Enter `abc` in the amount field.
5. Submit the transfer.
6. Observe the application response.
7. Verify whether any transaction was created.

**Expected result**
- The expected validation behaviour must be confirmed against an approved requirement.
- Record the application response and verify that no unintended transaction is created.

**Execution reference:** An internal error was observed when alphabetic characters were entered. See [QA-TR-003](../test-execution/QA-TR-003.md). The required validation behaviour has not been confirmed.

---

### QA-TC-TRF-004 — Submit a transfer with a negative amount

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-TRF-004 |
| Priority | High |
| Type | Negative / Boundary and Input Validation |
| Status | Blocked — see [QA-TR-004](../test-execution/QA-TR-004.md) |

**Test data**
- Source account: an accessible account.
- Destination account: a different accessible account.
- Amount: a negative numeric value.

**Steps**
1. Sign in to ParaBank.
2. Open Transfer Funds.
3. Select the source and destination accounts.
4. Enter a negative amount.
5. Submit the transfer.
6. Inspect the response and both account histories.

**Expected result**
- The expected behaviour for negative transfer amounts must be confirmed with the product owner or an authoritative requirement.
- Record whether the application accepts or rejects the input.
- Verify the resulting account balances and transaction records.

**Execution reference:** A negative amount of -$10.00 was accepted and recorded in both account histories. See [QA-TR-004](../test-execution/QA-TR-004.md). Whether this violates the intended business rule remains unconfirmed.

---

### QA-TC-TRF-005 — Select the same account as source and destination

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-TRF-005 |
| Priority | Medium |
| Type | Negative / Business Rule Validation |
| Status | Blocked — see [QA-TR-005](../test-execution/QA-TR-005.md) |

**Test data**
- Source account: an accessible account.
- Destination account: the same account.
- Amount: a positive numeric value.

**Steps**
1. Sign in to ParaBank.
2. Open Transfer Funds.
3. Select the same account in both account fields, if the interface permits it.
4. Enter a positive amount.
5. Submit the transfer.
6. Inspect the application response and account history.

**Expected result**
- The expected behaviour for transfers between the same account must be confirmed with the product owner or an authoritative requirement.
- Record whether the application permits or rejects the operation.
- Verify any resulting transaction records and balance changes.

**Execution reference:** A transfer of $10.00 to the same account was accepted and generated outgoing and incoming transaction entries. See [QA-TR-005](../test-execution/QA-TR-005.md). Whether this violates the intended business rule remains unconfirmed.

---

### QA-TC-TRF-006 — Verify transaction records after a successful transfer

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-TRF-006 |
| Priority | High |
| Type | Positive / Data Consistency |
| Status | Pass — see [QA-TR-006](../test-execution/QA-TR-006.md) |

**Test data**
- Source account: 13344.
- Destination account: 12345.
- Amount: $5.00.

**Steps**
1. Sign in to ParaBank.
2. Record the current balances of the source and destination accounts.
3. Perform a transfer between the two distinct accounts.
4. Open the source account activity.
5. Open the destination account activity.
6. Compare the transaction records with the submitted amount.

**Execution reference:** A $5.00 transfer from account 13344 to account 12345 was executed on 2026-11-28. The source debit, destination credit, and resulting balances were verified in [QA-TR-006](../test-execution/QA-TR-006.md).

**Expected result**
- The source account displays an outgoing transaction for the submitted amount.
- The destination account displays a corresponding incoming transaction for the same amount.
- The transaction records are consistent with the completed transfer.

## 4. Requirement Clarifications

The following points require confirmation before finalising the expected results:

1. Is the transfer amount mandatory?
2. Which numeric formats and decimal precision are accepted?
3. Is there a minimum permitted transfer amount?
4. Are zero or negative amounts prohibited?
5. Can the source and destination accounts be identical?
6. What validation message or response is expected for invalid input?

Until these points are confirmed, related expected results must remain explicitly marked as pending clarification.

## 5. Execution Record

Test execution must be recorded separately in the test execution documentation. The exploratory observations referenced above must not be treated as formal Pass or Fail results for these test cases.
