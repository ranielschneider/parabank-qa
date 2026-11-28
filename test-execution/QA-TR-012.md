# Test Execution Record — Account Balance and Available Amount Consistency

**Document ID:** QA-TR-012  
**Version:** 1.0  
**Status:** Completed — PASS  
**Application:** ParaBank  
**Test Case:** [QA-TC-ACC-003](../test-cases/accounts-overview-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-ACC-003 |
| Feature | Accounts Overview |
| Selected account | 12345 |
| Execution status | **PASS** |

## 2. Test Action

The tester inspected account 12345 in the Accounts Overview table, then opened the same account through its account-number link and reviewed the Account Details page.

The two screenshots were captured during the exploratory inspection and are being retained for the agreed batch evidence upload. The evidence files will be added to the repository together with the other Accounts Overview screenshots.

## 3. Actual Results

The following values were observed for account 12345:

| Field | Accounts Overview | Account Details |
|---|---:|---:|
| Balance | -$2,295.55 | -$2,295.55 |
| Available Amount / Available | $0.00 | $0.00 |

Both pages displayed the balance and available amount for the selected account. The values were consistent across the two views at the time of inspection.

## 4. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Balance field | Balance is displayed in Accounts Overview and Account Details | Displayed as -$2,295.55 in both views | Pass |
| Available amount field | Available amount is displayed in both views | Displayed as $0.00 in both views | Pass |
| Cross-page consistency | Values for the same account are consistent between the two pages | Both values matched | Pass |

No calculation rule relating Balance to Available Amount is inferred from this comparison.

## 5. Evidence

| Evidence ID | Filename | Description | Repository Status |
|---|---|---|---|
| QA-EVD-ACC-001-A | [QA-EVD-ACC-001-A.png](../evidence/accounts-overview/QA-EVD-ACC-001-A.png) | Accounts Overview row for account 12345 showing Balance -$2,295.55 and Available Amount $0.00 | Uploaded |
| QA-EVD-ACC-002 | [QA-EVD-ACC-002.png](../evidence/accounts-overview/QA-EVD-ACC-002.png) | Account Details for account 12345 showing Balance -$2,295.55 and Available $0.00 | Uploaded |

The same Account Details screenshot is also referenced by QA-TR-013 because it supports both the balance comparison and the account-to-transaction navigation path. The file is stored once in the repository.


## 6. Conclusion

QA-TC-ACC-003 passed for account 12345 in the inspected ParaBank demonstration session. The Balance and Available Amount were displayed in both Accounts Overview and Account Details, and the values matched across the two views.

This result applies to the selected account and the observed session only. It does not establish a general business rule for calculating Available Amount.

---

**Document ID:** QA-TR-012  
**Version:** 1.0  
**Status:** Completed — PASS
