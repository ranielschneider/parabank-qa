# Test Execution Record — Empty Transfer Amount

**Document ID:** QA-TR-002  
**Version:** 1.0  
**Status:** Blocked — Expected Result Pending Requirements Confirmation  
**Application:** ParaBank  
**Test Case:** [QA-TC-TRF-002](../test-cases/transfer-funds-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-TRF-002 |
| Feature | Transfer Funds |
| Source account | 13344 |
| Destination account | 12345 |
| Amount | Empty |
| Actual application response | Internal error |
| Execution status | **BLOCKED** |

## 2. Preconditions

- ParaBank was accessible.
- The tester was authenticated as the demo user John Smith.
- Source and destination accounts were available.
- The Transfer Funds feature was accessible.

## 3. Test Data and Action

The tester selected source account 13344 and destination account 12345, left the Amount field empty, and submitted the transfer form.

## 4. Actual Result

The application displayed the following message:

> An internal error has occurred and has been logged.

No successful transfer confirmation was displayed.

## 5. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Empty amount handling | Pending confirmation against an authoritative requirement | Application displayed an internal error | Blocked — expected result not baselined |

The observed internal error is recorded as factual behavior. It is not classified as a confirmed defect in the absence of an approved requirement defining the expected validation behavior.

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-TRF-003 | [QA-TC-TRF-002-empty-amount-before-submit.png](../evidence/transfer-funds/QA-TC-TRF-002-empty-amount-before-submit.png) | Form before submission, with the Amount field empty |
| QA-EVD-TRF-004 | [QA-TC-TRF-002-empty-amount-error.png](../evidence/transfer-funds/QA-TC-TRF-002-empty-amount-error.png) | Internal error displayed after submission |

## 7. Conclusion

The application response to an empty transfer amount was observed and documented. The test remains blocked because the expected behavior has not been confirmed by an authoritative business requirement.

The expected result must be clarified before assigning Pass or Fail and before reporting the behavior as a confirmed defect.

---

**Execution note:** This record documents the observed behavior for the selected test data only. It does not establish the application's complete validation rules.
