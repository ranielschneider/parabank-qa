# Test Execution Record — Negative Transfer Amount

**Document ID:** QA-TR-004  
**Version:** 1.0  
**Status:** Blocked — Expected Result Pending Requirements Confirmation  
**Application:** ParaBank  
**Test Case:** [QA-TC-TRF-004](../test-cases/transfer-funds-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-TRF-004 |
| Feature | Transfer Funds |
| Source account | 13344 |
| Destination account | 12345 |
| Amount submitted | -$10.00 |
| Application response | Transfer Complete |
| Execution status | **BLOCKED** |

## 2. Preconditions

- ParaBank was accessible.
- The tester was authenticated as the demo user John Smith.
- Source and destination accounts were available.
- The Transfer Funds feature was accessible.

## 3. Test Data and Action

The tester selected source account 13344 and destination account 12345, entered -$10.00 in the Amount field, and submitted the transfer form.

## 4. Actual Result

The application displayed the confirmation:

> -$10.00 has been transferred from account #13344 to account #12345.

The account activity records show:

- **Source account 13344:** Funds Transfer Sent, with a debit value of -$10.00.
- **Destination account 12345:** Funds Transfer Received, with a credit value of -$10.00.

The account details screenshots also display balances of $1,241.10 for account 13344 and -$3,020.00 for account 12345 at the time captured. These are the displayed balances; this record does not attribute the entire balances to this single test transaction.

## 5. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Negative amount handling | Pending confirmation against an authoritative business requirement | Application accepted the amount and displayed Transfer Complete | Blocked — expected result not baselined |
| Source account activity | Pending confirmation of expected negative-amount handling | Funds Transfer Sent recorded with debit -$10.00 | Observed |
| Destination account activity | Pending confirmation of expected negative-amount handling | Funds Transfer Received recorded with credit -$10.00 | Observed |

The application accepted and recorded the negative amount. This behavior is documented as observed; it is not classified as a confirmed defect until the intended business rule is established.

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-TRF-007 | [QA-TC-TRF-004-negative-amount-before-submit.png](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-before-submit.png) | Form before submission with -$10.00 entered |
| QA-EVD-TRF-008 | [QA-TC-TRF-004-negative-amount-transfer-confirmation.png](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-transfer-confirmation.png) | Transfer confirmation displayed by ParaBank |
| QA-EVD-TRF-009 | [QA-TC-TRF-004-negative-amount-source-account-activity.png](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-source-account-activity.png) | Source account activity |
| QA-EVD-TRF-010 | [QA-TC-TRF-004-negative-amount-destination-account-activity.png](../evidence/transfer-funds/QA-TC-TRF-004-negative-amount-destination-account-activity.png) | Destination account activity |

## 7. Conclusion

The negative transfer amount was accepted by ParaBank and recorded in both account histories. The test remains blocked because the expected behavior for negative transfer amounts has not been confirmed by an authoritative business requirement.

The product owner or requirement owner must clarify whether negative transfer amounts are prohibited and what response is expected before this test can be assigned Pass or Fail or the behavior can be reported as a confirmed defect.

---

**Execution note:** This record documents the behavior observed for source account 13344, destination account 12345, and amount -$10.00 only.
