# Accounts Overview — Test Cases

| Document Control | Details |
|---|---|
| Document ID | QA-TC-ACC-001 |
| Project | Banking QA Portfolio |
| Application Under Test | ParaBank |
| Version | 1.0 |
| Status | Draft — Requirements Review Required |
| Related Jira Issue | [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1) |
| Related Test Scenarios | [QA-TS-001](../test-scenarios/README.md) |

---

## 1. Purpose

This document defines the detailed manual test cases for the Accounts Overview functionality. The cases are derived from the high-level scenarios documented in [QA-TS-001](../test-scenarios/README.md).

The exploratory inspection identified the account list, displayed balance fields, account detail page, transaction history, and individual transaction detail page. The current test design focuses on verifying the visible information and navigation between these pages without assuming undocumented business rules for balance calculations or account eligibility.

## 2. Scope

The test cases cover:

- Access to Accounts Overview by an authenticated user.
- Display of accounts associated with the authenticated demo user.
- Display and consistency of account balance information.
- Navigation from the account list to account details and transaction details.

## 3. Preconditions

- The ParaBank public demonstration environment is accessible.
- The tester is authenticated using a fictitious demo user.
- The Account Services area is available.
- At least one account is displayed in Accounts Overview.
- Account information and transaction history can be opened for the selected account.

## 4. Test Data

| Data ID | Description | Value / Handling |
|---|---|---|
| TD-ACC-001 | Authenticated demo user | Use the registered fictitious demo user. |
| TD-ACC-002 | Account for detail navigation | Use account 12345 if it is still displayed; otherwise select an account currently available to the demo user and record its ID. |
| TD-ACC-003 | Account balance values | Record the values displayed at execution time. Do not treat exploratory screenshot values as fixed expected balances. |
| TD-ACC-004 | Transaction record | Select a transaction displayed in the chosen account's history. Record its visible description and transaction identifier where available. |

The demonstration environment may change account data as transactions are performed. Test execution must therefore record the actual values shown at the time of execution rather than assuming that exploratory balances remain unchanged.

## 5. Test Cases

### QA-TC-ACC-001 — Access Accounts Overview as an authenticated user

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-ACC-001 |
| Priority | High |
| Type | Positive / Navigation |
| Execution status | **Pass** — see [QA-TR-011](../test-execution/QA-TR-011.md) |

**Test data**
- An authenticated fictitious demo user.

**Steps**
1. Open the ParaBank application in a logged-out state.
2. Log in using valid demo-user credentials.
3. Observe the page displayed immediately after successful authentication.
4. Verify whether the **Accounts Overview** heading and account information table are displayed.

**Expected result**
- The authenticated user can open the Accounts Overview page.
- The page displays the **Accounts Overview** heading and the account information table.
- The authenticated session remains active.

**Execution reference:** After successful authentication, ParaBank displayed Accounts Overview as the landing content. See [QA-TR-011](../test-execution/QA-TR-011.md). The existing evidence [QA-EVD-LOGIN-001](../evidence/login/QA-EVD-LOGIN-001.png), captured for QA-TC-LOGIN-001, is reused because it directly demonstrates the Accounts Overview page.

---

### QA-TC-ACC-002 — Verify that accounts associated with the user are displayed

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-ACC-002 |
| Priority | High |
| Type | Functional / Data Display |
| Execution status | **Blocked** — see [QA-TR-014](../test-execution/QA-TR-014.md) |

**Test data**
- The account list displayed for the authenticated fictitious demo user.
- An authoritative account inventory, if one is available for comparison.

**Steps**
1. Log in using the fictitious demo user.
2. Open **Accounts Overview**.
3. Observe the account rows displayed in the table.
4. Record the account identifiers shown.
5. Check whether the available test data or an authoritative account inventory provides an expected list for comparison.
6. Where a reference inventory is available, compare the displayed account identifiers with that inventory.

**Expected result**
- The Accounts Overview table displays the account identifiers associated with the authenticated demo user.
- Where an authoritative account inventory is available, the displayed account identifiers match that inventory.
- Eighteen account identifiers were observed, ending with 54321. The bottom of the table displayed a total of $1,248.67 and a footnote stating that Balance includes deposits that may be subject to holds. However, the completeness of the list cannot be confirmed without an authoritative account inventory. See [QA-TR-014](../test-execution/QA-TR-014.md) and evidence [QA-EVD-ACC-001-A](../evidence/accounts-overview/QA-EVD-ACC-001-A.png) and [QA-EVD-ACC-001-B](../evidence/accounts-overview/QA-EVD-ACC-001-B.png).

---

### QA-TC-ACC-003 — Verify account balance and available amount display

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-ACC-003 |
| Priority | High |
| Type | Functional / Data Display |
| Execution status | **Pass** — see [QA-TR-012](../test-execution/QA-TR-012.md) |

**Test data**
- At least one account displayed in Accounts Overview.
- The balance and available amount shown for the selected account at execution time.

**Steps**
1. Log in using the fictitious demo user.
2. Open **Accounts Overview**.
3. Identify an account in the table.
4. Record the values displayed under **Balance** and **Available Amount** for that account.
5. Open the selected account by clicking its account identifier.
6. Record the balance and available amount displayed in **Account Details**.
7. Compare the values shown in Accounts Overview with the corresponding values in Account Details.

**Expected result**
- Each displayed account row includes a Balance and an Available Amount value.
- The selected account's displayed Balance and Available Amount are also present in Account Details.
- Values for the same account are consistent between Accounts Overview and Account Details at the time of inspection.
- No calculation rule relating Balance to Available Amount is assumed unless an authoritative requirement is provided.

**Execution reference:** Account 12345 displayed Balance -$2,295.55 and Available Amount $0.00 in Accounts Overview and Account Details. See [QA-TR-012](../test-execution/QA-TR-012.md). See [QA-EVD-ACC-001-A](../evidence/accounts-overview/QA-EVD-ACC-001-A.png) and [QA-EVD-ACC-002](../evidence/accounts-overview/QA-EVD-ACC-002.png) in the repository evidence register.

---

### QA-TC-ACC-004 — Navigate from Accounts Overview to account and transaction details

| Attribute | Definition |
|---|---|
| Related scenario | QA-SCN-ACC-004 |
| Priority | Medium |
| Type | Functional / Navigation |
| Execution status | **Pass** — see [QA-TR-013](../test-execution/QA-TR-013.md) |

**Test data**
- An account displayed in Accounts Overview; use account 12345 if it remains available.
- At least one transaction displayed in that account's activity history.

**Steps**
1. Log in using the fictitious demo user.
2. Open **Accounts Overview**.
3. Select an account by clicking its account identifier.
4. Observe the **Account Details** page.
5. Verify the account number and account type displayed.
6. Verify that the account balance and available amount are displayed.
7. Inspect the transaction history table and its visible columns.
8. Select a transaction by clicking its description.
9. Observe the **Transaction Details** page.

**Expected result**
- Selecting an account identifier opens the corresponding Account Details page.
- The Account Details page displays the selected account number, account type, balance, and available amount.
- The account activity is displayed in a transaction table containing date, transaction description, debit, and credit information.
- Selecting a transaction description opens the corresponding Transaction Details page.
- The Transaction Details page displays the transaction identifier, date, description, type, and amount.
- The account and transaction identifiers displayed in the detail pages correspond to the items selected.

**Execution reference:** Account 12345 opened Account Details; selecting Check #1111 opened Transaction Details for transaction ID 12145. See [QA-TR-013](../test-execution/QA-TR-013.md). See [QA-EVD-ACC-002](../evidence/accounts-overview/QA-EVD-ACC-002.png) and [QA-EVD-ACC-003](../evidence/accounts-overview/QA-EVD-ACC-003.png) in the repository evidence register.

## 6. Exploratory Interface Observations

The following observations were made during the initial inspection of Accounts Overview and its related detail pages. They are exploratory observations, not formal test execution results.

| Observation ID | Observation |
|---|---|
| OBS-ACC-001 | Accounts Overview displays a table of accounts for the authenticated demo user. |
| OBS-ACC-002 | Account identifiers are presented as clickable links. |
| OBS-ACC-003 | The account table contains the columns Account, Balance*, and Available Amount. |
| OBS-ACC-004 | The inspected list includes positive, negative, and zero balances. |
| OBS-ACC-005 | In the inspected data, some accounts with a negative balance displayed an Available Amount of $0.00. |
| OBS-ACC-006 | The Balance asterisk is explained by a footnote: “Balance includes deposits that may be subject to holds.” |
| OBS-ACC-007 | The initial screenshot did not show the entire account list; additional rows may be available below the visible area. |
| OBS-ACC-008 | Selecting account 12345 opened the Account Details page. |
| OBS-ACC-009 | Account Details displayed the account number and account type. |
| OBS-ACC-010 | Account Details displayed Balance and Available values. |
| OBS-ACC-011 | The account activity table displayed Date, Transaction, Debit (-), and Credit (+) columns. |
| OBS-ACC-012 | Transaction descriptions were presented as clickable links. |
| OBS-ACC-013 | The Balance displayed in Account Details for account 12345 matched the value previously observed for that account in Accounts Overview at the time of inspection. |
| OBS-ACC-014 | Selecting a transaction description opened the Transaction Details page. |
| OBS-ACC-015 | Transaction Details displayed Transaction ID, Date, Description, Type, and Amount. |
| OBS-ACC-016 | The inspected transaction detail page identified the selected transaction as a Credit transaction. |
| OBS-ACC-017 | Eighteen account rows were visible in the inspected list, ending with account 54321. |
| OBS-ACC-018 | The bottom of the inspected account table displayed a total of $1,248.67. |

The values and behaviors above describe the inspected demonstration data and interface. They do not establish undocumented account or transaction business rules.

## 7. Requirement Clarifications

The following points require confirmation before expected results and defect assessments can be finalised:

1. What is the authoritative expected list of accounts associated with the demo user?
2. What does the asterisk after **Balance** mean, and is an explanatory note expected?
3. What is the business definition and calculation rule for **Available Amount**?
4. Which account and transaction information must always be displayed?
5. Are any sorting, pagination, or maximum-row rules defined for the account list or transaction history?

Until these points are confirmed, no assumption about account-list completeness, balance calculations, or additional display rules should be treated as an approved requirement.

## 8. Execution and Traceability

Execution results must be recorded separately in the test execution documentation. Each execution record must reference the relevant test case ID and include actual results, execution status, and supporting evidence where applicable.

The exploratory observations in Section 6 must remain distinct from formal Pass, Fail, Blocked, or Not Run execution outcomes.

---

**Document ID:** QA-TC-ACC-001  
**Version:** 1.0  
**Status:** Draft — Requirements Review Required
