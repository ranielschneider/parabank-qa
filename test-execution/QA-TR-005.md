# Test Execution Record — Same Source and Destination Account

**Document ID:** QA-TR-005  
**Version:** 1.0  
**Status:** Blocked — Expected Result Pending Requirements Confirmation  
**Application:** ParaBank  
**Test Case:** [QA-TC-TRF-005](../test-cases/transfer-funds-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-TRF-005 |
| Feature | Transfer Funds |
| Source account | 13344 |
| Destination account | 13344 |
| Amount | $10.00 |
| Application response | Transfer Complete |
| Execution status | **BLOCKED** |

## 2. Preconditions

- ParaBank was accessible.
- The tester was authenticated as the demo user John Smith.
- Account 13344 was available.
- The Transfer Funds feature was accessible.

## 3. Test Data and Action

The tester selected account 13344 as both the source and destination account, entered $10.00 in the Amount field, and submitted the transfer form.

## 4. Actual Result

The application displayed the confirmation:

> $10.00 has been transferred from account #13344 to account #13344.

The account activity showed two entries dated 11-28-2026:

- Funds Transfer Sent — debit $10.00.
- Funds Transfer Received — credit $10.00.

The displayed account balance was $1,241.10 in the account details screenshot. The balance displayed before submission was also $1,241.10.

## 5. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Transfer to the same account | Pending confirmation against an authoritative business requirement | Application accepted the transfer | Blocked — expected result not baselined |
| Account activity | Pending confirmation of expected transaction treatment | Sent and received entries of $10.00 were recorded | Observed |
| Account balance | Pending confirmation of expected balance treatment | Displayed balance remained $1,241.10 in the captured before/after views | Observed |

The application accepted and recorded the operation. This behavior is documented as observed; it is not classified as a confirmed defect until the intended business rule is established.

## 6. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-TRF-011 | [QA-TC-TRF-005-same-account-before-submit.png](../evidence/transfer-funds/QA-TC-TRF-005-same-account-before-submit.png) | Form before submission, with account 13344 selected in both fields |
| QA-EVD-TRF-012 | [QA-TC-TRF-005-same-account-transfer-confirmation.png](../evidence/transfer-funds/QA-TC-TRF-005-same-account-transfer-confirmation.png) | Transfer confirmation displayed by ParaBank |
| QA-EVD-TRF-013 | [QA-TC-TRF-005-same-account-account-activity.png](../evidence/transfer-funds/QA-TC-TRF-005-same-account-account-activity.png) | Account 13344 activity and displayed balance |

## 7. Conclusion

ParaBank accepted a $10.00 transfer where the source and destination were both account 13344. The account activity recorded both a debit and a credit for $10.00, while the displayed balance remained $1,241.10 in the captured before/after views.

The test remains blocked because the expected behavior for transfers between the same account has not been confirmed by an authoritative business requirement.

The product owner or requirement owner must clarify whether this operation should be permitted and how it should be represented in account activity before assigning Pass or Fail or reporting a confirmed defect.

---

**Execution note:** This record documents the behavior observed for account 13344 and amount $10.00 only.
