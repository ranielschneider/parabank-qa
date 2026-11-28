# Test Execution Record — Accounts Associated with the User

**Document ID:** QA-TR-014  
**Version:** 1.0  
**Status:** Completed — BLOCKED  
**Application:** ParaBank  
**Test Case:** [QA-TC-ACC-002](../test-cases/accounts-overview-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-ACC-002 |
| Feature | Accounts Overview |
| Observed account rows | 18 |
| Last account displayed | 54321 |
| Execution status | **BLOCKED** |

## 2. Test Action

The tester opened Accounts Overview and inspected the account table, including the lower portion of the page after scrolling to the end of the list.

The following 18 account identifiers were observed:

12345, 12456, 12567, 12678, 12789, 12900, 13011, 13122, 13233, 13344, 13566, 13677, 13788, 13899, 15786, 16785, 17118, 54321.

The last displayed account was 54321. The bottom of the table also displayed a total of $1,248.67 and the note: “*Balance includes deposits that may be subject to holds.”

## 3. Actual Results

- The Accounts Overview table displayed 18 account rows.
- Each observed row contained an account identifier, Balance, and Available Amount.
- The account list continued below the initially visible area and the tester scrolled to its bottom.
- The final visible account identifier was 54321.
- The table displayed a total of $1,248.67.
- The Balance footnote explained that the balance may include deposits subject to holds.

These values describe the inspected demonstration session. Account balances may change as transactions are performed.

## 4. Expected vs. Actual Result

| Verification | Expected result | Actual result | Assessment |
|---|---|---|---|
| Account rows are displayed | Accounts associated with the authenticated user are displayed | 18 account rows were visible | Observed |
| Account identifiers | Displayed identifiers correspond to the user's expected account inventory | Identifiers were recorded, but no authoritative reference inventory is available | Requirement clarification required |
| List end | All expected accounts are displayed | The list was scrolled to its last visible row, account 54321 | Observed; completeness not confirmed |

## 5. Requirement Clarification and Blocker

The test remains **Blocked** because no authoritative inventory of the accounts expected for the fictitious demo user is available in the reviewed project materials.

The 18 observed account identifiers and the end of the displayed list are documented. However, the tester cannot determine whether these are all accounts associated with the user or whether any account is missing without an independent expected list.

The displayed total is recorded as an observation only; no reconciliation rule or expected aggregate value has been supplied.

## 6. Evidence

| Evidence ID | Filename | Description | Repository Status |
|---|---|---|---|
| QA-EVD-ACC-001-A | [QA-EVD-ACC-001-A.png](../evidence/accounts-overview/QA-EVD-ACC-001-A.png) | Upper portion of Accounts Overview showing the first visible account rows | Uploaded |
| QA-EVD-ACC-001-B | [QA-EVD-ACC-001-B.png](../evidence/accounts-overview/QA-EVD-ACC-001-B.png) | Lower portion showing the final account 54321, table total of $1,248.67, and Balance footnote | Uploaded |

The two screenshots together show the account table from its upper section through its last visible row.


## 7. Conclusion

The Accounts Overview table was inspected through its last visible row. Eighteen account identifiers were recorded, ending with account 54321. The case remains Blocked pending an authoritative expected account inventory that would allow the displayed list to be assessed for completeness.

---

**Document ID:** QA-TR-014  
**Version:** 1.0  
**Status:** Completed — BLOCKED
