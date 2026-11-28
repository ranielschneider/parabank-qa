# Potential Defect and Requirement Clarification Register

| Document Control | Details |
|---|---|
| Document ID | QA-PDR-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 1.0 |
| Status | Open — Requirement Clarification Pending |
| Related Jira Issue | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |

---

## 1. Purpose

This register consolidates unexpected behaviors observed during Transfer Funds testing that may represent defects.

An observation is not treated as a confirmed defect until the expected behavior is supported by an authoritative requirement, specification, or explicitly documented and justified test assumption.

No severity or priority is assigned to the entries below because the applicable business rules have not yet been confirmed.

## 2. Potential Findings

### PDR-001 — Empty Amount Submission Displays an Internal Error

| Attribute | Details |
|---|---|
| Related test case | [QA-TC-TRF-002](../test-cases/transfer-funds-test-cases.md) |
| Execution record | [QA-TR-002](../test-execution/QA-TR-002.md) |
| Jira | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Evidence | [Before submission](../evidence/transfer-funds/QA-TC-TRF-002-empty-amount-before-submit.png), [Error response](../evidence/transfer-funds/QA-TC-TRF-002-empty-amount-error.png) |
| Status | Pending requirement confirmation |

**Observed behavior**

The tester submitted the Transfer Funds form with source account 13344, destination account 12345, and the Amount field empty. ParaBank displayed: "An internal error has occurred and has been logged."

**Requirement clarification**

- Is the Amount field mandatory?
- What validation response should be displayed when the field is empty?
- Should submission be prevented before a transfer request is processed?

**Assessment**

Potential input-validation or error-handling issue. Not a confirmed defect.

---

### PDR-002 — Alphabetic Amount Submission Displays an Internal Error

| Attribute | Details |
|---|---|
| Related test case | [QA-TC-TRF-003](../test-cases/transfer-funds-test-cases.md) |
| Execution record | [QA-TR-003](../test-execution/QA-TR-003.md) |
| Jira | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Evidence | [Before submission](../evidence/transfer-funds/QA-TC-TRF-003-alphabetic-amount-before-submit.png), [Error response](../evidence/transfer-funds/QA-TC-TRF-003-alphabetic-amount-error.png) |
| Status | Pending requirement confirmation |

**Observed behavior**

The tester submitted the Transfer Funds form with source account 13344, destination account 12345, and the alphabetic value `abc` in the Amount field. ParaBank displayed: "An internal error has occurred and has been logged."

The transaction histories were not verified as part of this execution record.

**Requirement clarification**

- Which amount formats and characters are accepted?
- How should non-numeric input be handled?
- What validation response is expected?

**Assessment**

Potential input-validation or error-handling issue. Not a confirmed defect.

---

### PDR-003 — Negative Transfer Amount Is Accepted and Recorded

| Attribute | Details |
|---|---|
| Related test case | [QA-TC-TRF-004](../test-cases/transfer-funds-test-cases.md) |
| Execution record | [QA-TR-004](../test-execution/QA-TR-004.md) |
| Jira | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Evidence | [Before submission](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-before-submit.png), [Confirmation](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-transfer-confirmation.png), [Source activity](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-source-account-activity.png), [Destination activity](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-destination-account-activity.png) |
| Status | Pending business-rule confirmation |

**Observed behavior**

The tester submitted a transfer of -$10.00 from account 13344 to account 12345. ParaBank displayed a successful confirmation. The source history recorded Funds Transfer Sent with a debit of -$10.00, and the destination history recorded Funds Transfer Received with a credit of -$10.00.

**Requirement clarification**

- Are negative transfer amounts prohibited?
- What response should the application return for a negative amount?
- What transaction and balance behavior is expected?

**Assessment**

Potential business-rule enforcement and transaction-validation issue. Not a confirmed defect.

---

### PDR-004 — Transfer Between the Same Source and Destination Account Is Accepted

| Attribute | Details |
|---|---|
| Related test case | [QA-TC-TRF-005](../test-cases/transfer-funds-test-cases.md) |
| Execution record | [QA-TR-005](../test-execution/QA-TR-005.md) |
| Jira | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Evidence | [Before submission](../evidence/transfer-funds/QA-TC-TRF-005-same-account-before-submit.png), [Confirmation](../evidence/transfer-funds/QA-TC-TRF-005-same-account-transfer-confirmation.png), [Account activity](../evidence/transfer-funds/QA-TC-TRF-005-same-account-account-activity.png) |
| Status | Pending business-rule confirmation |

**Observed behavior**

The tester submitted a transfer of $10.00 using account 13344 as both source and destination. ParaBank displayed a successful confirmation. The account activity recorded both Funds Transfer Sent and Funds Transfer Received entries for $10.00. The displayed account balance remained $1,241.10 in the captured before/after views.

**Requirement clarification**

- Are transfers between the same account permitted?
- If permitted, should sent and received transaction entries both be created?
- What balance behavior is expected?

**Assessment**

Potential business-rule enforcement or transaction-recording issue. Not a confirmed defect.

---

## 3. Consolidated Requirement Questions

The following questions should be clarified with the requirement owner or product owner:

1. Is the transfer amount mandatory?
2. Which numeric formats and decimal precision are accepted?
3. Are zero and negative transfer amounts permitted?
4. Are transfers between the same source and destination account permitted?
5. What user-facing validation or error response is expected for invalid input?

## 4. Follow-up and Disposition

| Finding | Current disposition | Required next action |
|---|---|---|
| PDR-001 | Open — pending clarification | Confirm required-field and validation behavior |
| PDR-002 | Open — pending clarification | Confirm accepted input format and invalid-input handling |
| PDR-003 | Open — pending clarification | Confirm negative-amount business rule |
| PDR-004 | Open — pending clarification | Confirm same-account transfer rule |

After clarification, each finding must be reassessed. Where an authoritative expected result is available and the actual result violates it, create a formal Jira Bug with reproduction steps, expected and actual results, impact assessment, and evidence. Otherwise, update the test case and register with the agreed requirement.

---

**Document ID:** QA-PDR-001  
**Version:** 1.0  
**Status:** Open — Requirement Clarification Pending
