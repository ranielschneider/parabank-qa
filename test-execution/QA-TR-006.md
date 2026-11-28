# Test Execution Record — Transaction Records Consistency

**Document ID:** QA-TR-006  
**Version:** 1.0  
**Status:** Completed — PASS  
**Application:** ParaBank  
**Test Case:** [QA-TC-TRF-006](../test-cases/transfer-funds-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-TRF-006 |
| Feature | Transfer Funds |
| Source account | 13344 |
| Destination account | 12345 |
| Transfer amount | $5.00 |
| Execution status | **PASS** |

## 2. Preconditions

- ParaBank was accessible.
- The tester was authenticated as the demo user John Smith.
- Source and destination accounts were available.
- The Transfer Funds feature was accessible.
- Initial account balances were recorded before the transaction.

## 3. Initial Account Balances

| Account | Initial balance | Available balance |
|---|---:|---:|
| 13344 — Source | $1,241.10 | $1,241.10 |
| 12345 — Destination | -$3,020.00 | $0.00 |

## 4. Test Data and Action

The tester selected account 13344 as the source account and account 12345 as the destination account, entered $5.00 in the Amount field, and submitted the transfer.

The application displayed a successful transfer confirmation stating that $5.00 had been transferred from account 13344 to account 12345.

## 5. Actual Results

The account activity screenshots showed:

- **Source account 13344:** Funds Transfer Sent — debit of $5.00.
- **Destination account 12345:** Funds Transfer Received — credit of $5.00.

The resulting balances displayed by ParaBank were:

| Account | Initial balance | Transaction effect | Final balance | Verification |
|---|---:|---:|---:|---|
| 13344 — Source | $1,241.10 | -$5.00 | $1,236.10 | Match |
| 12345 — Destination | -$3,020.00 | +$5.00 | -$3,015.00 | Match |

## 6. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Transfer confirmation | Application confirms the $5.00 transfer | Confirmation displayed | Pass |
| Source account activity | Debit of $5.00 recorded in account 13344 | Funds Transfer Sent — $5.00 debit | Pass |
| Destination account activity | Credit of $5.00 recorded in account 12345 | Funds Transfer Received — $5.00 credit | Pass |
| Amount consistency | Source debit and destination credit match | Both records show $5.00 | Pass |
| Source balance | Initial balance less $5.00 | $1,236.10 | Pass |
| Destination balance | Initial balance plus $5.00 | -$3,015.00 | Pass |

## 7. Evidence

| Evidence ID | Filename | Description |
|---|---|---|
| QA-EVD-TRF-014 | [QA-TC-TRF-006-before-source-account-13344.png](../evidence/transfer-funds/QA-TC-TRF-006-before-source-account-13344.png) | Initial source account balance |
| QA-EVD-TRF-015 | [QA-TC-TRF-006-before-destination-account-12345.png](../evidence/transfer-funds/QA-TC-TRF-006-before-destination-account-12345.png) | Initial destination account balance |
| QA-EVD-TRF-016 | [QA-TC-TRF-006-transfer-before-submit.png](../evidence/transfer-funds/QA-TC-TRF-006-transfer-before-submit.png) | Transfer form before submission |
| QA-EVD-TRF-017 | [QA-TC-TRF-006-transfer-confirmation.png](../evidence/transfer-funds/QA-TC-TRF-006-transfer-confirmation.png) | Successful transfer confirmation |
| QA-EVD-TRF-018 | [QA-TC-TRF-006-after-source-account-13344.png](../evidence/transfer-funds/QA-TC-TRF-006-after-source-account-13344.png) | Source account transaction and final balance |
| QA-EVD-TRF-019 | [QA-TC-TRF-006-after-destination-account-12345.png](../evidence/transfer-funds/QA-TC-TRF-006-after-destination-account-12345.png) | Destination account transaction and final balance |

## 8. Conclusion

QA-TC-TRF-006 passed for the executed test data. ParaBank confirmed the $5.00 transfer, recorded a matching debit and credit in the respective account histories, and displayed final balances consistent with the transaction effects.

This result applies to the tested accounts and amount only. It does not establish the application's complete transfer behavior for other values or business-rule scenarios.

---

**Execution note:** The destination account had a negative initial balance and an available balance of $0.00. ParaBank nevertheless accepted this transfer and displayed the $5.00 credit. This observation is recorded as part of the tested scenario and does not imply any broader conclusion about overdraft or transfer eligibility rules.
