# Test Execution Record — Transfer Funds

**Document ID:** QA-TR-001  
**Version:** 1.0  
**Status:** Completed  
**Application:** ParaBank  
**Test Case:** [QA-TC-TRF-001](../test-cases/transfer-funds-test-cases.md)  
**Related Jira Issue:** [BANKQA-1](https://ranielschneider.atlassian.net/browse/BANKQA-1)  
**Execution Date:** 2026-11-28

---

## 1. Execution Summary

| Attribute | Result |
|---|---|
| Test case | QA-TC-TRF-001 |
| Feature | Transfer Funds |
| Source account | 13344 |
| Destination account | 12345 |
| Transfer amount | US$ 10.50 |
| Execution status | **PASS** |

## 2. Preconditions

- ParaBank was accessible.
- The tester was authenticated as the demo user John Smith.
- Source and destination accounts were available.
- The Transfer Funds feature was accessible.

## 3. Actual Result

The transfer was submitted successfully. The tester confirmed that the application displayed a success confirmation message.

The account activity screenshots show:
- Account 13344: an outgoing Funds Transfer Sent entry with a debit of US$ 10.50.
- Account 12345: an incoming Funds Transfer Received entry with a credit of US$ 10.50.

The amount is consistent across the source and destination account records.

## 4. Expected vs. Actual Result

| Verification | Expected result | Actual result | Outcome |
|---|---|---|---|
| Transfer confirmation | Application confirms successful transfer | Success confirmation displayed, as confirmed by tester | Pass |
| Source account activity | Outgoing transaction for US$ 10.50 | Funds Transfer Sent — debit US$ 10.50 | Pass |
| Destination account activity | Incoming transaction for US$ 10.50 | Funds Transfer Received — credit US$ 10.50 | Pass |
| Amount consistency | Same amount in both records | US$ 10.50 in both records | Pass |

## 5. Evidence

The following screenshots were captured and reviewed during execution. Both account-history screenshots have been uploaded to the repository and their file entries are visible:

| Evidence ID | Suggested filename | Description |
|---|---|---|
| QA-EVD-TRF-001 | [QA-TC-TRF-01-source-account.jpg](../evidence/transfer-funds/QA-TC-TRF-01-source-account.jpg) | Account 13344 activity showing the US$ 10.50 debit |
| QA-EVD-TRF-002 | [QA-TC-TRF-001-destination-account.jpeg](../evidence/transfer-funds/QA-TC-TRF-001-destination-account.jpeg) | Account 12345 activity showing the US$ 10.50 credit |

The success confirmation was confirmed by the tester. A separate screenshot of that message was not retained in the evidence set. The two account-history images are published in the repository. A separate screenshot of the confirmation message was not retained.

## 6. Conclusion

QA-TC-TRF-001 passed for the executed data set: source account 13344, destination account 12345, and transfer amount US$ 10.50.

This result applies only to this execution and these test data. It does not establish that all transfer scenarios or business rules have been validated.

---

**Execution note:** The earlier exploratory transfer involving account 15897 belongs to a different session and is not part of this formal execution record.
