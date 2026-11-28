# Test Execution Record — Navigate to Account and Transaction Details

**Document ID:** QA-TR-013  
**Version:** 1.0  
**Status:** Completed — PASS  
**Application:** ParaBank  
**Test Case:** [QA-TC-ACC-004](../test-cases/accounts-overview-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-ACC-004 |
| Feature | Accounts Overview |
| Selected account | 12345 |
| Selected transaction | Check #1111 |
| Transaction ID | 12145 |
| Execution status | **PASS** |

## 2. Test Action

The tester followed the navigation path through the ParaBank account pages:

1. Opened Accounts Overview.
2. Selected account 12345 using its account-number link.
3. Inspected the Account Details page and its transaction history.
4. Selected the transaction description **Check #1111**.
5. Inspected the Transaction Details page.

## 3. Actual Results

### 3.1 Account Details

The application opened the Account Details page for the selected account and displayed:

| Field | Actual value |
|---|---|
| Account Number | 12345 |
| Account Type | CHECKING |
| Balance | -$2,295.55 |
| Available | $0.00 |

The transaction history was displayed with the columns Date, Transaction, Debit (-), and Credit (+).

### 3.2 Transaction Details

Selecting **Check #1111** opened the Transaction Details page. The application displayed:

| Field | Actual value |
|---|---|
| Transaction ID | 12145 |
| Date | 12-11-2025 |
| Description | Check #1111 |
| Type | Credit |
| Amount | $300.00 |

The account number and transaction description shown in the detail pages corresponded to the selected account and transaction.

## 4. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Account navigation | Selecting an account identifier opens its Account Details page | Account 12345 details were displayed | Pass |
| Account information | Account number, type, balance, and available amount are displayed | All four fields were displayed | Pass |
| Transaction history | Account activity displays date, description, debit, and credit information | All four columns were displayed | Pass |
| Transaction navigation | Selecting a transaction description opens its Transaction Details page | Check #1111 opened Transaction Details | Pass |
| Transaction information | Transaction ID, date, description, type, and amount are displayed | All five fields were displayed | Pass |
| Record correspondence | Detail pages correspond to the selected account and transaction | Account 12345 and Check #1111 / ID 12145 were displayed | Pass |

## 5. Evidence

The screenshots were captured during the exploratory inspection and are reserved for the agreed batch upload to `evidence/`.

| Planned Evidence ID | Planned Filename | Description | Repository Status |
|---|---|---|---|
| QA-EVD-ACC-002 | QA-EVD-ACC-002.png | Account Details page for account 12345 showing account information and transaction history | Pending batch upload |
| QA-EVD-ACC-003 | QA-EVD-ACC-003.png | Transaction Details page for Check #1111, transaction ID 12145 | Pending batch upload |

The repository evidence register and links will be updated after these files are uploaded. The Accounts Overview landing-page evidence is referenced separately in the related Accounts Overview test records.

## 6. Conclusion

QA-TC-ACC-004 passed. The application opened Account Details for account 12345 after the account link was selected. Selecting the Check #1111 transaction then opened Transaction Details and displayed the transaction identifier, date, description, type, and amount.

The screenshots are being retained for the agreed batch upload; no duplicate evidence files were created during this execution.

---

**Document ID:** QA-TR-013  
**Version:** 1.0  
**Status:** Completed — PASS
