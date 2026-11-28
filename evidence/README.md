# Test Evidence

This directory stores screenshots and other supporting artifacts captured during test execution.

Evidence must:

- Be relevant to a specific test case or defect.
- Use a consistent filename and be referenced from the related execution or defect record.
- Avoid exposing real personal, financial, or authentication data.
- Preserve sufficient context to support the recorded observation.

## Current Evidence Register

| Evidence ID | Test Case | Filename | Description | Repository Status |
| QA-EVD-ACC-001-A | QA-TC-ACC-002; QA-TC-ACC-003 | [QA-EVD-ACC-001-A.png](accounts-overview/QA-EVD-ACC-001-A.png) | Upper portion of Accounts Overview showing account 12345 and its Balance and Available Amount | Uploaded |
| QA-EVD-ACC-001-B | QA-TC-ACC-002 | [QA-EVD-ACC-001-B.png](accounts-overview/QA-EVD-ACC-001-B.png) | Lower portion of Accounts Overview showing the final account 54321, table total, and Balance footnote | Uploaded |
| QA-EVD-ACC-002 | QA-TC-ACC-003; QA-TC-ACC-004 | [QA-EVD-ACC-002.png](accounts-overview/QA-EVD-ACC-002.png) | Account Details for account 12345, including account type, balance, available amount, and transaction history | Uploaded |
| QA-EVD-ACC-003 | QA-TC-ACC-004 | [QA-EVD-ACC-003.png](accounts-overview/QA-EVD-ACC-003.png) | Transaction Details for Check #1111, transaction ID 12145 | Uploaded |
| QA-EVD-LOGIN-001 | QA-TC-LOGIN-001; QA-TC-ACC-001 | [QA-EVD-LOGIN-001.png](login/QA-EVD-LOGIN-001.png) | Authenticated landing page showing Account Services and Accounts Overview with the account table; reused for both related test cases | Uploaded |
| QA-EVD-LOGIN-002 | QA-TC-LOGIN-002 | [QA-EVD-LOGIN-002.png](login/QA-EVD-LOGIN-002.png) | Login page displaying the credential verification error after an invalid-username attempt | Uploaded |
| QA-EVD-LOGIN-003 | QA-TC-LOGIN-003 | [QA-EVD-LOGIN-003.png](login/QA-EVD-LOGIN-003.png) | Login page displaying the credential verification error after an invalid-password attempt | Uploaded |
| QA-EVD-LOGIN-004-A | QA-TC-LOGIN-004 | [QA-EVD-LOGIN-004-A.png](login/QA-EVD-LOGIN-004-A.png) | Login form response when both Username and Password fields were empty | Uploaded |
| QA-EVD-LOGIN-004-B | QA-TC-LOGIN-004 | [QA-EVD-LOGIN-004-B.png](login/QA-EVD-LOGIN-004-B.png) | Login form response when Username was empty and Password was populated | Uploaded |
| QA-EVD-LOGIN-004-C | QA-TC-LOGIN-004 | [QA-EVD-LOGIN-004-C.png](login/QA-EVD-LOGIN-004-C.png) | Login form response when Username was populated and Password was empty | Uploaded |
| QA-EVD-TRF-001 | QA-TC-TRF-001 | [QA-TC-TRF-01-source-account.jpg](transfer-funds/QA-TC-TRF-01-source-account.jpg) | Account 13344 activity showing the US$ 10.50 debit | Uploaded |
| QA-EVD-TRF-002 | QA-TC-TRF-001 | [QA-TC-TRF-001-destination-account.jpeg](transfer-funds/QA-TC-TRF-001-destination-account.jpeg) | Account 12345 activity showing the US$ 10.50 credit | Uploaded |
| QA-EVD-TRF-003 | QA-TC-TRF-002 | [QA-TC-TRF-002-empty-amount-before-submit.png](transfer-funds/QA-TC-TRF-002-empty-amount-before-submit.png) | Transfer form with source and destination selected and amount left blank | Uploaded |
| QA-EVD-TRF-004 | QA-TC-TRF-002 | [QA-TC-TRF-002-empty-amount-error.png](transfer-funds/QA-TC-TRF-002-empty-amount-error.png) | Internal error displayed after submitting the form with an empty amount | Uploaded |
| QA-EVD-TRF-005 | QA-TC-TRF-003 | [QA-TC-TRF-003-alphabetic-amount-before-submit.png](transfer-funds/QA-TC-TRF-003-alphabetic-amount-before-submit.png) | Transfer form with `abc` entered in the Amount field before submission | Uploaded |
| QA-EVD-TRF-006 | QA-TC-TRF-003 | [QA-TC-TRF-003-alphabetic-amount-error.png](transfer-funds/QA-TC-TRF-003-alphabetic-amount-error.png) | Internal error displayed after submitting alphabetic characters in the Amount field | Uploaded |
| QA-EVD-TRF-007 | QA-TC-TRF-004 | [QA-TC-TRF-004-negative-amount-before-submit.png](transfer-funds/QA-TC-TRF-004-negative-amount-before-submit.png) | Transfer form with -$10.00 entered before submission | Uploaded |
| QA-EVD-TRF-008 | QA-TC-TRF-004 | [QA-TC-TRF-004-negative-amount-transfer-confirmation.png](transfer-funds/QA-TC-TRF-004-negative-amount-transfer-confirmation.png) | ParaBank confirmation stating -$10.00 was transferred from account 13344 to account 12345 | Uploaded |
| QA-EVD-TRF-009 | QA-TC-TRF-004 | [QA-TC-TRF-004-negative-amount-source-account-activity.png](transfer-funds/QA-TC-TRF-004-negative-amount-source-account-activity.png) | Account 13344 activity showing Funds Transfer Sent with a debit of -$10.00 | Uploaded |
| QA-EVD-TRF-010 | QA-TC-TRF-004 | [QA-TC-TRF-004-negative-amount-destination-account-activity.png](transfer-funds/QA-TC-TRF-004-negative-amount-destination-account-activity.png) | Account 12345 activity showing Funds Transfer Received with a credit of -$10.00 | Uploaded |
| QA-EVD-TRF-011 | QA-TC-TRF-005 | [QA-TC-TRF-005-same-account-before-submit.png](transfer-funds/QA-TC-TRF-005-same-account-before-submit.png) | Transfer form with account 13344 selected as both source and destination, amount $10.00 | Uploaded |
| QA-EVD-TRF-012 | QA-TC-TRF-005 | [QA-TC-TRF-005-same-account-transfer-confirmation.png](transfer-funds/QA-TC-TRF-005-same-account-transfer-confirmation.png) | ParaBank confirmation stating $10.00 was transferred from account 13344 to account 13344 | Uploaded |
| QA-EVD-TRF-013 | QA-TC-TRF-005 | [QA-TC-TRF-005-same-account-account-activity.png](transfer-funds/QA-TC-TRF-005-same-account-account-activity.png) | Account 13344 activity showing sent and received entries for $10.00; displayed balance $1,241.10 | Uploaded |
| QA-EVD-TRF-014 | QA-TC-TRF-006 | [QA-TC-TRF-006-before-source-account-13344.png](transfer-funds/QA-TC-TRF-006-before-source-account-13344.png) | Source account 13344 initial balance of $1,241.10 before transfer | Uploaded |
| QA-EVD-TRF-015 | QA-TC-TRF-006 | [QA-TC-TRF-006-before-destination-account-12345.png](transfer-funds/QA-TC-TRF-006-before-destination-account-12345.png) | Destination account 12345 initial balance of -$3,020.00 before transfer | Uploaded |
| QA-EVD-TRF-016 | QA-TC-TRF-006 | [QA-TC-TRF-006-transfer-before-submit.png](transfer-funds/QA-TC-TRF-006-transfer-before-submit.png) | Transfer form showing source 13344, destination 12345, and amount $5.00 | Uploaded |
| QA-EVD-TRF-017 | QA-TC-TRF-006 | [QA-TC-TRF-006-transfer-confirmation.png](transfer-funds/QA-TC-TRF-006-transfer-confirmation.png) | ParaBank confirmation of $5.00 transferred from account 13344 to account 12345 | Uploaded |
| QA-EVD-TRF-018 | QA-TC-TRF-006 | [QA-TC-TRF-006-after-source-account-13344.png](transfer-funds/QA-TC-TRF-006-after-source-account-13344.png) | Source account 13344 final balance of $1,236.10 and $5.00 debit record | Uploaded |
| QA-EVD-TRF-019 | QA-TC-TRF-006 | [QA-TC-TRF-006-after-destination-account-12345.png](transfer-funds/QA-TC-TRF-006-after-destination-account-12345.png) | Destination account 12345 final balance of -$3,015.00 and $5.00 credit record | Uploaded |

A separate screenshot of the transfer confirmation message for QA-TC-TRF-001 was not retained.

Only evidence that is relevant and safe to publish will be committed to this public repository.
